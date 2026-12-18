# AZ-104 · Sieci w Azure i laboratorium Secure Container Apps

**Jak korzystać z instrukcji**  
Wersja do samodzielnej pracy, 17 grudnia 2026 r. Nazwy przycisków podano po angielsku. Wyniki to kryteria do sprawdzenia w Twojej subskrypcji. Podczas redakcji nie wdrażano środowiska w Azure.

| Jeśli masz czas na… | Wykonaj | Co zabierzesz z ćwiczenia |
|---|---|---|
| 2–3 godziny | A1–A4 | Dwie sieci, peering, trasa, wynik testu NSG i dostęp administracyjny |
| Kolejne 2–3 godziny | A5–A8 z uruchomionymi A1–A4 | Dowód różnicy między dwoma typami endpointów, DNS, uszkodzona i naprawiona sonda, monitoring |
| 1–2 dłuższe sesje | Część B, niezależna od A | Działające API .NET, prywatny SQL, ACR, Managed Identity, opcjonalny Key Vault |

**Ocena wersji wyjściowej.** Najlepszy fragment to weryfikacja prywatnej ścieżki do SQL i ACR z wnętrza aplikacji. Dla AZ-104 brakowało samodzielnych zadań z routingu, równoważenia ruchu, filtrowania na NIC i dostępu administracyjnego. Dlatego najpierw wykonaj A. Część B zachowuje projekt Orders i pokazuje te same mechanizmy w aplikacji. Przed egzaminem możesz pominąć własny kod, ACR Premium i SQL.

[Zakres Microsoft AZ-104](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-104) · [ścieżka sieciowa Microsoft Learn](https://learn.microsoft.com/en-us/training/paths/az-104-manage-virtual-networks/) · [oficjalne laboratoria 04–06](https://microsoftlearning.github.io/AZ-104-MicrosoftAzureAdministrator/)

**Skróty**  
[Sieci](#sieci) · [Storage i Private Link](#storage) · [Load Balancer](#lb) · [Projekt Orders](#orders) · [Budowa API](#api) · [Diagnostyka](#diag) · [Usuwanie zasobów](#cleanup)

### Mapa celów egzaminu

Sieci to **15–20%** egzaminu według zakresu dostępnego w dniu opracowania. Oddzielnie przygotuj Entra ID i governance, Storage, compute oraz monitoring z backupem. Ćwiczenia poniżej dotykają części tych dziedzin, ale nie pokrywają całego AZ-104.

| Umiejętność | Gdzie ćwiczysz | Dowód zaliczenia |
|---|---|---|
| VNet, subnet, public IP, peering | A1–A3 | Potrafisz przewidzieć adresy i wyjaśnić zmianę po zestawieniu peeringu. |
| UDR, diagnostyka połączeń | A3–A4 | Rozpoznajesz odrzucenie przez trasę pomimo wyniku Allow w NSG. |
| NSG, ASG, effective rules | A2, A4 | Wskazujesz konkretną regułę, kierunek i priorytet. |
| Azure Bastion | A2 | Masz sesję SSH bez reguły SSH z internetu. |
| Service Endpoint i Private Endpoint | A5, B7 | Dla tego samego konta Storage umiesz porównać adresy docelowe i zakres dostępu. |
| Azure DNS | A5–A6 | Odróżniasz serwer autorytatywny od resolvera klienta oraz link DNS od peeringu. |
| Standard Load Balancer i diagnostyka | A7 | Psujesz i naprawiasz sondę bez zmiany usługi. |
| Network Watcher i Connection Monitor | A3, A4, A8 | Odróżniasz jednorazową diagnozę od ciągłego monitorowania. |

### Przygotowanie obu części

1. Użyj własnej subskrypcji szkoleniowej. Sprawdź bieżący katalog Entra i subskrypcję. Do A potrzebujesz zarządzania siecią, VM, Storage i możliwości nadawania ról do danych. Do B przyda się też możliwość ustanowienia administratora Entra na nowym serwerze SQL. Sam Contributor nie przydziela ról RBAC.
2. Ustaw [budżet i alerty](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/tutorial-acm-create-budgets). Budżet nie wyłącza usług. Policz opłaty za VM, dyski, publiczne IPv4, strefy DNS, prywatne endpointy, LB, monitoring i ewentualny dedykowany Bastion. Użyj [kalkulatora](https://azure.microsoft.com/en-us/pricing/calculator/).
3. Polecenia `az` wykonuj w Bash z Azure CLI. Polecenia `curl` do prywatnych IP wykonuj na wskazanej VM. Zwykły Cloud Shell i Twój laptop nie są w tych sieciach. Używaj tylko danych testowych.
4. Sprawdź, że nazwy grup są wolne. Jeśli którakolwiek już istnieje, wybierz nową i zmień ją wszędzie w odpowiedniej części. Przed usuwaniem zasobów ponownie sprawdź subskrypcję.

```bash
az account show --query '{subscription:name,id:id,tenant:tenantId}' -o table
az group exists -n rg-az104-net
az group exists -n rg-orders-dev
```

<a id="sieci"></a>

## Część A · Sieci egzaminacyjne

```mermaid
flowchart TD
    C["vm-client • 10.21.1.0/24"] --> P["Peering obu sieci"]
    P --> L["Wewnętrzny LB • 10.20.1.10"]
    L --> W["vm-web • port 8080"]
    P --> W
    C --> S["Storage przez Service Endpoint"]
    C --> E["Private Endpoint w sieci klienta"]
    E --> B["Ten sam Blob Storage"]
    S --> B
```

### A1. Dwie sieci i plan adresacji

1. W portalu utwórz `rg-az104-net` w West Europe. W obu kreatorach VNet wybierz tę grupę i region, domyślny DNS Azure, bez Azure Firewall i NAT Gateway. Zastąp proponowane adresacje własnymi. Usuń niepotrzebną podsieć domyślną, zanim dodałbyś ją po raz drugi.
2. Utwórz zasoby z tabeli. Zachowaj osobną podsieć na Private Endpoint. Nie deleguj tych podsieci do usług.
3. Dla każdej podsieci VM utwórz i skojarz **jeden NSG na podsieci**. Na razie zostaw reguły domyślne. Gdy w kreatorze VM pojawi się dodatkowy NSG na karcie, wybierz `None` dopiero po sprawdzeniu NSG podsieci.

| Sieć | Podsieć | NSG |
|---|---|---|
| `vnet-web` · `10.20.0.0/16` | `snet-web` · `10.20.1.0/24` | `nsg-web` |
| `vnet-client` · `10.21.0.0/16` | `snet-client` · `10.21.1.0/24` | `nsg-client` |
| `vnet-client` | `snet-pe` · `10.21.2.0/27` | Bez zmian w tym ćwiczeniu |

**Sprawdź sam.** W `/27` masz 32 adresy, z czego 27 pozostaje po rezerwacjach Azure. Dlaczego dwóch VNetów z tą samą przestrzenią `10.20.0.0/16` nie połączysz bezpośrednio peeringiem?

[Sieci VNet](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-overview) · [wyjście do internetu z prywatnych podsieci](https://learn.microsoft.com/en-us/azure/virtual-network/ip-services/default-outbound-access)

### A2. Publiczne IP, VM i Bastion

1. W `Public IP addresses → Create` utwórz `pip-web` i `pip-client`, IPv4 Standard, Static, region West Europe. Dopasuj ustawienie stref do VM. Przypniemy IP do NIC dla jawnego wyjścia do internetu, potrzebnego m.in. narzędziom VM. Nie dodawaj reguł przychodzących z Internetu. Nowe VNety tworzone nowszym API po 31 marca 2026 r. mogą domyślnie mieć prywatne podsieci.
2. Utwórz dwie małe VM Ubuntu LTS z Pythonem 3, kontem `azureuser`, kluczem SSH, pojedynczą kartą sieciową i ustawieniem `Public inbound ports → None`. Wybierz odpowiednio `vm-web` w `snet-web` z `pip-web` oraz `vm-client` w `snet-client` z `pip-client`. Nie używaj reguły otwierającej port 22 dla wszystkich. Sprawdź, że adres `10.20.1.10` jest wolny na potrzeby LB.
3. Na ekranie każdej VM zapisz jej rzeczywisty prywatny adres jako `WEB_IP` i `CLIENT_IP`. To oznaczenia do podstawienia w dalszych krokach. W `Application security groups` utwórz `asg-web` w tym regionie. W ustawieniach sieciowych `vm-web` dodaj jej NIC do `asg-web`. Nie dołączaj tam karty z drugiej sieci.
4. W `vm-web → Run command → RunShellScript` wykonaj poniższy skrypt. Serwuje tylko katalog z fikcyjną odpowiedzią. Jeśli powtarzasz skrypt, najpierw zatrzymaj poprzednią usługę poleceniem `systemctl stop lab-web`.

```bash
set -eu
mkdir -p /opt/lab-web
printf 'web-1\n' > /opt/lab-web/index.html
systemd-run --unit=lab-web --property=User=nobody /usr/bin/python3 -m http.server 8080 --directory /opt/lab-web
sleep 2
curl -fsS http://127.0.0.1:8080/
```

5. Otwórz `vm-client → Connect → Bastion`. Wybierz **Developer** w sieci klienta, sprawdź możliwość bezpłatnego wdrożenia i połącz się kluczem SSH. Użyj klucza właściwego dla tej VM. Sprawdź `hostname` i `ip -br addr`. Nie zakładaj, że Developer obsłuży maszynę w peered VNet. Dedykowany Bastion wymaga osobnej `AzureBastionSubnet` o rozmiarze co najmniej /26, jest płatny i nie jest potrzebny w tym wariancie. Jeżeli Developer nie jest dostępny, wykonaj komendy klienta przez Run Command i oznacz ćwiczenie z Bastion jako niewykonane.
6. W sesji klienta ustaw `WEB_IP` na faktyczny adres. Przed peeringiem sprawdź `curl --connect-timeout 4 "http://$WEB_IP:8080/"`. Oczekuj braku połączenia. Zachowaj sesję lub po ponownym połączeniu ponów przypisanie zmiennej.

**Wynik.** Serwis odpowiada lokalnie `web-1`. Sam publiczny adres nie otwiera portu przychodzącego. Dla Bastion ruch administracyjny dociera do prywatnego adresu VM.

[Public IP](https://learn.microsoft.com/en-us/azure/virtual-network/ip-services/create-public-ip-portal) · [Ubuntu VM](https://learn.microsoft.com/en-us/azure/virtual-machines/linux/quick-create-portal) · [Run Command](https://learn.microsoft.com/en-us/azure/virtual-machines/linux/run-command) · [Bastion](https://learn.microsoft.com/en-us/azure/bastion/quickstart-host-portal) · [porównanie SKU](https://learn.microsoft.com/en-us/azure/bastion/bastion-sku-comparison) · [ASG](https://learn.microsoft.com/en-us/azure/virtual-network/application-security-groups)

### A3. Peering i trasa, która odrzuca pakiet

1. `vnet-client → Peerings → Add`. Wybierz `vnet-web` i obie nazwy połączeń. Zezwól na dostęp między sieciami w obu kierunkach. Nie włączaj gateway transit ani ruchu przekazywanego przez urządzenie sieciowe. Poczekaj na `Connected` w obie strony.
2. Na `vm-client` powtórz `curl --connect-timeout 4 "http://$WEB_IP:8080/"`. Oczekuj `web-1`. W `NIC klienta → Effective routes` znajdź aktywną trasę do `10.20.0.0/16` przez peering. W `Network Watcher → Next hop` wskaż VM klienta, jej prywatny IP i rzeczywisty prywatny IP serwera.
3. Utwórz `rt-client`, powiąż **tylko** z `snet-client`. Dodaj trasę `drop-web` do pojedynczego adresu serwera z maską `/32`, typ następnego skoku `None`. Nie używaj `0.0.0.0/0`.
4. Ponów Next hop, Effective routes i nowe żądanie. Po propagacji trasa /32 wygrywa z /16, a pakiet jest odrzucany. NSG może nadal pokazywać Allow. Usuń `drop-web`, odłącz tabelę i sprawdź powrót `web-1`.
5. Odpowiedz, co wydarzy się, gdy do `vnet-web` dołączysz trzecią sieć bez bezpośredniego połączenia z klientem. Sam peering nie zapewnia tranzytu.

[Peering krok po kroku](https://learn.microsoft.com/en-us/azure/virtual-network/tutorial-connect-virtual-networks-portal) · [trasy UDR](https://learn.microsoft.com/en-us/azure/virtual-network/tutorial-create-route-table) · [Network Watcher Next hop](https://learn.microsoft.com/en-us/azure/network-watcher/next-hop-overview)

### A4. NSG i reguły efektywne

Na `nsg-web` dodaj poniższe reguły **inbound**. Port źródłowy pozostaw `*`. Priorytety są przykładowe i muszą być wolne. Źródło klienta określasz prefiksem, ponieważ jego NIC jest w innej sieci.

| Priorytet | Nazwa | Źródło | Cel | TCP | Akcja |
|---:|---|---|---|---:|---|
| 100 | `lb-probe` | Service tag `AzureLoadBalancer` | `asg-web` | 8080 | Allow |
| 110 | `client-web` | `10.21.1.0/24` | `asg-web` | 8080 | Allow |
| 120 | `deny-other-web` | Any | `asg-web` | 8080 | Deny |

1. Sprawdź nowe żądanie z klienta. Na NIC serwera otwórz `Effective security rules`. Wskaż nazwę reguły zezwalającej. Dlaczego samo dodanie reguły Allow nie zawęziłoby domyślnej reguły `AllowVNetInBound`?
2. `Network Watcher → IP flow verify`. Wybierz `vm-web`, inbound, TCP, lokalny prywatny IP serwera i port 8080, zdalny prywatny IP klienta i przykładowy port 52000. Oczekuj `Allow` i reguły `client-web`.
3. Zmień priorytet reguły `client-web` na 130. Powtórz IP flow verify i świeże żądanie. Teraz wygrywa Deny o priorytecie 120. Przywróć 110 i potwierdź sukces.
4. W `Connection troubleshoot` wybierz źródło `vm-client` i docelowy prywatny IP serwera na TCP 8080. Jeśli portal wymaga rozszerzenia Network Watcher Agent, zainstaluj je w laboratorium. Porównaj test połączenia z oceną samych reguł NSG. Gdy występuje NSG i na NIC, i na podsieci, obie warstwy muszą przepuścić ruch.

[Reguły efektywne](https://learn.microsoft.com/en-us/azure/network-watcher/effective-security-rules-overview) · [IP flow verify](https://learn.microsoft.com/en-us/azure/network-watcher/ip-flow-verify-overview) · [Connection troubleshoot](https://learn.microsoft.com/en-us/azure/network-watcher/connection-troubleshoot-overview)

<a id="storage"></a>

### A5. Ten sam Blob przez dwa różne endpointy

1. Utwórz StorageV2 Standard LRS w West Europe, z unikalną nazwą. Zablokuj anonimowy dostęp do blobów. Na czas konfiguracji włącz dostęp sieciowy z wybranych sieci i dodaj własny publiczny IPv4. Nadaj sobie `Storage Blob Data Contributor` w zakresie konta laboratoryjnego. Przez portal z Entra utwórz prywatny kontener `test` i plik `hello.txt` o treści `network-ok`.
2. `vm-client → Identity → System assigned → On`. W IAM kontenera `test` przypisz tej VM rolę `Storage Blob Data Reader`. Odczekaj propagację. Na `snet-client` włącz `Service endpoints → Microsoft.Storage`, następnie w zaporze konta Storage dodaj tę podsieć jako dozwoloną. Wyłącz zbędne wyjątki. To są **dwie** konfiguracje.
3. Na VM klienta podstaw nazwę konta i wykonaj poniższy test. Token pozostaje w pamięci skryptu. Nie wklejaj go do logów. Skrypt zakłada Ubuntu z Pythonem 3 i włączoną tożsamość systemową.

```bash
export ACCOUNT='wpisznazwe'
cat > "$HOME/checkblob.py" <<'PY'
import os, json, socket, urllib.request as req
host = os.environ["ACCOUNT"] + ".blob.core.windows.net"
print("DNS", socket.gethostbyname(host))
url = ("http://169.254.169.254/metadata/identity/oauth2/token"
       "?api-version=2018-02-01&resource=https%3A%2F%2Fstorage.azure.com%2F")
imds = req.build_opener(req.ProxyHandler({}))
with imds.open(req.Request(url, headers={"Metadata":"true"}), timeout=5) as r:
    token = json.load(r)["access_token"]
headers = {"Authorization":"Bearer " + token, "x-ms-version":"2023-11-03"}
with req.urlopen(req.Request("https://" + host + "/test/hello.txt", headers=headers), timeout=10) as r:
    print(r.status, r.read(64).decode())
PY
python3 "$HOME/checkblob.py"
```

4. Oczekuj publicznego adresu DNS i `200 network-ok`. Usuń z zapory Storage tylko regułę dla podsieci klienta, zachowując tryb wybranych sieci. Po propagacji ponów test. Oczekuj 403. Przywróć regułę i potwierdź 200.
5. `Storage → Networking → Private endpoint connections → Create`. Wybierz subresource `blob`, `vnet-client/snet-pe`, integrację ze strefą `privatelink.blob.core.windows.net`, link do `vnet-client`, rejestrację automatyczną wyłącz. Sprawdź stan Approved, adres NIC endpointu i rekord A.
6. Powtórz skrypt po wygaśnięciu cache DNS. Przy niezmienionym zwykłym FQDN zobaczysz prywatne IP z `10.21.2.0/27`. Dopiero wtedy ustaw publiczny dostęp do Storage na Disabled. Powtórz test na VM i spróbuj odczytać blob z laptopa spoza sieci przy prawidłowych rolach. Z VM oczekuj 200, z laptopa braku dostępu do danych.
7. Dodatkowy eksperyment z DNS. Z `vm-web` przez Run Command wykonaj `getent ahostsv4 NAZWA.blob.core.windows.net`. Bez linku do `vnet-web` oczekuj braku właściwego prywatnego IP. Dodaj link strefy do `vnet-web` bez rejestracji i powtórz po upływie TTL. Peering umożliwia przesyłanie pakietów, link strefy decyduje o widoczności rekordów. Nie nadawaj serwerowi praw do dokumentu.

| Cecha | Service Endpoint | Private Endpoint |
|---|---|---|
| IP usługi widziany przez klienta | Publiczny | Prywatny adres NIC w podsieci |
| Co umożliwia dostęp sieciowy | Endpoint na podsieci i reguła sieciowa usługi | Zatwierdzony PE, trasa i prawidłowe rozwiązywanie nazwy |
| Czy test wymaga roli do danych | Tak | Tak |
| Co po wyłączeniu publicznego endpointu konta | Ta ścieżka nie wystarcza | Działa przez PE |

[Service Endpoint](https://learn.microsoft.com/en-us/azure/virtual-network/tutorial-restrict-network-access-to-resources) · [reguły Storage](https://learn.microsoft.com/en-us/azure/storage/common/storage-network-security-virtual-networks) · [tożsamość VM i Storage](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/tutorial-linux-vm-access-storage) · [role danych](https://learn.microsoft.com/en-us/azure/storage/common/storage-auth-aad-rbac-cli) · [strefy Private Link](https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-dns)

### A6. Publiczna strefa Azure DNS

1. W `DNS zones` utwórz **publiczną** strefę ćwiczeniową, np. `az104-unikalny.example.org`. Użyj jej wyłącznie do zapytań bezpośrednio do przydzielonych serwerów DNS. Nie zmieniaj delegacji cudzej ani produkcyjnej domeny. Nie potrzebujesz zakupu domeny.
2. Dodaj `web` typu A, TTL 60 sekund, adres dokumentacyjny `192.0.2.10` i `api` typu CNAME wskazujący pełną nazwę `web.az104-unikalny.example.org.`. Nie używaj rzeczywistego IP usługi.
3. Z Overview skopiuj jedną nazwę serwera NS. Na komputerze z `nslookup` wykonaj `nslookup -type=A web.az104-unikalny.example.org NAZWA_SERWERA_NS` i analogiczne zapytanie o `-type=CNAME` dla `api`. Podstaw nazwy swojej strefy i serwera. 
4. Oczekuj rekordu A na serwerze autorytatywnym. Zwykły resolver bez delegacji od rodzica nie musi go widzieć. Wyjaśnij różnicę między delegacją NS a linkiem VNet.

[Publiczna strefa i rekordy w portalu](https://learn.microsoft.com/en-us/azure/dns/dns-getstarted-portal)

<a id="lb"></a>

### A7. Wewnętrzny Load Balancer i awaria sondy

1. W `Load balancers → Create` wybierz Standard, Internal, Regional, West Europe. Frontend `fe-web` w `vnet-web/snet-web`, prywatny statyczny `10.20.1.10` lub inny wolny adres tej podsieci.
2. Utwórz pulę `pool-web` typu NIC, dołącz prywatną konfigurację karty `vm-web`. Utwórz sondę `probe-web` HTTP na porcie 8080, ścieżka `/`. Reguła `rule-web` ma przekazywać TCP 80 z frontendu na 8080 puli, z tą sondą i wyłączonym Floating IP.
3. Z `vm-client` wykonaj `curl -fsS --max-time 8 http://10.20.1.10/`. Sprawdź odpowiedź `web-1` oraz Health Probe Status. Testuj z osobnego klienta spoza puli. Jedna VM wystarcza do diagnostyki, ale nie zapewnia redundancji.
4. W sondzie zmień wyłącznie ścieżkę na `/brak`. Serwer zwróci 404. Poczekaj na kilka prób i stan Unhealthy. Sprawdź nowe połączenie z frontendem oraz bezpośrednie `curl "http://$WEB_IP:8080/"`. Pierwsze nie powinno działać przy braku zdrowych backendów. Drugie nadal działa.
5. Przywróć `/`. Zapisz czas powrotu do zdrowia i potwierdź odpowiedź. Gdy sonda jest zdrowa, a klient nie działa, sprawdź regułę LB, trasę i regułę NSG dla **adresu klienta**. Tag `AzureLoadBalancer` w A4 służy sondom.
6. Opcjonalnie dołącz drugą VM z `web-2`, tym samym ASG i działającym serwisem. Zatrzymaj usługę na pierwszej VM i po wykryciu awarii sprawdź, czy nowe żądania obsługuje drugi backend. Nie oczekuj ścisłego przeplatania odpowiedzi.

[Wewnętrzny Standard Load Balancer](https://learn.microsoft.com/en-us/azure/load-balancer/quickstart-load-balancer-standard-internal-portal) · [diagnoza sondy](https://learn.microsoft.com/en-us/troubleshoot/azure/load-balancer/load-balancer-troubleshoot-health-probe-status)

### A8. Monitoring, powtórka i sprzątanie

1. `Network Watcher → Connection Monitor → Create`. Wybierz grupę laboratoryjną, źródło `vm-client` i test do prywatnego adresu `vm-web` po TCP 8080. Skonfiguruj wymagane rozszerzenie źródła i docelowy Log Analytics workspace laboratoryjny. Zanotuj grupę, w której zapisano monitor. Poczekaj na próbki. 
2. Zmień na chwilę priorytet jak w A4, potwierdź nieudane próby i przywróć 110. Sprawdź, czy monitor znów raportuje sukces. Odróżnij wynik historyczny od jednorazowego Connection troubleshoot.
3. Zapisz w notatkach dla każdej awarii hipotezę, wynik polecenia, przyczynę, zmianę i dowód naprawy. Bez portalu odpowiedz na trzy pytania.

| Pytanie kontrolne | Odpowiedź do porównania po próbie |
|---|---|
| IP flow verify zwraca Allow. Dlaczego połączenie wygasa? | Sprawdź Next hop i /32 typu None, a potem proces nasłuchujący. NSG to tylko jedna warstwa. |
| Storage zwraca 403 po wdrożeniu PE. Co sprawdzisz? | Adres DNS z właściwego źródła, status PE, ustawienia sieci Storage, odbiorcę tokenu i RBAC do danych. |
| Sonda jest zielona, klient nie wchodzi. Co to dowodzi? | Działa ścieżka sondy. Osobno sprawdź regułę frontendu i dostęp klienta do backendu. |

4. Usuń utworzony przez siebie Connection Monitor, jeśli jest poza grupą. Sprawdź też zasób Bastion, PIP, dyski, strefy i workspace. Nie usuwaj współdzielonego `NetworkWatcherRG`. Gdy zapiszesz wyniki, usuń przez portal **wyłącznie** sprawdzoną grupę `rg-az104-net`. Sprawdź w Cost Management pozostałe zasoby. Część B nie wymaga utrzymania A.

[Connection Monitor](https://learn.microsoft.com/en-us/azure/network-watcher/connection-monitor-create-using-portal) · [Network Watcher](https://learn.microsoft.com/en-us/azure/network-watcher/network-watcher-monitoring-overview)

---

<a id="orders"></a>

## Część B · Orders na Azure Container Apps

Najpierw przeczytaj kroki 6–9, aby zbudować obrazy i przygotować dostęp administracyjny przed zamknięciem sieci. W krótkim wariancie użyj ACR Basic z obrazami dostępnymi wyłącznie po uwierzytelnieniu, pomiń etap 9 oraz pozycje kontrolne związane z prywatnym ACR i v3. W pełnym wariancie zastosuj Premium według instrukcji. Płatne zasoby twórz na czas sesji.

### Architektura i nazewnictwo

Aplikacja `orders` to proste API obsługi zamówień. Projekt wykonujemy najpierw w Azure Portal i Azure CLI, a później można odtworzyć go w Terraform lub Bicep.

### Cele końcowe

- Publiczny dostęp do demonstracyjnego API przez HTTPS (najlepiej ograniczony do własnego adresu IP).
- Pobieranie obrazów z Azure Container Registry za pomocą Managed Identity.
- Wyłączony publiczny dostęp do ACR i Azure SQL.
- Prywatna komunikacja z usługami PaaS przez Private Endpoints i Private DNS.
- Uwierzytelnianie SQL za pomocą Microsoft Entra ID, bez hasła w aplikacji.
- Logi w Log Analytics; opcjonalny Key Vault oraz kontrola ruchu za pomocą NSG.

### Schemat architektury

```mermaid
flowchart TD
    U["Klient z dozwolonego IP"] -->|HTTPS| A["Orders API na Container Apps"]
    A -->|TCP 1433| S["Private Endpoint SQL"]
    S --> DB["Azure SQL"]
    R["Środowisko ACA"] -->|HTTPS| P["Private Endpoint ACR"]
    P --> CR["ACR Premium"]
    A --> K["Private Endpoint Key Vault • opcja"]
    D["Private DNS stref połączonych z VNet"] -.-> A
```

Usługi PaaS pozostają zarządzanymi usługami Azure, a ich Private Endpoints znajdują się w VNet.

### Konwencja nazw — Microsoft Cloud Adoption Framework

Microsoft rekomenduje skróty typów zasobów oraz stosowanie komponentów nazwy takich jak workload, środowisko, region i numer instancji. Konkretna kolejność i zakres komponentów zależą od organizacji. Przyjmujemy workload `orders`, środowisko `dev`, region West Europe (`weu`) i instancję `001`.

| Resource | Nazwa |
|---|---|
| Resource Group | `rg-orders-dev` |
| Virtual Network | `vnet-orders-dev-weu` |
| Subnet — Container Apps | `snet-aca` |
| Subnet — Private Endpoints | `snet-pep` |
| Subnet — management | `snet-mgmt` |
| NSG — Container Apps | `nsg-aca-orders-dev` |
| NSG — Private Endpoints | `nsg-pep-orders-dev` |
| Container Apps Environment | `cae-orders-dev-weu` |
| Container App | `ca-orders-api-dev` |
| Container Registry | `crordersdev001` |
| Managed Identity — ACR | `id-orders-acr-dev-weu-001` |
| Managed Identity — API | `id-orders-api-dev-weu-001` |
| SQL logical server | `sql-orders-dev-001` |
| SQL Database | `sqldb-orders-dev` |
| Private Endpoint — ACR | `pep-cr-orders-dev` |
| Private Endpoint — SQL | `pep-sql-orders-dev` |
| Private Endpoint — Key Vault | `pep-kv-orders-dev` |
| Log Analytics Workspace | `log-orders-dev-weu` |
| Key Vault | `kv-orders-dev-001` |
| Storage Account (rozszerzenie) | `stordersdev001` |
| Route Table (rozszerzenie) | `rt-orders-dev-weu` |
| NAT Gateway (rozszerzenie) | `ng-orders-dev-weu` |

**Wyjątki:** ACR i Storage Account nie dopuszczają myślników; nazwy ACR, SQL logical server, Key Vault i Storage Account muszą być globalnie unikalne. Jeśli zmienisz sufiks `001`, zaktualizuj wszystkie polecenia, FQDN i connection stringi. Private DNS Zones mają nazwy wynikające z wymagań konkretnej usługi. Przy ACR korzystaj z faktycznej wartości `loginServer`, ponieważ opcje zabezpieczenia nazwy DNS mogą zmienić FQDN.

### Dokumentacja Microsoft

- [Define your naming convention](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/azure-best-practices/resource-naming)
- [Abbreviation recommendations for Azure resources](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/azure-best-practices/resource-abbreviations)
- [Define your tagging strategy](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/azure-best-practices/resource-tagging)
- [Naming rules and restrictions](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/resource-name-rules)

### Wymagania i koszty

Potrzebujesz subskrypcji Azure, dostępu do Azure Portal, Azure CLI (Cloud Shell Bash lub lokalny terminal) i uprawnień do tworzenia zasobów oraz przypisywania ról IAM. Do własnego API potrzebny jest .NET 10 SDK. Docker lokalnie nie jest konieczny, ponieważ wykorzystamy ACR Tasks.

**Uwaga:** ACR Premium, Private Endpoints, Azure SQL, Log Analytics i inne zasoby mogą generować koszty także wtedy, gdy nie korzystasz aktywnie z API. Ustaw budżet w Cost Management (alert nie zatrzymuje automatycznie wydatków) i usuń zasoby po zakończeniu laboratorium. Harmonogram nauki nie wymaga utrzymywania całej infrastruktury przez dwa tygodnie.

---

## Etap 1 — Resource Group i tagi

**Cel:** organizacja zasobów i przygotowanie projektu.

### 1.1. Resource Group

Azure Portal → Resource groups → Create.

| Ustawienie | Wartość |
|---|---|
| Resource group | `rg-orders-dev` |
| Region | West Europe |
| Subscription | Twoja subskrypcja |

### 1.2. Tagi

| Tag | Value |
|---|---|
| `application` | `orders` |
| `environment` | `dev` |
| `project` | `azure-networking-lab` |
| `managed-by` | `manual` |
| `purpose` | `learning` |

Przy późniejszej automatyzacji zmień `managed-by` na `terraform`. Tagi RG nie są automatycznie dziedziczone przez wszystkie zasoby; możesz przypisywać je osobno lub użyć Azure Policy.

Alternatywa CLI:

```bash
az group create \
  --name rg-orders-dev \
  --location westeurope \
  --tags application=orders environment=dev project=azure-networking-lab managed-by=manual purpose=learning
```

**Weryfikacja:** grupa istnieje w wybranej subskrypcji, ma właściwą nazwę i tagi.

### Dokumentacja Microsoft

- [Manage Azure resource groups](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/manage-resource-groups-portal)
- [Apply tags to Azure resources](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/tag-resources)

---

## Etap 2 — VNet i podsieci

**Cel:** przygotowanie sieci dla Container Apps Environment i prywatnych endpointów.

### 2.1. Utwórz VNet

Azure Portal → Virtual networks → Create.

| Ustawienie | Wartość |
|---|---|
| Resource group | `rg-orders-dev` |
| Name | `vnet-orders-dev-weu` |
| Region | West Europe |
| Address space | `10.10.0.0/16` |

### 2.2. Utwórz podsieci

| Subnet | CIDR | Przeznaczenie |
|---|---|---|
| `snet-aca` | `10.10.1.0/24` | Container Apps Environment |
| `snet-pep` | `10.10.2.0/24` | Private Endpoints ACR, SQL, Key Vault |
| `snet-mgmt` | `10.10.3.0/24` | Opcjonalna VM administracyjna lub agent CI/CD |

VNet `/16` ma 65 536 adresów. Każda podsieć `/24` ma 256 adresów, z których Azure rezerwuje 5; konkretna usługa może rezerwować dodatkowe adresy.

### 2.3. Subnet Delegation

`vnet-orders-dev-weu → Subnets → snet-aca`

```text
Subnet delegation: Microsoft.App/environments
```

Pozostałe podsieci pozostaw bez delegacji. Środowisko typu Workload Profiles potrzebuje dedykowanej podsieci; minimalny rozmiar to `/27`, ale wybieramy `/24`, aby zostawić zapas na skalowanie. Nie umieszczaj Private Endpointów w delegowanej podsieci ACA.

**Weryfikacja:** podsieci nie nakładają się, `snet-aca` ma właściwą delegację, a `snet-pep` jest osobna.

**Czego się uczysz:** CIDR, segmentacja, delegacja i planowanie adresów IP.

### Dokumentacja Microsoft

- [Introduction to Azure Virtual Networks](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-overview)
- [Introduction to Azure Virtual Networks — moduł szkoleniowy](https://learn.microsoft.com/en-us/training/modules/introduction-to-azure-virtual-networks/)
- [Integrate a VNet with Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/vnet-custom)

---

## Etap 3 — Azure Container Registry

**Cel:** własny rejestr obrazów kontenerowych.

### 3.1. Utwórz ACR

Azure Portal → Container registries → Create.

| Ustawienie | Wartość |
|---|---|
| Resource group | `rg-orders-dev` |
| Registry name | `crordersdev001` |
| Location | West Europe |
| SKU | Premium |
| Admin user | Disabled |
| Public network access | Enabled — tymczasowo |

Premium jest wymagany do Private Endpoint. Początkowo pozostawiamy publiczny dostęp sieciowy, aby łatwo przesłać obrazy i przetestować działanie aplikacji. Nie oznacza to anonimowego dostępu do obrazów.

**Wybór trybu ról.** Do powtarzalnego laboratorium wybierz przy tworzeniu rejestru `RBAC Registry Permissions`, jeśli jest dostępny. W trybie ABAC zajrzyj do [ról ACR](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-rbac-built-in-roles-overview). Konto wykonujące import może potrzebować `Container Registry Data Importer and Data Reader`, a do szybkich kompilacji odrębnych uprawnień ACR Tasks i zapisu obrazu. Przy ograniczeniach ACR Tasks użyj lokalnego Dockera, `az acr login`, następnie `docker build -t "$LOGIN_SERVER/orders-api:v2" .` oraz `docker push "$LOGIN_SERVER/orders-api:v2"` przed zamknięciem dostępu. Analogicznie zbuduj v3. Tożsamość aplikacji pobierającej obrazy nie potrzebuje praw do budowania.

### 3.2. Zaimportuj pierwszy obraz

Na początku użyjemy gotowego obrazu demonstracyjnego Microsoftu, a nie własnego kodu. Cloud Shell (Bash):

```bash
az acr import \
  --name crordersdev001 \
  --source mcr.microsoft.com/k8se/quickstart:latest \
  --image orders-api:v1

az acr repository list \
  --name crordersdev001 \
  --output table

az acr repository show-tags \
  --name crordersdev001 \
  --repository orders-api \
  --output table
```

Portal → `crordersdev001 → Repositories → orders-api`. Oczekiwany tag: `v1`.

Przykładowy URI obrazu: `crordersdev001.azurecr.io/orders-api:v1`.

### Dokumentacja Microsoft

- [Create an Azure Container Registry using Azure Portal](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-get-started-portal)
- [Import container images to ACR](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-import-images)
- [Azure Container Registry service tiers](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-skus)

---

## Etap 4 — Managed Identity dla ACR

**Cel:** pobieranie obrazów bez zapisywania loginu i hasła.

### 4.1. Utwórz User Assigned Managed Identity

Azure Portal → Managed Identities → Create.

| Ustawienie | Wartość |
|---|---|
| Name | `id-orders-acr-dev-weu-001` |
| Resource group | `rg-orders-dev` |
| Region | West Europe |

User Assigned Managed Identity można utworzyć i nadać jej uprawnienia przed utworzeniem aplikacji.

### 4.2. Nadaj dostęp do ACR

`crordersdev001 → Properties → Role assignment permissions mode`.

| Tryb ACR | Rola do pobierania obrazów |
|---|---|
| RBAC Registry Permissions | `AcrPull` |
| RBAC Registry + ABAC Repository Permissions | `Container Registry Repository Reader` |

W trybie ABAC tradycyjna rola `AcrPull` nie zapewnia dostępu do repozytorium. Przejdź do `Access control (IAM) → Add role assignment`, wybierz właściwą rolę i wskaż Managed Identity `id-orders-acr-dev-weu-001`. W ABAC możesz ograniczyć uprawnienia do repozytorium `orders-api`.

### 4.3. Sprawdź ARM audience tokens

```bash
az acr config authentication-as-arm show \
  --registry crordersdev001
```

Jeśli wyłączone, włącz:

```bash
az acr config authentication-as-arm update \
  --registry crordersdev001 \
  --status enabled
```

Mechanizm: Container Apps używa tożsamości Microsoft Entra ID do uwierzytelnienia w ACR, a ACR sprawdza uprawnienia do pobrania obrazu.

### Dokumentacja Microsoft

- [Managed identities in Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/managed-identity)
- [Pull images from ACR using Managed Identity](https://learn.microsoft.com/en-us/azure/container-apps/managed-identity-image-pull)
- [Azure Container Registry roles and permissions](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-roles)

---

## Etap 5 — Container Apps Environment i aplikacja

**Cel:** wdrożenie aplikacji z własnym VNet i obrazem z ACR.

### 5.1. Log Analytics Workspace

Azure Portal → Log Analytics workspaces → Create.

| Ustawienie | Wartość |
|---|---|
| Name | `log-orders-dev-weu` |
| Resource group | `rg-orders-dev` |
| Region | West Europe |

### 5.2. Container Apps Environment

Azure Portal → Container Apps Environments → Create.

| Ustawienie | Wartość |
|---|---|
| Name | `cae-orders-dev-weu` |
| Environment type | Workload profiles |
| Workload profile | Consumption |
| Region | West Europe |
| Use your own virtual network | Yes |
| Virtual network | `vnet-orders-dev-weu` |
| Infrastructure subnet | `snet-aca` |
| Virtual IP | External |
| Public network access | Enabled |
| Log Analytics | `log-orders-dev-weu` |

External pozwala testować publiczne HTTPS z własnego komputera. Prywatny ingress jest późniejszym rozszerzeniem.

### 5.3. Utwórz Container App

Cloud Shell Bash:

```bash
az extension add --name containerapp --upgrade

RG=rg-orders-dev
ACR=crordersdev001
APP=ca-orders-api-dev
ENV=cae-orders-dev-weu

IDENTITY_ID=$(az identity show \
  --name id-orders-acr-dev-weu-001 \
  --resource-group "$RG" \
  --query id -o tsv)

LOGIN_SERVER=$(az acr show \
  --name "$ACR" \
  --query loginServer -o tsv)

az containerapp create \
  --name "$APP" \
  --resource-group "$RG" \
  --environment "$ENV" \
  --image "$LOGIN_SERVER/orders-api:v1" \
  --user-assigned "$IDENTITY_ID" \
  --registry-server "$LOGIN_SERVER" \
  --registry-identity "$IDENTITY_ID" \
  --ingress external \
  --target-port 80 \
  --cpu 0.25 \
  --memory 0.5Gi \
  --min-replicas 0 \
  --max-replicas 2
```

Jeśli przypisanie ról zostało wykonane przed chwilą, daj czas na propagację uprawnień. Zmienne Bash należy ponownie ustawić po rozpoczęciu nowej sesji.

### 5.4. Przetestuj aplikację

Zaraz po wdrożeniu obrazu demonstracyjnego ustaw [ograniczenie ingress](https://learn.microsoft.com/en-us/azure/container-apps/ip-restrictions) do publicznego IPv4 swojej przeglądarki z maską /32. Pozostaw tylko HTTPS. Użyj tego samego źródła do testów HTTP. Publiczny adres Cloud Shell może być inny. Ustawienie ingress aplikacji i publiczny dostęp do SQL lub ACR są niezależne.

`ca-orders-api-dev → Overview → Application URL`.

| Element | Oczekiwany rezultat |
|---|---|
| Provisioning state | Succeeded |
| Revision | Healthy / poprawnie uruchomiona |
| Registry authentication | Managed Identity |
| Image | `orders-api:v1` |
| Target port | 80 |
| Application URL | Strona demonstracyjna Microsoftu |

Przepływ: ACR → Managed Identity → Container App → HTTPS. Rozważ Ingress IP restrictions, aby API było dostępne wyłącznie z Twojego publicznego adresu IP. Przy `min-replicas=0` pierwsze żądanie może uruchomić replikę.

### Dokumentacja Microsoft

- [Networking in Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/networking)
- [Deploy your first Container App using Azure Portal](https://learn.microsoft.com/en-us/azure/container-apps/quickstart-portal)
- [Build and deploy your app to Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/tutorial-code-to-cloud)
- [Configure ingress](https://learn.microsoft.com/en-us/azure/container-apps/ingress-how-to)

---

## Etap 6 — Azure SQL

**Cel:** stworzenie bazy danych i konfiguracja dostępu bez haseł.

### 6.1. Utwórz SQL Database

Azure Portal → SQL databases → Create.

| Ustawienie | Wartość |
|---|---|
| Database name | `sqldb-orders-dev` |
| Resource group | `rg-orders-dev` |
| Server | Create new |
| Server name | `sql-orders-dev-001` |
| Location | West Europe |
| Authentication | Microsoft Entra authentication only |
| Microsoft Entra admin | Twoje konto |
| Compute | Tani wariant deweloperski; rozważ Free Offer lub Serverless |
| Sample data | None |

### 6.2. Początkowy dostęp sieciowy

SQL Server → Networking:

| Ustawienie | Wartość |
|---|---|
| Public network access | Selected networks |
| Firewall rule | Twój publiczny adres IP |
| Allow Azure services and resources to access this server | No |
| Connection Policy | Proxy (dla uproszczenia laboratorium) |

Nie otwieramy bazy dla wszystkich usług Azure. Po utworzeniu i weryfikacji Private Endpoint wyłączymy publiczny dostęp. Jeśli Query Editor wymaga innej konfiguracji dostępu, skorzystaj z lokalnego klienta SQL obsługującego Entra ID zamiast szerokiego otwierania firewalla.

### 6.3. Druga Managed Identity

Utwórz `id-orders-api-dev-weu-001` w `rg-orders-dev`, West Europe. Następnie `ca-orders-api-dev → Identity → User assigned → Add`.

| Identity | Przeznaczenie |
|---|---|
| `id-orders-acr-dev-weu-001` | Pobieranie obrazów z ACR |
| `id-orders-api-dev-weu-001` | Dostęp do SQL i opcjonalnie innych usług |

Rozdzielamy odpowiedzialność i uprawnienia. W kodzie jawnie wskażemy Client ID drugiej tożsamości.

### 6.4. Tabela i użytkownik SQL

`sqldb-orders-dev → Query editor` (lub lokalny klient SQL). Zaloguj się swoim kontem Microsoft Entra jako administrator. Wykonaj w bazie `sqldb-orders-dev`:

```sql
CREATE TABLE dbo.Orders (
    Id INT IDENTITY PRIMARY KEY,
    ProductName NVARCHAR(100) NOT NULL,
    Quantity INT NOT NULL
);

INSERT INTO dbo.Orders (ProductName, Quantity)
VALUES
    ('Laptop', 2),
    ('Monitor', 3),
    ('Keyboard', 5);
```

```sql
CREATE USER [id-orders-api-dev-weu-001]
FROM EXTERNAL PROVIDER;

GRANT SELECT ON OBJECT::dbo.Orders
TO [id-orders-api-dev-weu-001];
```

```sql
SELECT * FROM dbo.Orders;
```

| Id | ProductName | Quantity |
|---:|---|---:|
| 1 | Laptop | 2 |
| 2 | Monitor | 3 |
| 3 | Keyboard | 5 |

Zasada least privilege: tylko `SELECT` na konkretnej tabeli; bez `db_owner`. Azure RBAC i uprawnienia wewnątrz SQL to różne mechanizmy. Rola Contributor do serwera nie przyznaje automatycznie uprawnień do danych.

### Dokumentacja Microsoft

- [Configure Microsoft Entra authentication for Azure SQL](https://learn.microsoft.com/en-us/azure/azure-sql/database/authentication-aad-configure)
- [Azure SQL Database Query Editor](https://learn.microsoft.com/en-us/azure/azure-sql/database/query-editor)
- [Microsoft Entra service principals with Azure SQL](https://learn.microsoft.com/en-us/azure/azure-sql/database/authentication-aad-service-principal)

---
## Etap 7 — Private Endpoint dla SQL

**Cel:** prywatna komunikacja Container Apps z SQL i wyłączenie publicznego dostępu do serwera.

### 7.1. Utwórz Private Endpoint

Azure Portal → Private endpoints → Create.

| Ustawienie | Wartość |
|---|---|
| Name | `pep-sql-orders-dev` |
| Resource group | `rg-orders-dev` |
| Region | West Europe |
| Resource type | `Microsoft.Sql/servers` |
| Resource | `sql-orders-dev-001` |
| Target sub-resource | `sqlServer` |
| Virtual network | `vnet-orders-dev-weu` |
| Subnet | `snet-pep` |
| IP allocation | Dynamic |
| Integrate with private DNS zone | Yes |

Przykładowy adres prywatny endpointu: `10.10.2.4` (sprawdź rzeczywisty adres w portalu).

### 7.2. Private DNS Zone

Strefa: `privatelink.database.windows.net`.

| Element | Oczekiwana wartość |
|---|---|
| Record type | A |
| Record name | `sql-orders-dev-001` |
| IP | Adres IP Private Endpoint |
| Virtual Network Link | `vnet-orders-dev-weu` |

Jeśli tworzysz Virtual Network Link ręcznie, nazwij go np. `link-sql-vnet-orders-dev-weu`. Auto-registration: Disabled.

```mermaid
flowchart TD
    A["API pyta o nazwę database.windows.net"] --> C["CNAME w privatelink.database.windows.net"]
    C --> L["Strefa z linkiem do VNet"]
    L --> I["Rekord A wskazuje IP endpointu"]
    I --> T["TLS z pierwotną nazwą serwera"]
```

W connection string nadal używamy standardowego FQDN `sql-orders-dev-001.database.windows.net`, nie adresu IP ani nazwy zawierającej `privatelink`.

### 7.3. Test połączenia

Otwórz konsolę diagnostyczną Container App (jeśli aplikacja jest przeskalowana do zera, najpierw wywołaj jej URL):

```bash
az containerapp debug \
  --name ca-orders-api-dev \
  --resource-group rg-orders-dev
```

W kontenerze diagnostycznym użyj `nslookup` lub `getent ahostsv4`, zależnie od dostępności, oraz `nc`. Porównaj IP z NIC endpointu, a nie tylko z przykładowym adresem poniżej.

```bash
nslookup sql-orders-dev-001.database.windows.net
nc -vz sql-orders-dev-001.database.windows.net 1433
```

Przykładowy wynik DNS:

```text
Name: sql-orders-dev-001.privatelink.database.windows.net
Address: 10.10.2.4
```

Jeśli nie masz narzędzia DNS lub `nc`, wykorzystaj odpowiednio wyposażoną aplikację diagnostyczną w tym samym Environment. Sprawdź również, czy połączenie Private Endpoint ma status Approved.

### 7.4. Wyłącz dostęp publiczny

Po sprawdzeniu prywatnego DNS i TCP przygotuj się do zamknięcia SQL. Jeśli nie masz już klienta administracyjnego w VNet, wykonaj najpierw etap 8 aż do pierwszego HTTP 200 na `/health/db`. Potem usuń tymczasową regułę IP i ustaw na serwerze SQL `Networking → Public network access → Disabled`. Powtórz test na nowym połączeniu. Nie otwieraj całej zapory w celu diagnozy.

Po tej zmianie zwykłe połączenie z domowego komputera nie będzie działać. Do późniejszej administracji wykorzystaj VPN lub VM w sieci prywatnej, np. w `snet-mgmt`, z bezpiecznym dostępem administracyjnym.

### Dokumentacja Microsoft

- [Connect to an Azure SQL Server using Private Endpoint — tutorial](https://learn.microsoft.com/en-us/azure/private-link/tutorial-private-endpoint-sql-portal)
- [Azure Private Link for Azure SQL Database](https://learn.microsoft.com/en-us/azure/azure-sql/database/private-endpoint-overview)
- [Azure Private Endpoint DNS configuration](https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-dns)
- [Connect to a Container App debug console](https://learn.microsoft.com/en-us/azure/container-apps/container-debug-console)

---

<a id="api"></a>

## Etap 8 — Własne API i Dockerfile

**Cel:** zastąpić obraz demonstracyjny własną aplikacją komunikującą się z prywatną bazą SQL za pomocą Managed Identity. Wybieramy .NET Minimal API; można też użyć Pythona, Javy lub Node.js.

### 8.1. Przygotuj projekt lokalnie

Zainstaluj .NET 10 SDK oraz Azure CLI.

```bash
dotnet new web -n OrdersApi
cd OrdersApi

dotnet add package Microsoft.Data.SqlClient
dotnet add package Azure.Identity
```

W tym samym katalogu umieść `Program.cs`, `OrdersApi.csproj`, `Dockerfile` i `.dockerignore`.

### 8.2. Program.cs

Zastąp zawartość `Program.cs`:

```csharp
using Azure.Core;
using Azure.Identity;
using Microsoft.Data.SqlClient;

var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.MapGet("/", () => "Orders API v2");

app.MapGet("/health", () =>
    Results.Ok(new { status = "healthy" }));

app.MapGet("/health/db", async (IConfiguration config) =>
{
    try
    {
        var clientId = config["AZURE_CLIENT_ID"]!;
        var connectionString = config["SQL_CONNECTION_STRING"]!;

        var credential = new ManagedIdentityCredential(
            ManagedIdentityId.FromUserAssignedClientId(clientId));

        var token = await credential.GetTokenAsync(
            new TokenRequestContext(
                new[] { "https://database.windows.net/.default" }
            ), CancellationToken.None
        );

        await using var connection =
            new SqlConnection(connectionString);

        connection.AccessToken = token.Token;

        await connection.OpenAsync();

        await using var command = new SqlCommand(
            "SELECT COUNT(*) FROM dbo.Orders", connection);

        await command.ExecuteScalarAsync();

        return Results.Ok(new { database = "connected" });
    }
    catch (Exception ex)
    {
        app.Logger.LogError(ex, "Database connection failed");

        return Results.Problem(
            title: "Database unavailable",
            statusCode: 503
        );
    }
});

app.Run();
```

| Endpoint | Funkcja |
|---|---|
| `/` | Informacja o wersji API |
| `/health` | Sprawdzenie działania aplikacji |
| `/health/db` | Rzeczywista komunikacja z SQL |

Endpoint `/health/db` nie zwraca danych biznesowych ani szczegółów błędów SQL. Szczegóły trafiają do logów. To kod demonstracyjny; w produkcji warto użyć mechanizmu uwierzytelniania SqlClient zarządzającego tokenami i właściwie zaplanować pooling, timeouty, retry i ochronę endpointów diagnostycznych.

### 8.3. Dockerfile

```dockerfile
FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build

WORKDIR /src

COPY *.csproj ./
RUN dotnet restore

COPY . .

RUN dotnet publish -c Release -o /app --no-restore

FROM mcr.microsoft.com/dotnet/aspnet:10.0

WORKDIR /app

COPY --from=build /app .

ENV ASPNETCORE_HTTP_PORTS=8080

EXPOSE 8080

USER $APP_UID

ENTRYPOINT ["dotnet", "OrdersApi.dll"]
```

Plik `.dockerignore`:

```text
bin/
obj/
.git/
```

### 8.4. Zbuduj obraz w ACR

Przed wysłaniem kodu uruchom `dotnet build` w `OrdersApi`. Wersja lokalna odpowie na `/health`, ale `/health/db` potrzebuje wskazanej tożsamości zarządzanej oraz trasy do SQL. Tę drugą próbę wykonuj dopiero w Azure.

Z katalogu `OrdersApi`, gdy publiczny dostęp do ACR jest jeszcze włączony:

```bash
az login

az acr build \
  --registry crordersdev001 \
  --image orders-api:v2 \
  --file Dockerfile .
```

ACR Tasks buduje i zapisuje obraz w ACR. Przykładowy URI: `crordersdev001.azurecr.io/orders-api:v2`.

### 8.5. Zmienne środowiskowe

`id-orders-api-dev-weu-001 → Overview` — skopiuj Client ID (nie Object ID ani Resource ID).

W `ca-orders-api-dev → Containers → Edit and deploy` dodaj zmienne:

| Environment variable | Wartość |
|---|---|
| `AZURE_CLIENT_ID` | Client ID tożsamości aplikacji |
| `SQL_CONNECTION_STRING` | Connection string poniżej |

```text
Server=tcp:sql-orders-dev-001.database.windows.net,1433;Database=sqldb-orders-dev;Encrypt=True;TrustServerCertificate=False;Connection Timeout=8;Pooling=False;
```

W tym ćwiczeniu `Pooling=False` wymusza nowe połączenie przy każdej próbie, aby uwidocznić zmiany NSG. Usuń ten parametr przy przechodzeniu do projektu produkcyjnego. Nie ma loginu ani hasła. Aplikacja sama uzyskuje token Microsoft Entra ID.

### 8.6. Wdróż wersję v2

Ustaw obraz `crordersdev001.azurecr.io/orders-api:v2` (lub rzeczywisty `loginServer`). W Ingress zmień Target port na `8080`. Ustawienia ingress są na poziomie aplikacji, więc podczas zmiany portu z 80 na 8080 możliwa jest chwilowa niedostępność; to akceptowalne w laboratorium.

### 8.7. Test

Otwórz Application URL, a następnie `/health/db`.

Oczekiwany rezultat HTTP 200:

```json
{
  "database": "connected"
}
```

Jeśli SQL ma już wyłączony dostęp publiczny, poprawna odpowiedź potwierdza działanie prywatnego dostępu do bazy, DNS, tożsamości i uprawnień SQL. Prywatne pobieranie obrazu z ACR zweryfikujemy oddzielnie w etapie 9.

### Dokumentacja Microsoft

- [Build and push a Docker image with ACR Tasks](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-quickstart-task-cli)
- [Tutorial: Build and deploy your app to Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/tutorial-code-to-cloud)
- [Managed identities in Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/managed-identity)

---

## Etap 9 — Private Endpoint dla ACR

**Cel:** prywatne pobieranie obrazów bez publicznego endpointu rejestru.

### 9.1. Przygotuj kolejny obraz

Zmień napis `Orders API v2` na `Orders API v3` w `Program.cs`. Przed wyłączeniem publicznego dostępu ACR:

```bash
az acr build \
  --registry crordersdev001 \
  --image orders-api:v3 \
  --file Dockerfile .
```

Wdrożymy obraz dopiero po zabezpieczeniu rejestru.

### 9.2. Utwórz Private Endpoint

Azure Portal → Private endpoints → Create.

| Ustawienie | Wartość |
|---|---|
| Name | `pep-cr-orders-dev` |
| Resource group | `rg-orders-dev` |
| Region | West Europe |
| Resource type | `Microsoft.ContainerRegistry/registries` |
| Resource | `crordersdev001` |
| Target sub-resource | `registry` |
| VNet | `vnet-orders-dev-weu` |
| Subnet | `snet-pep` |
| Integrate with private DNS zone | Yes |

### 9.3. Private DNS Zone

Strefa: `privatelink.azurecr.io`.

ACR wykorzystuje endpoint rejestru i regionalny data endpoint do pobierania warstw obrazów.

| Record name | Przykładowy adres IP |
|---|---|
| `crordersdev001` | `10.10.2.5` |
| `crordersdev001.westeurope.data` | `10.10.2.6` |

Sprawdź rzeczywiste FQDN i adresy w konfiguracji Private Endpoint oraz Virtual Network Link do `vnet-orders-dev-weu`.

### 9.4. Sprawdź DNS z Container App

W konsoli diagnostycznej użyj `nslookup` albo `getent ahostsv4`. Skopiuj rzeczywiste endpointy z ustawień DNS Private Endpoint.

```bash
nslookup crordersdev001.azurecr.io
nslookup crordersdev001.westeurope.data.azurecr.io
```

Obie nazwy powinny rozwiązywać się na prywatne adresy IP. Dopasuj nazwy do faktycznych endpointów rejestru.

### 9.5. Wyłącz publiczny dostęp

`crordersdev001 → Networking → Public network access → Disabled` lub CLI:

```bash
az acr update \
  --name crordersdev001 \
  --public-network-enabled false
```

```mermaid
flowchart TD
    Q["Nowa rewizja v3"] --> D["Rozwiązanie nazw ACR"]
    D --> R["Prywatny endpoint rejestru"]
    D --> B["Prywatny endpoint danych"]
    R --> A["Autoryzacja Managed Identity"]
    A --> P["Pobranie warstw obrazu"]
    B --> P
```

### 9.6. Wdróż nowy obraz

```bash
LOGIN_SERVER=$(az acr show --name crordersdev001 --query loginServer -o tsv)

az containerapp update \
  --name ca-orders-api-dev \
  --resource-group rg-orders-dev \
  --image "$LOGIN_SERVER/orders-api:v3"
```

Sprawdź nową Revision i Application URL. Oczekiwany napis: `Orders API v3`. Sprawdź ponownie `/health/db`. Poprawne wdrożenie nowego obrazu z wyłączonym publicznym dostępem ACR potwierdza działanie prywatnego image pull.

### 9.7. Konsekwencje dla CI/CD

Z komputera poza VNet, bez VPN i bez dostępu prywatnego, spróbuj:

```bash
az acr repository list --name crordersdev001
```

Oczekuj błędu dostępu sieciowego (zakładając prawidłowe uprawnienia do repozytorium). Publiczny agent Azure DevOps lub GitHub Actions również może nie mieć prywatnego dostępu do ACR. Samo nadanie `AcrPush` lub roli ABAC nie rozwiąże problemu sieciowego.

Rozwiązania: self-hosted agent Azure DevOps w VNet, self-hosted runner GitHub Actions lub odpowiednio skonfigurowane ACR Tasks i pule agentów. Sprawdź też ustawienia wyjątków trusted services i potrzeby własnego scenariusza.

### Dokumentacja Microsoft

- [Configure Azure Container Registry Private Endpoints](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-private-endpoints)
- [Secure your Azure Container Registry deployment](https://learn.microsoft.com/en-us/azure/container-registry/secure-container-registry)
- [Troubleshoot ACR private DNS resolution](https://learn.microsoft.com/en-us/troubleshoot/azure/azure-container-registry/cant-resolve-container-registry-fqdn-private-ip-address)

---

## Etap 10 — Network Security Groups

**Cel:** kontrola ruchu pomiędzy podsieciami i zrozumienie wpływu reguł na aplikację.

### 10.1. Utwórz NSG

Azure Portal → Network security groups → Create.

| NSG | Powiązana podsieć |
|---|---|
| `nsg-aca-orders-dev` | `snet-aca` |
| `nsg-pep-orders-dev` | `snet-pep` |

Przypisz do odpowiednich podsieci i na początku nie zmieniaj reguł domyślnych.

### 10.2. Wymagany ruch — przykłady

| Source | Destination | Protocol / port |
|---|---|---|
| Container Apps | ACR Private Endpoint | TCP 443 |
| Container Apps | SQL Private Endpoint | TCP 1433 przy Proxy |
| Container Apps | Key Vault Private Endpoint | TCP 443 |
| Container Apps | DNS | UDP/TCP 53, zależnie od konfiguracji |
| Container Apps | Microsoft Entra ID | HTTPS 443 |
| Container Apps | Wymagane usługi platformy Azure | Zgodnie z dokumentacją |

**To nie jest kompletna lista wymaganych reguł ACA.** Usługa potrzebuje także dostępu do zarządzanej infrastruktury Microsoft. Nie blokuj całego ruchu wychodzącego bez zapoznania się z dokumentacją.

### 10.3. Kontrolowana awaria — blokada SQL

W `nsg-aca-orders-dev` dodaj tymczasową regułę outbound:

| Ustawienie | Wartość |
|---|---|
| Name | `deny-sql-test` |
| Priority | 200 |
| Source | `10.10.1.0/24` |
| Destination | Faktyczny prywatny adres SQL Endpoint |
| Destination port | 1433 |
| Protocol | TCP |
| Action | Deny |

Jeśli testujesz NSG po stronie `snet-pep`, włącz odpowiednie Private Endpoint Network Policies. Restart Revision lub nowa replika pomaga wyeliminować wpływ już istniejących połączeń (NSG są stateful).

| Test | Oczekiwany wynik `/health/db` |
|---|---|
| Przed regułą | HTTP 200 |
| Po blokadzie, nowe połączenie | Timeout / HTTP 503 |
| Po usunięciu reguły | HTTP 200 |

Usuń `deny-sql-test` po ćwiczeniu. Przy SQL Connection Policy Redirect wymagania portów mogą obejmować zakres 1433–65535 dla Private Endpoint; w laboratorium używamy Proxy.

### Dokumentacja Microsoft

- [Azure Network Security Groups overview](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)
- [Securing a Virtual Network in Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/firewall-integration)
- [Manage network policies for Private Endpoints](https://learn.microsoft.com/en-us/azure/private-link/disable-private-endpoint-network-policy)
- [Azure SQL connectivity architecture](https://learn.microsoft.com/en-us/azure/azure-sql/database/connectivity-architecture)

---

## Etap 11 — Key Vault

**Cel:** zastosowanie tego samego wzorca prywatnego dostępu do kolejnej usługi PaaS. Etap opcjonalny.

### 11.1. Utwórz Key Vault

| Ustawienie | Wartość |
|---|---|
| Name | `kv-orders-dev-001` |
| Region | West Europe |
| Resource group | `rg-orders-dev` |
| Pricing tier | Standard |
| Permission model | Azure RBAC |

### 11.2. Utwórz demonstracyjny sekret

```text
Secret name: ExternalApiKey
Secret value: demo-api-key
```

Wartość demonstracyjna, nie rzeczywisty klucz. Nadaj sobie `Key Vault Secrets Officer`, jeśli potrzebujesz uprawnień do utworzenia sekretu.

### 11.3. Uprawnienia aplikacji

`Key Vault → IAM → Add role assignment`:

```text
Role: Key Vault Secrets User
Identity: id-orders-api-dev-weu-001
```

### 11.4. Private Endpoint

| Ustawienie | Wartość |
|---|---|
| Name | `pep-kv-orders-dev` |
| VNet | `vnet-orders-dev-weu` |
| Subnet | `snet-pep` |
| Sub-resource | `vault` |
| Private DNS Zone | `privatelink.vaultcore.azure.net` |

Sprawdź DNS i dostęp przez HTTPS z aplikacji, a następnie wyłącz publiczny dostęp Key Vault.

### 11.5. Key Vault Reference w Container App

`Container App → Secrets → Add`.

```text
Name: external-api-key
Type: Key Vault reference
Secret URI: https://kv-orders-dev-001.vault.azure.net/secrets/ExternalApiKey
Identity: id-orders-api-dev-weu-001
```

Utwórz zmienną środowiskową `EXTERNAL_API_KEY` z odwołaniem do sekretu `external-api-key`. Sprawdź poprawne uruchomienie Revision. Nie wypisuj wartości sekretu w logach ani w odpowiedzi HTTP.

```mermaid
flowchart TD
    R["Sekret Container Apps"] --> K["URI sekretu w Key Vault"]
    K --> P["Prywatny DNS i endpoint"]
    P --> I["Weryfikacja roli Secrets User"]
    I --> V["Zmienna procesu bez wartości w kodzie"]
```

### Dokumentacja Microsoft

- [Azure Key Vault RBAC guide](https://learn.microsoft.com/en-us/azure/key-vault/general/rbac-guide)
- [Integrate Key Vault with Azure Private Link](https://learn.microsoft.com/en-us/azure/key-vault/general/private-link-service)
- [Manage secrets in Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/manage-secrets)

---
<a id="diag"></a>

## Etap 12 — Troubleshooting

**Cel:** świadomie wywoływać pojedyncze awarie i diagnozować je jak DevOps Engineer.

| Symulowany problem | Oczekiwany efekt | Co sprawdzasz |
|---|---|---|
| Odebranie roli `AcrPull` lub odpowiedniej roli ABAC | Błąd nowego image pull | IAM, Managed Identity |
| Usunięcie DNS Link ACR | Brak właściwego prywatnego dostępu | Private DNS |
| Zablokowanie TCP 1433 | SQL timeout | NSG, routing |
| Usunięcie DNS Link SQL | Brak właściwego prywatnego połączenia | DNS resolution |
| Odebranie uprawnienia SELECT w SQL | Błąd zapytania | SQL permissions |
| Błędny Client ID | Błąd uwierzytelniania | Managed Identity |
| Zmiana Target Port na zły | Niedostępne API | Ingress, health probes |
| Odebranie uprawnień Key Vault | Problem z pobraniem sekretu | RBAC |

Testuj jedną awarię naraz, wyłącznie we własnym środowisku testowym. Zapisz pierwotną konfigurację, przywracaj ją po każdym ćwiczeniu i uwzględnij czas propagacji DNS i uprawnień. Dla ACR wdrażaj nowy, wcześniej nieuruchamiany obraz lub twórz nową replikę; już uruchomiony kontener nie musi ponownie pobierać obrazu.

### Kolejność diagnostyki

```mermaid
flowchart TD
    S["Brak połączenia"] --> D{"DNS zwraca IP endpointu?"}
    D -->|Nie| N["Sprawdź strefę, rekord i link"]
    D -->|Tak| T{"Port dostępny?"}
    T -->|Nie| R["Sprawdź UDR, NSG i stan PE"]
    T -->|Tak| A{"Token przyjęty?"}
    A -->|Nie| I["Client ID i odbiorca tokenu"]
    A -->|Tak| G["Role danych, GRANT i kod"]
```

### Przydatne polecenia Azure CLI

Logi systemowe:

```bash
az containerapp logs show \
  --name ca-orders-api-dev \
  --resource-group rg-orders-dev \
  --type system \
  --follow
```

Logi aplikacyjne:

```bash
az containerapp logs show \
  --name ca-orders-api-dev \
  --resource-group rg-orders-dev \
  --type console \
  --follow
```

Lista Revision:

```bash
az containerapp revision list \
  --name ca-orders-api-dev \
  --resource-group rg-orders-dev \
  --output table
```

Managed Identities:

```bash
az containerapp identity show \
  --name ca-orders-api-dev \
  --resource-group rg-orders-dev
```

### Dokumentacja Microsoft

- [Troubleshooting Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/troubleshooting)
- [Troubleshoot container start failures](https://learn.microsoft.com/en-us/azure/container-apps/troubleshoot-container-start-failures)
- [Diagnose and solve problems in Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/diagnose-solve)

---

### Zapisz wyniki w Log Analytics

Przy bezpośrednim wysyłaniu logów ACA do workspace otwórz Logs, wywołaj `/health/db` i wykonaj poniższe zapytanie po dotarciu logów. Jeśli używasz innego mechanizmu eksportu, zobacz listę rzeczywistych tabel w workspace.

```kusto
ContainerAppConsoleLogs_CL
| where TimeGenerated > ago(1h)
| where ContainerAppName_s == "ca-orders-api-dev"
| summarize Wpisy=count(), BledySQL=countif(Log_s contains "Database connection failed")
    by bin(TimeGenerated, 5m), RevisionName_s
| order by TimeGenerated desc
```

Porównaj z `ContainerAppSystemLogs_CL` oraz czasem blokady NSG. Pusty wynik nie dowodzi sukcesu. Sprawdź zakres czasu, nazwę, źródło logów i opóźnienie. [Dokumentacja tabel ACA](https://learn.microsoft.com/en-us/azure/container-apps/log-monitoring).

## Etap 13 — Rozszerzenia

Po zakończeniu głównego laboratorium rozbuduj projekt w następujących kierunkach:

| Rozszerzenie | Czego się nauczysz |
|---|---|
| Storage Account z Private Endpoint | Blob Storage, Managed Identity, RBAC |
| Druga Container App z Internal Ingress | Komunikacja pomiędzy mikroserwisami |
| Prywatny dostęp do Container Apps Environment | Ochrona ruchu przychodzącego |
| Drugi VNet i VNet Peering | Komunikacja pomiędzy sieciami |
| NAT Gateway | Stały publiczny outbound IP |
| Azure Firewall i Route Tables | Kontrola ruchu wychodzącego |
| Self-hosted Azure DevOps Agent | Deployment do prywatnej infrastruktury |
| Terraform | Infrastructure as Code |
| Azure DevOps CI/CD | Automatyzacja buildów i wdrożeń |

### Ingress — najważniejsze różnice

| Environment | App Ingress | Dostęp |
|---|---|---|
| External | External | Możliwy z Internetu, zależnie od konfiguracji |
| Internal | External | Z sieci mających dostęp do prywatnego Environment |
| Internal lub External | Internal | Z innych aplikacji wewnątrz tego samego Environment |

Internal Ingress aplikacji nie oznacza po prostu dostępu z całego VNet. Ogranicza dostęp do aplikacji w tym samym Environment. Private Endpoint środowiska to oddzielny mechanizm zabezpieczenia ingress.

### Dokumentacja Microsoft

- [Communicate between Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/connect-apps)
- [Private Endpoints in Container Apps Environment](https://learn.microsoft.com/en-us/azure/container-apps/how-to-use-private-endpoint)
- [Azure Virtual Network Peering](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-peering-overview)
- [Terraform on Azure](https://learn.microsoft.com/en-us/azure/developer/terraform/)

---

## Checklista odbioru technicznego części B

Zaznacz pozycje dla wybranego wariantu. W wariancie Basic używaj v2 i pomiń testy prywatnego ACR.

- [ ] Wszystkie zasoby mają spójne nazwy, a nazwy globalne są unikalne.
- [ ] Environment ACA jest zintegrowany z własnym VNet i delegowaną podsiecią.
- [ ] Container App uruchamia się z obrazu `orders-api:v3` z ACR.
- [ ] Admin user ACR jest wyłączony.
- [ ] Image pull używa Managed Identity i właściwych uprawnień.
- [ ] ACR i SQL mają wyłączony publiczny dostęp sieciowy.
- [ ] FQDN SQL oraz endpointów ACR rozwiązują się na prywatne IP z Container App.
- [ ] `/health` oraz `/health/db` zwracają HTTP 200.
- [ ] Aplikacja nie przechowuje hasła SQL i używa osobnej Managed Identity do SQL.
- [ ] Managed Identity aplikacji ma tylko wymagane uprawnienia w SQL.
- [ ] Próba dostępu do prywatnego ACR i SQL z nieuprawnionej sieci nie działa.
- [ ] Log Analytics zawiera logi aplikacyjne i systemowe.
- [ ] Test blokady TCP 1433 został wykonany, a reguła testowa usunięta.
- [ ] Opcjonalnie: Key Vault działa przez Private Endpoint i Secret Reference.
- [ ] Konfiguracja i wnioski zostały zapisane w repozytorium.
- [ ] Niepotrzebne płatne zasoby zostały usunięte.

## Dodatkowe materiały Microsoft Learn

| Materiał | Zakres |
|---|---|
| [AZ-104: Configure and manage virtual networks](https://learn.microsoft.com/en-us/training/paths/az-104-manage-virtual-networks/) | VNet, podsieci, NSG, DNS i routing |
| [AZ-700: Introduction to Azure Virtual Networks](https://learn.microsoft.com/en-us/training/modules/introduction-to-azure-virtual-networks/) | Podstawy sieci Azure |
| [Design and implement private access to Azure services](https://learn.microsoft.com/en-us/training/modules/design-implement-private-access-to-azure-services/) | Private Link, Private Endpoints i Service Endpoints |
| [Connect to an Azure SQL Server using a Private Endpoint](https://learn.microsoft.com/en-us/azure/private-link/tutorial-private-endpoint-sql-portal) | Praktyczne laboratorium prywatnego dostępu do SQL |
| [Azure Container Apps documentation](https://learn.microsoft.com/en-us/azure/container-apps/) | Revisions, ingress, scaling, Managed Identity i networking |
| [Create and manage Azure budgets](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/tutorial-acm-create-budgets) | Kontrola kosztów laboratorium |

<a id="cleanup"></a>

## Usunięcie zasobów części B

Przed usunięciem zapisz potrzebne dane, kod i dokumentację. Sprawdź, czy w grupie nie znajdują się zasoby wykorzystywane przez inne projekty.

```bash
az resource list --resource-group rg-orders-dev --output table
```

**UWAGA — operacja destrukcyjna:** poniższe polecenie usuwa całą Resource Group, łącznie z bazą, obrazami w ACR i pozostałymi zasobami tej grupy.

```bash
az account show --query "{subscription:name,id:id}" -o table
az resource list -g rg-orders-dev -o table
# Kontynuuj wyłącznie dla własnej grupy szkoleniowej, gdy nie potrzebujesz danych.
az group delete --name rg-orders-dev
```

Sprawdź później status usuwania oraz ewentualne dodatkowe zasoby, grupy zarządzane i koszty. Key Vault może pozostać w stanie soft-deleted przez okres retencji, przez co jego nazwa może nie być od razu dostępna do ponownego użycia.

---

## Podsumowanie

Wykonaj projekt dwukrotnie: najpierw przez Portal i CLI, aby zrozumieć konfigurację i zależności, następnie przez Terraform, aby przećwiczyć automatyzację i powtarzalność infrastruktury.

Najważniejszy wniosek: dostęp sieciowy, DNS, uwierzytelnianie i autoryzacja to osobne warstwy. Poprawna konfiguracja jednej z nich nie zastępuje pozostałych.

Po zakończeniu opisz dwa niezależne testy. Jeden powinien potwierdzić prywatny dostęp sieciowy przy prawidłowych rolach, a drugi pokazać odmowę odczytu mimo prawidłowego DNS i połączenia TCP. Jeśli nie masz prywatnego klienta SQL, wykonaj drugi test w części A na Storage, odbierając na chwilę tylko laboratoryjną rolę VM i po teście przywracając ją.
