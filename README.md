
# BEKOM - uruchomienie środowiska

Projekt zabezpieczonej aplikacji webowej wykorzystujący Docker Swarm, Nginx, ModSecurity, OWASP CRS, Flask, PostgreSQL i OSSEC.

## 1. Architektura

| Maszyna | Funkcja | Komponenty |
| --- | --- | --- |
| VM1 | Swarm Manager | WAF, Flask, OSSEC Agent |
| VM2 | Swarm Worker | PostgreSQL |
| VM3 | Monitoring | OSSEC Manager |

```mermaid
flowchart TD
    C[Klient] -->|HTTPS 8443| W
    subgraph VM1[VM1 - Manager]
        W[Nginx + ModSecurity + OWASP CRS] -->|HTTPS 5000 / backend| F[Flask]
        W --> L[Logi WAF]
        L --> A[OSSEC Agent]
    end
    subgraph VM2[VM2 - Worker]
        D[PostgreSQL]
    end
    subgraph VM3[VM3 - Monitoring]
        O[OSSEC Manager]
    end
    F -->|TCP 5432 / data| D
    A -->|Zdarzenia bezpieczeństwa| O
```

## 2. Uruchomienie maszyn wirtualnych

Uruchomić VM1, VM2 i VM3 oraz zalogować się do systemu Debian. Na każdej maszynie sprawdzić nazwę hosta i adresację:

```bash
hostname
ip -br addr
```

Zapewnić komunikację między maszynami. Porty Swarm powinny być dostępne wyłącznie w zaufanej sieci klastra.

| Port / protokół | Przeznaczenie |
| --- | --- |
| 2377/TCP | Zarządzanie Swarm |
| 7946/TCP i UDP | Komunikacja węzłów |
| 4789/UDP | Sieci overlay |
| IP protocol 50 (ESP) | Szyfrowane sieci overlay |
| 8443/TCP | Dostęp HTTPS do aplikacji |
| 1514/UDP | Komunikacja OSSEC, jeżeli tak skonfigurowano agenta |

## 3. Przygotowanie klastra Docker Swarm

Kroki inicjalizacji i dołączania wykonać tylko przy pierwszej konfiguracji. Na VM1 i VM2, na których Docker jest już zainstalowany:

```bash
sudo systemctl enable --now docker
docker --version
```

Polecenia Docker wymagają odpowiednich uprawnień. W razie potrzeby użyć `sudo`.

Na VM1 zainicjalizować klaster, podstawiając rzeczywisty adres IP maszyny:

```bash
docker swarm init --advertise-addr <IP_VM1>
```

Na VM2 wkleić polecenie dołączenia wygenerowane przez VM1. Można je ponownie wyświetlić na VM1:

```bash
docker swarm join-token worker
```

Na VM1 sprawdzić stan klastra:

```bash
docker node ls
```

Oba węzły powinny mieć status `Ready`. VM3 pozostaje poza klastrem.

Jeżeli plik `docker-compose.yml` wykorzystuje ograniczenia `node.labels.role == app` oraz `node.labels.role == db`, przypisać odpowiednie etykiety na VM1, zastępując znaczniki nazwami węzłów:

```bash
docker node update --label-add role=app <HOSTNAME_VM1>
docker node update --label-add role=db <HOSTNAME_VM2>
```

## 4. Przygotowanie plików projektu

Na VM1 pobrać repozytorium (podstawić jego adres):

```bash
git clone <URL_REPOZYTORIUM> bekom
cd bekom
```

Jeżeli repozytorium już istnieje, przejść do jego katalogu i wykonać `git pull`.

Utworzyć katalog logów WAF:

```bash
sudo mkdir -p /var/log/bekom-waf
sudo touch /var/log/bekom-waf/{access.log,error.log,modsec_audit.log}
ls -la /var/log/bekom-waf/
```

Zapewnić użytkownikowi kontenera WAF uprawnienia do zapisu logów, a agentowi OSSEC uprawnienia do ich odczytu. Nie nadawać wszystkim użytkownikom prawa zapisu.

Przed wdrożeniem przygotować wszystkie pliki wskazane w `docker-compose.yml`, w tym konfigurację Nginx i ModSecurity, certyfikaty TLS, klucze, dane konfiguracyjne PostgreSQL oraz obraz aplikacji. Nie umieszczać prywatnych kluczy ani rzeczywistych haseł w publicznym repozytorium.

Jeżeli aplikacja korzysta z własnego obrazu, zbudować go pod nazwą i tagiem wskazanymi w `docker-compose.yml`. Obraz musi być dostępny na węźle, na którym uruchamiana jest aplikacja. `docker stack deploy` nie buduje obrazów z sekcji `build`.

## 5. Uruchomienie stacka

Na VM1, w katalogu zawierającym `docker-compose.yml`:

```bash
docker stack config -c docker-compose.yml
docker stack deploy -c docker-compose.yml bekom
```

Sprawdzenie usług:

```bash
docker stack services bekom
```

Sprawdzenie rozmieszczenia kontenerów:

```bash
docker stack ps bekom
```

Oczekiwane rozmieszczenie:

| Usługa | Maszyna |
| --- | --- |
| `bekom_waf` | VM1 |
| `bekom_app` | VM1 |
| `bekom_db` | VM2 |

Liczba uruchomionych replik powinna odpowiadać liczbie wymaganych replik.

### Sprawdzenie sieci

```bash
docker network ls
docker network inspect bekom_backend
docker network inspect bekom_data
```

WAF powinien należeć do sieci `backend`, Flask do `backend` i `data`, a PostgreSQL wyłącznie do `data`. Baza danych nie powinna mieć portu opublikowanego na zewnątrz klastra. Sprawdzić również ustawienia szyfrowania i izolacji sieci w konfiguracji.

### Sprawdzenie konfiguracji Nginx

Na VM1:

```bash
WAF_ID=$(docker ps -q \
  --filter label=com.docker.swarm.service.name=bekom_waf)

docker exec "$WAF_ID" nginx -t
```

Sprawdzenie aktywnych limitów:

```bash
docker exec "$WAF_ID" nginx -T 2>&1 | \
grep -E 'client_header_timeout|limit_req|limit_conn'
```

Sprawdzenie konfiguracji TLS i reverse proxy:

```bash
docker exec "$WAF_ID" nginx -T 2>&1 | \
grep -E 'ssl_protocols|ssl_certificate|proxy_pass'
```

### Monitorowanie logów na VM1

```bash
sudo tail -f /var/log/bekom-waf/access.log
```

```bash
sudo tail -f /var/log/bekom-waf/error.log
```

```bash
sudo tail -f /var/log/bekom-waf/modsec_audit.log
```

Każde polecenie można uruchomić w osobnym terminalu. Monitorowanie zakończyć za pomocą `Ctrl+C`.

## 6. Uruchomienie OSSEC

Na VM3 uruchomić wcześniej zainstalowany i skonfigurowany OSSEC Manager:

```bash
sudo /var/ossec/bin/ossec-control start
sudo /var/ossec/bin/ossec-control status
```

Na VM1 uruchomić wcześniej zarejestrowanego agenta:

```bash
sudo /var/ossec/bin/ossec-control start
sudo /var/ossec/bin/ossec-control status
```

Konfiguracja agenta znajduje się w `/var/ossec/etc/ossec.conf`. Agent powinien monitorować logi WAF z katalogu `/var/log/bekom-waf/`.

Na VM3 sprawdzić agentów i monitorować alerty:

```bash
sudo /var/ossec/bin/agent_control -l
sudo tail -f /var/ossec/logs/alerts/alerts.log
```

## 7. Weryfikacja działania

Otworzyć w przeglądarce `https://<IP_VM1>:8443`, podstawiając rzeczywisty adres IP. Jeżeli konfiguracja publikuje inny port, użyć portu z pliku Compose.

Na maszynie klienckiej można również wykonać poniższe polecenia, po zastąpieniu znacznika adresem IP:

```bash
curl -k -I https://<IP_VM1>:8443
curl -k -v --tlsv1.2 --tls-max 1.2 https://<IP_VM1>:8443
curl -k -v --tlsv1.1 --tls-max 1.1 https://<IP_VM1>:8443
```

Opcja `-k` pomija weryfikację certyfikatu i jest przeznaczona wyłącznie do testów laboratoryjnych. TLS 1.2 powinien działać, a TLS 1.1 powinien zostać odrzucony (test starszego protokołu wymaga jego obsługi przez klienta).

| Test | Oczekiwany rezultat |
| --- | --- |
| Poprawne żądanie HTTPS | Dostęp do aplikacji |
| Żądanie z zablokowanego IP | HTTP 403 |
| Path Traversal w POST | Zdarzenie w logach ModSecurity |
| Slowloris | Zamykanie połączeń przekraczających limit czasu |
| Przekroczenie limitu żądań | Ograniczenie ruchu przez Nginx |
| Przesłanie zdarzeń do OSSEC | Alert na VM3 |
| Bezpośredni dostęp klienta do PostgreSQL | Brak dostępu |

Testy wykonywać wyłącznie we własnym środowisku laboratoryjnym.

## 8. Aktualizacja konfiguracji

Na VM1:

```bash
git pull
docker stack config -c docker-compose.yml
docker stack deploy -c docker-compose.yml bekom
```

W przypadku zmiany Docker Config należy zastosować nową nazwę obiektu konfiguracyjnego, ponieważ istniejące obiekty są niemodyfikowalne.

Wymuszenie ponownego utworzenia kontenera WAF:

```bash
docker service update --force bekom_waf
docker stack ps bekom
```

## 9. Diagnostyka

Na VM1:

```bash
docker node ls
docker stack ps bekom --no-trunc
docker service logs --tail 100 bekom_waf
docker service logs --tail 100 bekom_app
docker service logs --tail 100 bekom_db
```

Na poszczególnych węzłach można wyświetlić lokalnie uruchomione kontenery:

```bash
docker ps
```

## 10. Zatrzymanie środowiska

Na VM1:

```bash
docker stack rm bekom
docker stack ls
```

Usunięcie stacka nie usuwa klastra Swarm, nazwanych wolumenów ani plików logów zapisanych na hoście.

## 11. Ponowne uruchomienie przygotowanego środowiska

1. Uruchomić VM1, VM2 i VM3.
2. Na VM1 i VM2 wykonać `sudo systemctl start docker`.
3. Na VM1 wykonać `docker node ls` i sprawdzić dostępność węzłów.
4. Na VM1 przejść do katalogu repozytorium.
5. Jeżeli stack został usunięty, wykonać `docker stack deploy -c docker-compose.yml bekom`. W przeciwnym razie Swarm automatycznie odtworzy wymagane usługi.
6. Sprawdzić stan za pomocą `docker stack services bekom` oraz `docker stack ps bekom`.
7. Na VM3 uruchomić OSSEC Manager, a na VM1 OSSEC Agent, jeżeli nie uruchomiły się automatycznie.
8. Otworzyć aplikację w przeglądarce i sprawdzić logi.

## Uwagi dotyczące pierwszej instalacji

Instrukcja zakłada przygotowane maszyny z zainstalowanym Dockerem, skonfigurowanym OSSEC, certyfikatami oraz plikami projektu. Adresy IP, nazwy węzłów, etykiety, nazwy usług i porty należy porównać z rzeczywistą konfiguracją Compose. Procedura instalacji OSSEC od podstaw i hardeningu serwera PostgreSQL nie została tutaj opisana.
