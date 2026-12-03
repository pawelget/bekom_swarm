# BEKOM - instalacja środowiska Docker Swarm

Instrukcja uruchomienia projektu na nowym komputerze z VirtualBox i maszynami Debian. Obejmuje przygotowanie sieci, klastra, certyfikatów TLS, obrazu Flask, PostgreSQL oraz WAF z własnymi regułami ModSecurity. Nie obejmuje testów ataków. OSSEC i końcowy hardening systemu VM2 są kolejnymi etapami projektu.

## 1. Architektura

| Maszyna | Nazwa hosta | Przykładowy adres Host-only | Komponenty |
| --- | --- | --- | --- |
| VM1 | `bekom-manager` | `192.168.56.105` | Swarm Manager, WAF, Flask; docelowo OSSEC Agent |
| VM2 | `bekom-worker` | `192.168.56.107` | Swarm Worker, PostgreSQL |
| VM3 | `bekom-siem` | `192.168.56.108` | Docelowo OSSEC Manager, poza Swarmem |

Adresy VM2 i VM3 są propozycją dla nowej instalacji, a nie odczytem istniejącego środowiska. VM3 nie jest wymagana do uruchomienia aplikacji. Adresy należy dostosować do wolnych adresów w sieci Host-only kolegi.

```mermaid
flowchart TD
    C[Klient Windows] -->|HTTPS 8443| W
    subgraph VM1[VM1 - Swarm Manager]
        W[Nginx + ModSecurity - własne reguły] -->|HTTPS 5000 / backend| F[Flask + Gunicorn]
        W --> L[Logi WAF na hoście]
        L -.-> A[OSSEC Agent - planowany]
    end
    subgraph VM2[VM2 - Swarm Worker]
        D[PostgreSQL 17]
    end
    subgraph VM3[VM3 - poza Swarmem]
        O[OSSEC Manager - planowany]
    end
    F -->|TLS 5432 / data| D
    A -.->|Zdarzenia bezpieczeństwa| O
```

WAF i Flask działają na VM1, baza na VM2. Sieci `backend` i `data` są szyfrowanymi sieciami overlay. `data` ma dodatkowo ustawienie `internal: true`. Adresy kontenerów przydziela Docker; usługi komunikują się przez nazwy DNS `app` i `db`. Tylko WAF publikuje port 8443, w trybie `host`, aby zachować adres źródłowy klienta. Flask i PostgreSQL nie publikują portów na hoście.

## 2. Przygotowanie maszyn wirtualnych

W VirtualBox utworzyć maszyny Debian. Do części aplikacyjnej wystarczą VM1 i VM2. Przykładowy przydział na start: VM1 2 vCPU/4 GB RAM, VM2 2 vCPU/2–4 GB RAM. Są to orientacyjne zasoby, nie wyniki pomiarów minimalnych wymagań.

Na każdej VM ustawić dwa adaptery:

- Adapter 1: NAT (Internet, pobieranie pakietów i obrazów).
- Adapter 2: Host-only, ta sama sieć dla wszystkich VM i komputera Windows.

W VirtualBox sprawdzić zakres sieci Host-only oraz konfigurację DHCP. Adresy statyczne powinny być wolne i wyłączone z puli DHCP. Przykładowa sieć: `192.168.56.0/24`, adres Windows `192.168.56.1`. Nie ustawiać bramy domyślnej na adapterze Host-only; domyślna trasa pozostaje przez NAT.

W dalszej instrukcji polecenia wykonujemy jako root. Na Debianie przejść na root przez `sudo -i` (jeśli skonfigurowano sudo) lub `su -`. Na VM1:

```bash
hostnamectl set-hostname bekom-manager
```

Na VM2:

```bash
hostnamectl set-hostname bekom-worker
```

Na każdej maszynie sprawdzić:

```bash
ip -br addr
ip route
systemctl is-active NetworkManager systemd-networkd networking
```

Nazwy interfejsów mogą być inne niż `enp0s3` (NAT) i `enp0s8` (Host-only). Adres IPv4 Host-only skonfigurować trwale za pomocą mechanizmu używanego na danym Debianie. Przykład dla NetworkManager, na VM1:

```bash
nmcli -f NAME,DEVICE connection show
# Podstawić nazwę istniejącego profilu adaptera Host-only:
nmcli connection modify "NAZWA_PROFILU" ipv4.method manual ipv4.addresses 192.168.56.105/24 ipv4.gateway "" ipv4.never-default yes
nmcli connection up "NAZWA_PROFILU"
```

Na VM2 użyć jej własnego adresu. Jeżeli siecią zarządza ifupdown, zamiast poleceń nmcli skonfigurować odpowiedni interfejs w `/etc/network/interfaces` lub dołączanym pliku w `/etc/network/interfaces.d/`, np. dla VM1:

```text
auto enp0s8
iface enp0s8 inet static
    address 192.168.56.105/24
```

Nie dodawać drugiej definicji tego samego interfejsu. Zastosować konfigurację z konsoli VM (np. przez restart maszyny). Jeżeli Debian używa systemd-networkd, ustawić adres w odpowiednim pliku `.network`; nie mieszać mechanizmów zarządzania siecią. Samo `ip addr add` nie zapewnia trwałości po restarcie.

Sprawdzić komunikację między VM1 i VM2 (`ping -c 3 ADRES_DRUGIEJ_VM`) i dostęp do Internetu. Przed inicjalizacją Swarma potwierdzić, że oba adresy Host-only nie zmieniają się po restarcie.

## 3. Instalacja Dockera i przygotowanie klastra

Na VM1 i VM2, jeśli Docker nie jest jeszcze zainstalowany:

```bash
apt update
apt install -y docker.io ca-certificates curl openssl git unzip python3 iproute2
systemctl enable --now docker
docker version
```

Można także użyć Docker Engine z oficjalnego repozytorium Dockera: https://docs.docker.com/engine/install/debian/. Nie instalować jednocześnie dwóch dystrybucji silnika. Na obu węzłach użyć zgodnych wersji. Na istniejącym Dockerze wystarczy doinstalować brakujące narzędzia i uruchomić usługę.

Porty wymagane w zaufanej sieci laboratoryjnej:

| Port/protokół | Kierunek i przeznaczenie |
| --- | --- |
| 2377/TCP | Worker do Managera, zarządzanie Swarm |
| 7946/TCP i UDP | Między węzłami, komunikacja klastra |
| 4789/UDP | Między węzłami, VXLAN overlay |
| IP protocol 50 (ESP) | Między węzłami, szyfrowany overlay |
| 8443/TCP | Klient do VM1, HTTPS |
| 1514/UDP | Docelowo agent do OSSEC Manager, jeśli taki transport zostanie skonfigurowany |

Nie wystawiać portów Swarm w publicznej sieci. Ewentualny firewall musi dopuszczać ruch między węzłami, w tym forwarding wymagany przez Docker.

Na VM1 sprawdzić stan:

```bash
docker info --format '{{.Swarm.LocalNodeState}}'
```

Tylko dla nowego klastra (`inactive`) wykonać poniższą inicjalizację. Zachowujemy automatyczny przydział podsieci, lecz wybieramy pulę różną od sieci NAT VirtualBox (`10.0.2.0/24`). W naszym wcześniejszym klastrze domyślna pula spowodowała nakładanie się adresacji `backend` na NAT. Na nowym komputerze proponujemy `10.20.0.0/16`, o ile nie koliduje z jego innymi sieciami lub VPN.

```bash
MANAGER_IP=192.168.56.105
docker swarm init --advertise-addr "$MANAGER_IP" \
  --default-addr-pool 10.20.0.0/16 --default-addr-pool-mask-length 24
```

Podstawić rzeczywisty adres VM1. Puli nie można zmienić w istniejącym klastrze przez ponowne wykonanie `init`. Nie inicjalizować działającego Swarma ponownie.

Na VM2 wkleić polecenie `docker swarm join` wypisane przez VM1. W razie potrzeby na VM1 ponownie wyświetlić polecenie:

```bash
docker swarm join-token worker
```

Token pozostawić prywatny. Na VM1:

```bash
docker node ls
docker node update --label-add role=app bekom-manager
docker node update --label-add role=db bekom-worker
```

Oba węzły powinny mieć status `Ready` oraz dostępność `Active`. Jeśli ich nazwy różnią się od powyższych, użyć nazw z `docker node ls`. Nie dołączać VM3 do Swarma.

## 4. Pliki projektu

Na VM1 rozpakować dostarczoną paczkę lub sklonować repozytorium zawierające te same pliki. Przykładowy katalog projektu to `/home/student/bekom`; jeżeli użytkownik ma inną nazwę, ścieżkę dostosować. Wszystkie kolejne polecenia uruchamiać z katalogu, w którym znajduje się `docker_compose.yml`.

```text
bekom/
├── README.md
├── docker_compose.yml
├── .gitignore
├── scripts/
│   └── prepare.sh
├── waf/
│   ├── custom-rules.conf
│   ├── modsecurity.conf
│   ├── nginx-limits.conf
│   └── nginx-modsecurity.conf.template
└── bekom-app-main/
    ├── Dockerfile
    ├── .dockerignore
    ├── app.py
    ├── requirements.txt
    ├── templates/index.html
    └── db/
        ├── init.sql
        ├── pg_hba.conf
        └── postgresql.conf
```

W paczce znajduje się kod aplikacji z dostarczonego archiwum. `app.py`, `requirements.txt` i szablon HTML zachowano bez zmian. Nie kopiujemy starego `certs/`, pliku lokalnej bazy SQLite ani `docker-compose.local.yml` z hasłami. Lokalny Compose kolegi nie jest używany w Swarmie. Plik `db/init.sql` zawiera znacznik `__DB_PASSWORD__`, który skrypt zastąpi przy pierwszej instalacji. W `pg_hba.conf` dopuszczamy użytkownika aplikacji z TLS i SCRAM bez zakładania konkretnej podsieci overlay.

## 5. Generowanie certyfikatów i haseł (tylko raz)

Na VM1, z katalogu projektu, uruchomić:

```bash
bash scripts/prepare.sh 192.168.56.105
```

Podstawić faktyczny adres IPv4 Host-only Managera. Skrypt sprawdza, czy adres należy do hosta i czy działa on jako Manager. Tworzy lokalny urząd CA i trzy certyfikaty serwerowe z rozszerzeniem SAN:

| Certyfikat | SAN | Przeznaczenie |
| --- | --- | --- |
| `pki/waf.crt` | IP VM1, DNS `waf` | Klient do Nginx |
| `pki/app.crt` | DNS `app` | Nginx do Gunicorn |
| `pki/postgres.crt` | DNS `db`, DNS `postgres` | Flask do PostgreSQL |
| `pki/ca.crt` | CA | Wspólny certyfikat zaufania |

CA ma ważność 10 lat, certyfikaty serwerowe 365 dni od wygenerowania. Skrypt weryfikuje ich podpisy. Generuje także losowe hasła PostgreSQL (administrator i konto `bekom_app`) oraz klucz sesji Flask, zapisuje je w `.env.local` i przygotowuje `.generated/init.sql` z tym samym hasłem aplikacyjnym.

Prywatne klucze serwerowe oraz certyfikaty WAF i aplikacji są przekazywane za pomocą pięciu zewnętrznych Docker Secrets:

```text
bekom_app_cert
bekom_app_key
bekom_pg_key
bekom_waf_cert
bekom_waf_key
```

Publiczny CA i certyfikat PostgreSQL są Docker Configs. Prywatny klucz CA pozostaje na VM1, nie jest montowany w kontenerach. Skrypt zatrzymuje się, jeżeli istnieje już lokalna konfiguracja lub wskazane Secrets. Nie uruchamiać go ponownie przy każdym restarcie i nie usuwać istniejących sekretów bez zaplanowanej rotacji.

Sprawdzenie:

```bash
docker secret ls
openssl verify -CAfile pki/ca.crt pki/{waf,app,postgres}.crt
openssl x509 -in pki/waf.crt -noout -ext subjectAltName
```

`.env.local`, `pki/` i `.generated/` są wyłączone z Git. Nie publikować ich ani nie przesyłać prywatnych kluczy na Windows. Zachować bezpieczną kopię na potrzeby odtworzenia środowiska. Obecna wersja odtwarza sprawdzoną konfigurację laboratoryjną: hasła aplikacji i bazy są przekazywane w zmiennych środowiskowych, a wygenerowany SQL z hasłem jako Docker Config. Administrator Swarm może uzyskać do nich dostęp; nie jest to docelowe rozwiązanie produkcyjne. W produkcji hasła należałoby przekazywać przez Docker Secrets i skrypt inicjalizacji odczytujący sekret.

## 6. Przygotowanie obrazów i logów

Na VM1 z katalogu projektu:

```bash
docker pull owasp/modsecurity-crs:nginx
docker build -t bekom-app:1.0 ./bekom-app-main
```

Dockerfile buduje obraz Python 3.12 z zależnościami Flask, Gunicorn i psycopg z `requirements.txt`. Uruchamia Gunicorn na HTTPS 5000 z certyfikatem i kluczem dostarczonymi przez Secrets. Nie trzeba instalować Pythona ani Flask na hoście w celu uruchomienia aplikacji. Python na hoście jest używany jedynie przez skrypt przygotowujący.

Na VM2:

```bash
docker pull postgres:17-alpine
```

PostgreSQL nie potrzebuje własnego Dockerfile. Oficjalny obraz inicjalizuje bazę `bekom_db` i tabelę `messages`, tworzy konto `bekom_app` z ograniczonymi uprawnieniami i wykorzystuje nasze pliki konfiguracyjne. Polecenie startowe w Compose kopiuje certyfikaty do katalogu PostgreSQL, ustawia właściciela `postgres` i uprawnienia `600` klucza. Baza używa nazwanego wolumenu `bekom_pg_data` na VM2. Inicjalizacja SQL następuje wyłącznie przy pustym katalogu danych.

Na VM1 przygotować logi (jako root):

```bash
mkdir -p /var/log/bekom-waf
touch /var/log/bekom-waf/{access.log,error.log,modsec_audit.log}
WAF_UID=$(docker run --rm --entrypoint id owasp/modsecurity-crs:nginx -u)
WAF_GID=$(docker run --rm --entrypoint id owasp/modsecurity-crs:nginx -g)
chown -R "$WAF_UID:$WAF_GID" /var/log/bekom-waf
chmod 750 /var/log/bekom-waf
chmod 640 /var/log/bekom-waf/*.log
```

Obraz WAF zawiera Nginx i ModSecurity. Mimo nazwy obrazu nie ładujemy OWASP CRS: podmieniony szablon Nginx wskazuje `bekom-modsecurity.conf`, a ten dołącza tylko `bekom-rules.conf`. Skrypty startowe obrazu mogą nadal wypisywać komunikaty o przygotowaniu CRS.

| Plik WAF | Funkcja |
| --- | --- |
| `nginx-modsecurity.conf.template` | Włączenie modułu i wskazanie własnej konfiguracji |
| `modsecurity.conf` | Tryb `On`, analiza ciała żądania, audit log JSON |
| `custom-rules.conf` | Reguła 10001: blokowanie IP (403); 10002: logowanie Path Traversal w POST bez blokowania; 10003: odrzucanie niepoprawnego ciała żądania (400) |
| `nginx-limits.conf` | 10 żądań/s na IP, burst 20, limit 10 obsługiwanych żądań równoczesnych, timeout nagłówków 5 s |

Reguła 10001 zawiera przykładowy adres `192.0.2.100`, więc nie blokuje domyślnie komputera kolegi. Jeśli wcześniej blokowano inny adres, nie przenosimy tej blokady automatycznie. Własne reguły są minimalną polityką laboratoryjną, a nie odpowiednikiem szerokiej ochrony CRS. Timeout ogranicza utrzymywanie niekompletnych nagłówków; `limit_conn` zlicza połączenia dopiero po odczytaniu pełnego nagłówka.

## 7. Wdrożenie stacka

Na VM1, w katalogu projektu:

```bash
source .env.local
docker stack config -c docker_compose.yml > /dev/null
docker stack deploy --resolve-image never -c docker_compose.yml bekom
```

Nie używać `docker compose up`: to wdrożenie Swarm. `docker stack deploy` nie buduje obrazu aplikacji, dlatego zbudowaliśmy go wcześniej. `--resolve-image never` pozwala korzystać z lokalnego obrazu bez rejestru; Flask jest przypięty do VM1, na której powstał. Obrazy bazowe pobrano na odpowiednich węzłach. W razie zmiany rozmieszczenia usług trzeba zapewnić dostępność obrazu także na nowym węźle.

Nie wypisywać pełnego wyniku `docker stack config` w publicznych logach, bo po interpolacji może zawierać hasła.

```bash
docker stack services bekom
docker stack ps bekom --no-trunc
```

Oczekiwane rozmieszczenie:

| Usługa | Węzeł | Repliki |
| --- | --- | --- |
| `bekom_waf` | `bekom-manager` | 1/1 |
| `bekom_app` | `bekom-manager` | 1/1 |
| `bekom_db` | `bekom-worker` | 1/1 |

Pierwsze uruchomienie PostgreSQL obejmuje inicjalizację bazy i może chwilowo trwać. Sprawdzić logi, zanim uznamy wdrożenie za gotowe:

```bash
docker service logs --tail 60 bekom_db
docker service logs --tail 60 bekom_app
docker service logs --tail 60 bekom_waf
```

## 8. Sprawdzenie poprawnego uruchomienia (bez testów ataków)

Na VM1 (podstawić swój adres):

```bash
MANAGER_IP=192.168.56.105
curl --cacert pki/ca.crt --connect-timeout 5 --max-time 10 \
  -i "https://$MANAGER_IP:8443/health"
```

Oczekiwane HTTP 200 oraz `{"backend_db":"postgresql","status":"ok"}`. Endpoint `/health` potwierdza działanie aplikacji i wybór trybu PostgreSQL, ale nie wykonuje zapytania do bazy.

Sprawdzić TLS 1.2 i weryfikację certyfikatu:

```bash
curl --cacert pki/ca.crt --tlsv1.2 --tls-max 1.2 \
  --max-time 10 -v "https://$MANAGER_IP:8443/health"
```

Oczekiwane: `SSL connection using TLSv1.2`, `SSL certificate verify ok` i HTTP 200. Nie używać `-k` do potwierdzenia weryfikacji TLS.

Na VM1 sprawdzić aktywną konfigurację WAF:

```bash
WAF_ID=$(docker ps -q --filter label=com.docker.swarm.service.name=bekom_waf)
docker exec "$WAF_ID" nginx -t
docker exec "$WAF_ID" nginx -T 2>&1 | grep -E 'modsecurity on|modsecurity_rules_file|proxy_ssl_|proxy_pass|ssl_protocols|client_header_timeout|limit_req|limit_conn'
docker logs "$WAF_ID" 2>&1 | grep 'rules loaded'
```

W poprzednim działającym wdrożeniu otrzymaliśmy:

```text
modsecurity on;
modsecurity_rules_file /etc/nginx/bekom-modsecurity.conf;
proxy_ssl_verify on;
proxy_ssl_trusted_certificate /etc/nginx/bekom-ca.crt;
ModSecurity-nginx ... (rules loaded inline/local/remote: 0/3/0)
```

Ostrzeżenie `ssl_stapling ignored` przy lokalnym CA nie oznacza braku TLS. Jeśli liczba reguł wskazuje na pełne CRS, sprawdzić ścieżkę szablonu oraz aktywną konfigurację.

Sprawdzić segmentację:

```bash
docker network inspect bekom_backend --format '{{json .IPAM.Config}}'
docker network inspect bekom_data --format '{{json .IPAM.Config}}'
```

Sprawdzić połączenie Flask z PostgreSQL, korzystając z funkcji istniejącej w kodzie aplikacji:

```bash
APP_ID=$(docker ps -q --filter label=com.docker.swarm.service.name=bekom_app)
docker exec "$APP_ID" python -c '
from app import get_pg_connection
with get_pg_connection() as conn:
    with conn.cursor() as cur:
        cur.execute("SELECT ssl, version, cipher FROM pg_stat_ssl WHERE pid = pg_backend_pid()")
        print(cur.fetchone())
'
```

Pierwsza wartość musi być `True`; w poprzednim wdrożeniu otrzymano TLS 1.3. Flask korzysta z `sslmode=verify-full` i sprawdza nazwę `db` w certyfikacie. WAF sprawdza certyfikat `app`. Nie wymuszamy TLS 1.2 na wszystkich odcinkach: dopuszczamy TLS 1.2 i nowszy protokół.

### Dostęp z Windows

Skopiować wyłącznie publiczny certyfikat `pki/ca.crt` z VM1 na komputer klienta (np. przez bezpieczny transfer pliku). Aby przeglądarka ufała lokalnemu CA, zaimportować go do magazynu „Zaufane główne urzędy certyfikacji” dla bieżącego użytkownika (np. przez `certmgr.msc`); zrobić to tylko dla własnego CA laboratoryjnego, po zakończeniu laboratorium usunąć to zaufanie. Można sprawdzić odcisk SHA-256 na VM1:

```bash
openssl x509 -in pki/ca.crt -noout -fingerprint -sha256
```

Otworzyć `https://192.168.56.105:8443` (lub rzeczywisty adres wpisany przy generowaniu certyfikatu). Powinna pojawić się tablica wiadomości. Wpisać neutralną wiadomość testową, wysłać i sprawdzić, czy pojawia się na liście oraz czy wyszukiwanie działa.

Na VM2, nie na VM1, można sprawdzić zapis w bazie:

```bash
DB_ID=$(docker ps -q --filter label=com.docker.swarm.service.name=bekom_db)
docker exec -u postgres "$DB_ID" psql -U postgres -d bekom_db \
  -c 'SELECT id, author, content, created_at FROM messages ORDER BY id DESC LIMIT 5;'
```

`docker ps` i `docker exec` dotyczą lokalnego węzła. Jeżeli `DB_ID` jest puste na Managerze, jest to oczekiwane, ponieważ baza działa na Workerze.

## 9. Logi i OSSEC

Na VM1 logi są zachowywane w `/var/log/bekom-waf/`:

```bash
ls -lh /var/log/bekom-waf/
tail -n 10 /var/log/bekom-waf/access.log
tail -n 10 /var/log/bekom-waf/error.log
tail -n 10 /var/log/bekom-waf/modsec_audit.log
```

`access.log` zawiera obsłużone żądania i kody HTTP, `error.log` komunikaty Nginx i ModSecurity, `modsec_audit.log` szczegółowe zdarzenia bezpieczeństwa w JSON. Przy zwykłym ruchu audit log może pozostać pusty. Pliki mogą zawierać dane formularzy lub nagłówki sesji, nie publikować ich bez anonimizacji.

OSSEC nie jest częścią obecnego stacka. Docelowo agent będzie działał na VM1 i przesyłał zdarzenia do OSSEC Managera na VM3. Instalacja, rejestracja agenta, konfiguracja odczytu logów i reguły alertów nie zostały jeszcze wykonane. Późniejsze uruchomienie już skonfigurowanych komponentów odbywa się przez `/var/ossec/bin/ossec-control start`, a sprawdzenie agentów na VM3 przez `/var/ossec/bin/agent_control -l`. Nie wykonywać tych poleceń przed instalacją OSSEC. Nie uznawać integracji SIEM za ukończoną na podstawie samych logów WAF.

## 10. Ponowne uruchomienie i aktualizacje

Po restarcie VM1 i VM2 sprawdzić adresy Host-only, uruchomić Docker (`systemctl start docker`) i na VM1 wykonać:

```bash
docker node ls
docker stack ls
docker stack services bekom
```

Swarm zachowuje stan i odtwarza usługi automatycznie. Nie generować ponownie certyfikatów i haseł. Jeżeli stack został wcześniej usunięty, ponownie załadować `.env.local` i wykonać `docker stack deploy --resolve-image never -c docker_compose.yml bekom`.

Przy aktualizacji kodu Flask zbudować nowy obraz z nowym tagiem i zmienić `image:` usługi `app` w Compose. Przy zmianie pliku Docker Config nadać mu nową nazwę w głównej sekcji `configs` i w odwołaniach usług (np. `bekom_rules_v2`). Nie wystarczy restart kontenera, ponieważ obiekty Config są niemodyfikowalne. Zmiany w `init.sql` nie zostaną wykonane automatycznie na już istniejącym wolumenie. Zmiana hasła w `.env.local` bez aktualizacji roli w bazie przerwie połączenie.

Do aktualizacji używać:

```bash
source .env.local
docker stack config -c docker_compose.yml > /dev/null
docker stack deploy --resolve-image never -c docker_compose.yml bekom
```

Zatrzymanie środowiska na VM1:

```bash
docker stack rm bekom
```

Nie usuwa klastra, zewnętrznych Secrets, logów na hoście ani nazwanego wolumenu PostgreSQL. Wolumen jest lokalny na VM2. Nie usuwać go, jeżeli chcemy zachować dane. Do trwałego przechowywania bazy należy wykonać osobną kopię zapasową.

## 11. Diagnostyka

| Objaw | Co sprawdzić |
| --- | --- |
| `curl` zwraca `HTTP 000` | `ip -br addr`, adres VM1, ścieżka do `pki/ca.crt`, użycie `curl -v` lub `-sS` |
| Brak połączenia z VM1 po restarcie | Trwałość adresu IPv4 Host-only, stan adaptera VirtualBox |
| `0/1` repliki | `docker stack ps bekom --no-trunc`, logi usługi, etykiety węzłów i dostępność obrazów |
| WAF zwraca 502 | Logi Nginx, DNS `app`, certyfikat aplikacji i ustawienia `proxy_ssl_*` |
| Aplikacja nie zapisuje wiadomości | Logi Flask/DB, `pg_hba.conf`, zgodność hasła aplikacji z rolą PostgreSQL, TLS |
| Błąd aktualizacji Config | Zwiększyć wersję nazwy zmienionego Config w obu miejscach Compose |
| Brak logów WAF | Uprawnienia i właściciel `/var/log/bekom-waf`, konfiguracja ścieżek wewnątrz kontenera |

## 12. Stan projektu i zakres tej paczki

W poprzednim klastrze potwierdzono działanie Flask z PostgreSQL przez TLS, HTTPS z weryfikacją certyfikatów, ładowanie trzech własnych reguł ModSecurity, logowanie Path Traversal bez blokowania oraz timeouty Nginx podczas kontrolowanego testu Slowloris. Nie przenosimy poprzednich danych i kluczy. Działanie na nowym komputerze należy potwierdzić zwykłymi testami uruchomienia z rozdziału 8. Reguła IP jest skonfigurowana, ale brak przedstawionego tutaj potwierdzenia testu jej blokowania. Integracja OSSEC i końcowy hardening hosta VM2 pozostają do wykonania. Konfiguracja PostgreSQL ogranicza już dostęp do TLS, SCRAM i uprawnień użytkownika aplikacyjnego; nie oznacza to ukończenia hardeningu całego systemu operacyjnego.

Dokumentacja techniczna: [Docker Swarm](https://docs.docker.com/engine/swarm/), [Docker Configs](https://docs.docker.com/engine/swarm/configs/), [PostgreSQL Official Image](https://hub.docker.com/_/postgres), [Docker stack deploy](https://docs.docker.com/reference/cli/docker/stack/deploy/).
