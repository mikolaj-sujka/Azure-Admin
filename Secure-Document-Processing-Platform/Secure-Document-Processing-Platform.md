# Secure Document Processing Platform

**Przewodnik warsztatowy • C# i .NET 10 • Azure Container Apps • Terraform • 8 sesji po 4–6 h**

Zbudujesz API, przez które dwa działy firmy przesyłają małe pliki tekstowe. Pracownik finansów może pobrać wynik innego pracownika finansów. Osoba z HR nie może potwierdzić istnienia dokumentu finansów, nawet gdy zna jego identyfikator. Przetwarzanie odbywa się w tle. Pierwszą wersję kończysz po działającym teście lokalnym, drugą po wdrożeniu i próbie odtworzenia.

To instrukcja implementacji. Fragmenty C#, Bash i konfiguracji ilustrują konkretne kroki i wymagają złożenia w aplikację. Nie dołączono gotowego repozytorium ani nie uruchamiano wdrożenia w subskrypcji. Materiały Microsoft Learn sprawdzono 17 grudnia 2026 r.

## Na początek

| Sesja | Rezultat | Jak poznasz, że działa |
|---|---|---|
| [1](#s1) | Solucja, Azurite i dane testowe | Test zapisu i odczytu przechodzi lokalnie. |
| [2](#s2) | Microsoft Entra ID i dwie role działowe | API odróżnia niepoprawny token od braku uprawnień. |
| [3](#s3) | API i kontrakt wiadomości | Ponowienie tego samego PUT nie nadpisuje pliku. |
| [4](#s4) | Kolejka i worker .NET | Dwie dostawy dają jeden wynik. Błędny komunikat trafia do DLQ. |
| [5](#s5) | Infrastruktura Azure w Terraformie | Każdy proces ma własne uprawnienia, plan jest powtarzalny. |
| [6](#s6) | Dwa obrazy, dwie Container Apps | Przepływ działa przez HTTPS, worker nie ma ingressu. |
| [7](#s7) | CI/CD i monitoring | Widzisz przebieg operacji oraz potrafisz wycofać zmianę. |
| [8](#s8) | Próby awarii i demonstracja | Umiesz pokazać izolację, odtworzenie i koszt. |

**Przyjęte uproszczenia.** Jedna dzierżawa, dwa działy, pliki syntetyczne `text/plain` do 1 MiB. Worker liczy SHA-256 i długość. Nie przetwarzaj dokumentów osób fizycznych. Skrót kontrolny nie wykrywa złośliwej treści. Nie ma OCR, bazy SQL ani wyszukiwarki. Prywatne endpointy są rozszerzeniem. Bazowy wariant używa uwierzytelnionych endpointów usług Azure dostępnych sieciowo przez internet. Nie jest to gotowa konfiguracja produkcyjna.

```mermaid
flowchart TD
    C["Klient testowy .NET"] -->|Logowanie| E["Microsoft Entra ID"]
    E -->|Token dostępu do API| C
    C -->|HTTPS| A["Documents.Api"]
    A -->|Zapis i odczyt| I["Blob • incoming"]
    A -->|Tylko metadane| Q["Service Bus • process-document"]
    Q -->|PeekLock| W["Documents.Worker"]
    W -->|Czyta| I
    W -->|Tworzy raz| O["Blob • results"]
    A -->|Odczyt| O
    Q -->|Błędne wiadomości| D["Dead-letter queue"]
```

**Trzy różne pytania o uprawnienia**

- Entra ID informuje API, kto wysłał żądanie i w jakim zakresie działa. Aplikacja sama egzekwuje granicę działu.
- Azure RBAC określa, co API i worker mogą zrobić z blobami i kolejką. Token użytkownika nie jest przekazywany do workera.
- OIDC w GitHub Actions określa, który proces może opublikować wersję. Tożsamość wdrożeniowa nie służy do obsługi dokumentów.

<a id="s1"></a>

## Sesja 1. Przygotuj projekt i lokalny magazyn

### 1.1. Sprawdź dostęp

Potrzebujesz .NET 10 SDK, Git, Dockera z kontenerami Linux, Bash, Azure CLI i Terraform. Logowanie interaktywne wykonuj na swoim komputerze. Użyj testowej dzierżawy Entra, w której możesz rejestrować aplikacje i przypisywać dwóm testowym użytkownikom role aplikacyjne. W subskrypcji potrzebujesz praw do tworzenia zasobów oraz przypisań RBAC w zakresie laboratorium. Sama rola Contributor nie wystarcza do przypisywania ról.

```bash
dotnet --version
docker version
terraform version
az version
az login
az account show --query '{subscription:name,id:id,tenant:tenantId}' -o table
```

Zapisz Tenant ID i Subscription ID. Jeśli wybrana subskrypcja jest błędna, użyj `az account set --subscription "ID-LABORATORIUM"` i sprawdź ponownie. [Oszacuj koszty](https://azure.microsoft.com/en-us/pricing/calculator/) i [ustaw alerty](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/tutorial-acm-create-budgets) przed utworzeniem usług. Budżet powiadamia, ale nie zatrzymuje wydatków. Na czas przerwy usuń płatne środowisko lub zrób pełne sprzątanie opisane na końcu.

### 1.2. Załóż repozytorium

Polecenia lokalne wykonuj z katalogu głównego projektu, chyba że podano inaczej. W .NET 10 domyślny plik rozwiązania może mieć rozszerzenie `.slnx`.

```bash
mkdir secure-docs && cd secure-docs
git init
dotnet new gitignore
printf '\n.terraform/\n*.tfstate*\n*.tfvars\n*.tfplan\n.env*\n.local/\n' >> .gitignore
mkdir -p infra/base infra/apps docs .local
dotnet new sln -n SecureDocs
dotnet new web -n Documents.Api -o src/Documents.Api -f net10.0
dotnet new worker -n Documents.Worker -o src/Documents.Worker -f net10.0
dotnet new classlib -n Documents.Contracts -o src/Documents.Contracts -f net10.0
dotnet new console -n Documents.Client -o tools/Documents.Client -f net10.0
dotnet new xunit -n Documents.Tests -o tests/Documents.Tests -f net10.0
dotnet sln add src/*/*.csproj tools/*/*.csproj tests/*/*.csproj
for p in src/Documents.Api src/Documents.Worker; do
  dotnet add "$p" reference src/Documents.Contracts/Documents.Contracts.csproj
  for pkg in Azure.Identity Azure.Storage.Blobs Azure.Messaging.ServiceBus; do
    dotnet add "$p" package "$pkg"
  done
done
dotnet add src/Documents.Api package Microsoft.Identity.Web
dotnet add tools/Documents.Client package Microsoft.Identity.Client
dotnet add tests/Documents.Tests reference src/Documents.Contracts/Documents.Contracts.csproj
dotnet add tests/Documents.Tests reference src/Documents.Api/Documents.Api.csproj
dotnet build
dotnet test
```

Na tym etapie uruchamia się wyłącznie test szablonowy. Zastąp go własnymi testami. Przechowuj kod i plik blokady wersji providerów `.terraform.lock.hcl` w Git. Nie publikuj plików stanu, planów Terraform, lokalnych poświadczeń, prawdziwych dokumentów ani tokenów.

### 1.3. Uruchom Azurite

```bash
docker volume create docs-azurite
docker run -d --name docs-azurite -p 127.0.0.1:10000:10000 \
  -v docs-azurite:/data mcr.microsoft.com/azure-storage/azurite \
  azurite-blob --blobHost 0.0.0.0 --location /data
docker logs docs-azurite
```

W teście lokalnym utwórz `BlobServiceClient("UseDevelopmentStorage=true")`. Pobierz klientów `incoming` i `results` przez `GetBlobContainerClient`, wykonaj `CreateIfNotExistsAsync()` dla obu. Zapisz `finance/sample.txt`, odczytaj treść i porównaj ją z oryginałem. Uruchamiaj inicjalizację tylko w lokalnym przygotowaniu testów. W Azure kontenery utworzy Terraform. Emulator Blob nie symuluje Service Bus, zapory ani RBAC.

**Sprawdzenie.** Po `docker restart docs-azurite` nadal odczytujesz ten sam blob. Jeśli port jest zajęty, znajdź konflikt przez `docker ps`. Po restarcie nie uruchamiaj ponownie `docker run` dla tej samej nazwy.

[Szablony .NET](https://learn.microsoft.com/en-us/dotnet/core/tools/dotnet-new) · [Azurite](https://learn.microsoft.com/en-us/azure/storage/common/storage-install-azurite) · [operacje Blob w C#](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-dotnet-how-to-use-blobs) · [testy integracyjne ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/test/integration-tests)

<a id="s2"></a>

## Sesja 2. Zaloguj dwie osoby i ustal dział po stronie API

### 2.1. Rejestracja zasobu i klienta

1. W `Microsoft Entra ID → App registrations → New registration` utwórz `docs-api-lab`, tylko dla kont tego katalogu. Zapisz Application (client) ID jako `API_ID`. W `Expose an API` ustaw URI `api://API_ID` z podstawionym GUID. Dodaj aktywny delegowany scope `Documents.Access`. Ustaw zgodę zgodnie z polityką dzierżawy. Używaj tokenów dostępu w wersji 2, w manifeście Microsoft Graph sprawdź `api.requestedAccessTokenVersion` równe `2`.
2. W `App roles` rejestracji **API** dodaj role dla Users/Groups o wartościach `Dept.Finance` i `Dept.HR`. W `Enterprise applications → docs-api-lab → Users and groups` przypisz kontu A finanse, kontu B HR. Do testu odmowy wykorzystaj później konto z obiema rolami. Po zmianie pobierz świeży token.
3. Zarejestruj oddzielną aplikację `docs-client-lab` typu public client, w tej samej dzierżawie. W Authentication dodaj platformę Mobile and desktop applications i przekierowanie `http://localhost` dla przeglądarki systemowej. Nie generuj sekretu. Zapisz `CLIENT_ID`.
4. W rejestracji klienta wybierz `API permissions → Add a permission → My APIs → docs-api-lab → Delegated permissions` i zaznacz `Documents.Access`. Jeżeli wymagana jest zgoda administratora, uzyskaj ją w dzierżawie testowej. Nie zmieniaj globalnych zasad organizacji.
5. Odróżnij identyfikatory. `API_ID` jest odbiorcą tokenu, `CLIENT_ID` wskazuje program proszący o token, `TENANT_ID` identyfikuje katalog. Późniejsze Managed Identities będą miały własne identyfikatory.

[Rejestracja](https://learn.microsoft.com/en-us/entra/identity-platform/quickstart-register-app) · [wystawienie zakresu](https://learn.microsoft.com/en-us/entra/identity-platform/scenario-protected-web-api-expose-scopes) · [role aplikacyjne](https://learn.microsoft.com/en-us/entra/identity-platform/howto-add-app-roles-in-apps) · [logowanie MSAL](https://learn.microsoft.com/en-us/entra/msal/dotnet/acquiring-tokens/desktop-mobile/acquiring-tokens-interactively)

### 2.2. Dodaj ochronę do API

Ustaw w `src/Documents.Api/appsettings.Development.json` sekcję `AzureAd`. Zachowaj istniejące pola, a oznaczenia w nawiasach zastąp prawdziwymi GUID. W Azure przekaż te same wartości przez zmienne środowiskowe.

```json
{
  "AzureAd": {
    "Instance": "https://login.microsoftonline.com/",
    "TenantId": "<TENANT_ID>",
    "ClientId": "<API_ID>"
  }
}
```

Punkt startowy dla `src/Documents.Api/Program.cs`. Polityka wymaga zakresu delegowanego i dokładnie jednej rozpoznanej roli działu. Wyłączenie mapowania nazw pozwala czytać `scp` i `roles` pod oryginalnymi nazwami.

```csharp
using Microsoft.AspNetCore.Authentication.JwtBearer;
using Microsoft.Identity.Web;
using System.Security.Claims;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddMicrosoftIdentityWebApi(builder.Configuration.GetSection("AzureAd"));
builder.Services.Configure<JwtBearerOptions>(JwtBearerDefaults.AuthenticationScheme,
    options => options.MapInboundClaims = false);
builder.Services.AddAuthorization(options =>
    options.AddPolicy("Documents", policy => policy.RequireAuthenticatedUser()
        .RequireAssertion(ctx =>
            ctx.User.FindAll("scp").SelectMany(x => x.Value.Split(' '))
                .Contains("Documents.Access") && Department(ctx.User) is not null)));

var app = builder.Build();
app.UseAuthentication();
app.UseAuthorization();
app.MapGet("/health/live", () => Results.Ok());
var docs = app.MapGroup("/documents").RequireAuthorization("Documents");
docs.MapGet("/whoami", (ClaimsPrincipal user) => Results.Ok(new { department = Department(user) }));
// Tutaj dodaj PUT oraz GET z sesji 3.
app.Run();

static string? Department(ClaimsPrincipal user)
{
    var roles = user.FindAll("roles").Select(x => x.Value)
        .Where(x => x is "Dept.Finance" or "Dept.HR").Distinct().ToArray();
    return roles.Length == 1 ? (roles[0] == "Dept.Finance" ? "finance" : "hr") : null;
}
```

Uruchom `dotnet dev-certs https --trust`, a następnie `ASPNETCORE_ENVIRONMENT=Development dotnet run --project src/Documents.Api --no-launch-profile --urls https://localhost:7142`. Jeśli system nie ufa certyfikatowi programistycznemu, skonfiguruj lokalny magazyn zaufania. Nie wyłączaj walidacji TLS w kliencie.

### 2.3. Wykonaj prawdziwe żądanie z klienta

W `tools/Documents.Client/Program.cs` wstaw poniższy kod. Zastąp trzy znaczniki. Uruchom w drugiej konsoli `dotnet run --project tools/Documents.Client`. Po każdej zmianie konta wykonaj nowe logowanie.

```csharp
using Microsoft.Identity.Client;
using System.Net.Http.Headers;

var client = PublicClientApplicationBuilder.Create("<CLIENT_ID>")
    .WithAuthority("https://login.microsoftonline.com/<TENANT_ID>")
    .WithRedirectUri("http://localhost").Build();
var token = await client.AcquireTokenInteractive(new[] { "api://<API_ID>/Documents.Access" })
    .WithPrompt(Prompt.SelectAccount).ExecuteAsync();
using var http = new HttpClient { BaseAddress = new Uri("https://localhost:7142/") };
http.DefaultRequestHeaders.Authorization = new AuthenticationHeaderValue("Bearer", token.AccessToken);
using var response = await http.GetAsync("documents/whoami");
Console.WriteLine($"{(int)response.StatusCode} {await response.Content.ReadAsStringAsync()}");
```

**Sprawdzenie.** `curl -i https://localhost:7142/documents/whoami` bez tokenu daje 401. Klient A widzi `finance`, klient B `hr`. Poprawnie uwierzytelniony użytkownik z zakresem i obiema rolami dostaje 403. Jeśli dostęp jest blokowany już przez Entra, API nie dostanie żądania. Dla 401 sprawdź wystawcę, wersję, odbiorcę, czas i użycie access tokenu. Dla 403 sprawdź `scp` i `roles`. Nie kopiuj tokenu do zewnętrznych dekoderów. Usuń endpoint pomocniczy po ćwiczeniu lub pozostaw tylko w Development.

[Konfiguracja chronionego API](https://learn.microsoft.com/en-us/entra/identity-platform/scenario-protected-web-api-app-configuration) · [weryfikacja zakresów i ról](https://learn.microsoft.com/en-us/entra/identity-platform/scenario-protected-web-api-verification-scope-app-roles)

<a id="s3"></a>

## Sesja 3. Zaimplementuj przesyłanie i odczyt

### 3.1. Ustal jednoznaczny kontrakt

W `Documents.Contracts` dodaj rekord `public sealed record ProcessDocument(int Version, string Department, Guid DocumentId, string Sha256);`. Ustal wersję 1. Klient generuje `Guid.NewGuid()` **raz** dla dokumentu. Przy ponowieniu używa tego samego ID. W API dział pochodzi tylko z funkcji `Department(user)`.

| HTTP | Działanie | Odpowiedź |
|---|---|---|
| `PUT /documents/{id:guid}` | Surowe UTF-8, Content-Type text/plain, do 1 MiB | 202 i Location po wysłaniu wiadomości, przy konflikcie treści 409 |
| `GET /documents/{id:guid}` | Odczyt statusu i wyniku | 200 z `pending` albo `completed` i wynikiem, brak w swoim dziale daje 404 |
| `GET /documents/{id:guid}/content` | Zwróć oryginał jako załącznik | 200 lub 404. Nigdy nie wystawiaj publicznego URL Storage. |

1. W grupie `docs` mapuj ścieżki względne, np. `docs.MapPut("/{id:guid}", ...)`. Odrzuć pusty GUID, puste pliki i niepoprawny UTF-8 kodem 400. Dla innego typu zwróć 415. Dla rozmiaru ponad 1 048 576 bajtów zwróć 413. Czytaj strumień do limitu plus jeden bajt, również bez Content-Length. Ignoruj nazwę pliku od użytkownika.
2. Oblicz `Convert.ToHexString(SHA256.HashData(bytes))`. Zbuduj klucz wejścia `$"{department}/{id:N}.txt"` w `incoming` oraz klucz wyniku `$"{department}/{id:N}.json"` w `results`. Po stronie API nie przyjmuj ścieżki, kontenera, adresu URL ani działu od klienta.
3. Zapisz oryginał przez `UploadAsync(BinaryData.FromBytes(bytes), overwrite: false)`. Jeśli usługa zwróci `BlobAlreadyExists`, pobierz istniejącą treść i porównaj SHA-256. Inna treść oznacza 409. Taka sama umożliwia ponowne wysłanie wiadomości. Nie traktuj wszystkich błędów Storage jako duplikatu.
4. Opublikuj rekord przez interfejs `IDocumentQueue` z metodą `Task SendAsync(ProcessDocument item, CancellationToken ct)`. Na tym etapie użyj lokalnej implementacji dopisującej do listy testowej. W sesji 4 zastąp ją prawdziwą kolejką. Odpowiadaj 202 dopiero po przyjęciu komunikatu przez nadawcę.
5. W obu GET buduj ścieżki od nowa z bieżącej tożsamości. Jeśli oryginał nie istnieje w tym dziale, zwróć 404 bez sprawdzania innych działów. Gdy oryginał istnieje, a wyniku brak, `GET /documents/{id}` zwraca `pending`. Błędu uprawnień aplikacji do Storage nie zamieniaj na 404.

### 3.2. Rozszerz klienta i testy

Po utworzeniu `http` z tokenem wyślij te żądania. Do kolejnych prób wklej ten sam GUID, również po przełączeniu na konto B. Używaj wyłącznie przykładowego tekstu.

```csharp
var id = Guid.Parse("a40450a8-452f-42ca-9e03-11baaabd937f");
using var content = new StringContent("test-01", System.Text.Encoding.UTF8, "text/plain");
using var put = await http.PutAsync($"documents/{id}", content);
Console.WriteLine($"PUT {(int)put.StatusCode}");
using var status = await http.GetAsync($"documents/{id}");
Console.WriteLine($"GET {(int)status.StatusCode} {await status.Content.ReadAsStringAsync()}");
```

**Uwaga dotycząca testu B.** Po zalogowaniu do HR wykonaj wyłącznie GET. Wysłanie również PUT utworzyłoby drugi dokument w dziale HR pod takim samym identyfikatorem i zmieniłoby sens testu. Zmień treść na koncie A i powtórz PUT z tym samym ID. Oczekuj 409, a pierwszy oryginał ma pozostać bez zmian.

[Bezpieczeństwo przesyłania plików](https://learn.microsoft.com/en-us/aspnet/core/mvc/models/file-uploads) · [wysyłanie danych do Blob](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-blob-upload)

<a id="s4"></a>

## Sesja 4. Podłącz rzeczywistą kolejkę i worker

### 4.1. Utwórz na początek tylko Service Bus

Nie twórz ręcznie drugiego zestawu zasobów, który będzie kolidować ze stanem Terraform. Od tego momentu korzystaj z `infra/base`. Wariant podstawowy to lokalny stan poza Git, bez dostępu CI do tego stanu. Terraform 1.x, provider AzureRM 4.x. W `infra/base/main.tf` zacznij od poniższego pliku. Wybierz własny unikalny sufiks z małych liter i cyfr, np. 8 znaków.

```hcl
terraform {
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.0"
    }
  }
}
provider "azurerm" {
  features {}
}
variable "suffix" { type = string }

resource "azurerm_resource_group" "lab" {
  name     = "rg-docs-${var.suffix}"
  location = "westeurope"
  tags     = { purpose = "secure-docs-lab" }
}
resource "azurerm_servicebus_namespace" "bus" {
  name                          = "sb-docs-${var.suffix}"
  resource_group_name           = azurerm_resource_group.lab.name
  location                      = azurerm_resource_group.lab.location
  sku                           = "Standard"
  local_auth_enabled            = false
  public_network_access_enabled = true
}
resource "azurerm_servicebus_queue" "jobs" {
  name               = "process-document"
  namespace_id       = azurerm_servicebus_namespace.bus.id
  max_delivery_count = 5
}
output "sb_fqdn" { value = "${azurerm_servicebus_namespace.bus.name}.servicebus.windows.net" }
output "queue_id" { value = azurerm_servicebus_queue.jobs.id }
```

```bash
export ARM_SUBSCRIPTION_ID="$(az account show --query id -o tsv)"
export TF_VAR_suffix='zmien123'
terraform -chdir=infra/base init
terraform -chdir=infra/base fmt
terraform -chdir=infra/base validate
terraform -chdir=infra/base plan -out=base.tfplan
# Po przejrzeniu subskrypcji, nazw, regionu i kosztu
terraform -chdir=infra/base apply base.tfplan
export ServiceBus__Namespace="$(terraform -chdir=infra/base output -raw sb_fqdn)"
export ServiceBus__Queue=process-document
```

Zapisz użyty sufiks lokalnie i odtwórz te zmienne w kolejnych terminalach. Konfiguracja .NET zamienia podwójny znak podkreślenia na separator `:`. W portalu otwórz kolejkę, IAM i nadaj swojemu użytkownikowi laboratoryjnemu `Azure Service Bus Data Sender` oraz `Azure Service Bus Data Receiver` na tej kolejce. Do lokalnej próby wybierz `AzureCliCredential` po `az login`. W Azure zastąpisz ją konkretną Managed Identity. Jeśli nie możesz tworzyć zasobów u dostawcy, sprawdź rejestrację `Microsoft.ServiceBus` i uprawnienia w subskrypcji.

[Terraform w Azure](https://learn.microsoft.com/en-us/azure/developer/terraform/) · [uwierzytelnienie Terraform](https://learn.microsoft.com/en-us/azure/developer/terraform/authenticate-to-azure) · [lokalne uwierzytelnienie SDK](https://learn.microsoft.com/en-us/dotnet/azure/sdk/authentication/local-development-dev-accounts) · [role Service Bus](https://learn.microsoft.com/en-us/azure/service-bus-messaging/service-bus-managed-service-identity)

### 4.2. Zastąp atrapę nadawcą

Zarejestruj jeden `ServiceBusClient` na czas życia procesu i utwórz z niego `CreateSender("process-document")`. Namespace podawaj bez prefiksu `https://` i bez nazwy kolejki. Fragment metody implementującej `IDocumentQueue` przyjmuje już skonfigurowany `sender` oraz obiekt `item`.

```csharp
var key = $"{item.Department}:{item.DocumentId:N}";
var message = new ServiceBusMessage(BinaryData.FromObjectAsJson(item))
{
    MessageId = key,
    CorrelationId = item.DocumentId.ToString("N"),
    ContentType = "application/json"
};
await sender.SendMessageAsync(message, ct);
```

Jeśli Blob zapisał się, ale wysyłka do kolejki nie powiodła się, zwróć 503 z instrukcją ponowienia tego samego PUT. Klient powtarza operację z tym samym ID i treścią. Sam zapis do Blob i publikacja do Service Bus nie są atomowe. Jeśli klient już nie ponowi operacji, dokument może pozostać bez wyniku. Jako rozszerzenie zbuduj okresowe uzgadnianie brakujących wyników lub trwały outbox.

### 4.3. Zaimplementuj worker w `BackgroundService`

1. W `Documents.Worker` podłącz ten sam namespace, kolejkę i lokalny Azurite. W `ExecuteAsync` utwórz `ServiceBusProcessor` z `AutoCompleteMessages = false`, `MaxConcurrentCalls = 1` i `ReceiveMode = ServiceBusReceiveMode.PeekLock`. Podłącz `ProcessMessageAsync` i `ProcessErrorAsync`, wywołaj `StartProcessingAsync`, czekaj na zatrzymanie usługi i w `finally` zakończ `StopProcessingAsync`. Zwalniaj procesor i klienta asynchronicznie.
2. W handlerze zdeserializuj `args.Message.Body.ToObjectFromJson<ProcessDocument>()`. Odrzuć null, błędny JSON, wersję inną niż 1, nieznany dział, pusty GUID oraz niepoprawny SHA-256. Dla błędu trwałego wywołaj `args.DeadLetterMessageAsync(args.Message, "InvalidContract", "Invalid fields")` i zakończ handler. Nie przyjmuj dowolnego URL ani ścieżki.
3. Wylicz klucz jak w sesji 3, odczytaj blob z `incoming`, sprawdź długość i SHA-256. Trwała niezgodność skrótu trafia do DLQ. Dla przejściowej niedostępności nie potwierdzaj sukcesu. Pozwól SDK ponowić dostawę po błędzie handlera lub użyj jednego jawnego `AbandonMessageAsync`.
4. Utwórz wynik z `documentId`, `sha256` i `sizeBytes` w `results`. Użyj `overwrite: false`. Jeżeli wynik już istnieje, sprawdź zgodność ID i skrótu. Tylko zgodny wynik oznacza bezpieczny duplikat. Niezgodność oznacz jako błąd trwały. Zapis warunkowy zabezpiecza przed wyścigiem dwóch replik.
5. Dopiero po trwałym zapisie lub weryfikacji duplikatu wywołaj `await args.CompleteMessageAsync(args.Message)`. Zaloguj ID, wynik, DeliveryCount i czas. Nigdy nie zapisuj treści dokumentu, tokenów ani ciała błędnej wiadomości.

**Test lokalny.** Zatrzymaj workera, wykonaj PUT i zobacz `pending`. W Service Bus Explorer wybierz `Peek`, aby obejrzeć wiadomość bez usuwania. Uruchom workera przez `DOTNET_ENVIRONMENT=Development dotnet run --project src/Documents.Worker`. Oczekuj `completed`. Powtórz PUT dwa razy. Wynik ma pozostać jeden. Do testu duplikatów nie włączaj w kolejce funkcji wykrywania duplikatów według MessageId. Jeśli Portal nie daje dostępu do danych, sprawdź role i w Explorerze wybierz logowanie Entra. Zatrzymaj lokalnego workera przed startem wersji chmurowej, żeby nie odbierał jej wiadomości.

[Service Bus i .NET](https://learn.microsoft.com/en-us/azure/service-bus-messaging/service-bus-dotnet-get-started-with-queues) · [blokady i potwierdzanie](https://learn.microsoft.com/en-us/azure/service-bus-messaging/message-transfers-locks-settlement) · [DLQ](https://learn.microsoft.com/en-us/azure/service-bus-messaging/service-bus-dead-letter-queues) · [Service Bus Explorer](https://learn.microsoft.com/en-us/azure/service-bus-messaging/explorer)

<a id="s5"></a>

## Sesja 5. Zbuduj bazę infrastruktury i role

### 5.1. Rozbuduj `infra/base`

Dodawaj po jednej grupie zasobów w plikach `storage.tf`, `platform.tf` i `roles.tf`. Za każdym razem wywołaj `fmt`, `validate`, sprawdź nowy plan i dopiero wtedy zastosuj go. Nie stosuj ponownie zapisanego wcześniej planu. Wybieraj ten sam region co w sesji 4.

| Zasób Terraform | Co ustawić | Jak zweryfikować |
|---|---|---|
| `azurerm_storage_account` | `stdocsSUFIKS`, StorageV2, Standard LRS, TLS 1.2+, HTTPS, wyłącz anonimowy dostęp do blobów | Kontenery nie są publiczne. W testach używasz Entra i RBAC. |
| `azurerm_storage_container` × 2 | `incoming`, `results`, `container_access_type = "private"`, `storage_account_id` | Oba istnieją przed uruchomieniem API. |
| `azurerm_container_registry` | `crdocsSUFIKS`, Basic, konto administratora wyłączone, tryb RBAC Registry Permissions dla prostych ról | Zapisz realny login server i sprawdź tryb uprawnień. |
| `azurerm_user_assigned_identity` × 3 | `id-docs-api`, `id-docs-worker`, `id-docs-pull` | Zapisz resource ID, client ID i principal ID każdej. |
| `azurerm_log_analytics_workspace` i `azurerm_application_insights` | `PerGB2018`, workspace połączony z Application Insights, typ web | Zapisz nazwę workspace. Connection string przekaż z chronionej konfiguracji. |
| `azurerm_container_app_environment` | `cae-docs`, logi do tego workspace, publiczne środowisko, profil Consumption | API wystawisz przez ingress, worker pozostanie bez ingressu. |

Przykładowy fragment `infra/base/storage.tf`. Przy wprowadzaniu ograniczeń sieciowych konta sprawdź, czy komputer uruchamiający Terraform nadal może wykonać operacje na danych.

```hcl
resource "azurerm_storage_account" "docs" {
  name                            = "stdocs${var.suffix}"
  resource_group_name             = azurerm_resource_group.lab.name
  location                        = azurerm_resource_group.lab.location
  account_tier                    = "Standard"
  account_replication_type        = "LRS"
  min_tls_version                 = "TLS1_2"
  https_traffic_only_enabled       = true
  allow_nested_items_to_be_public = false
}
resource "azurerm_storage_container" "incoming" {
  name                  = "incoming"
  storage_account_id    = azurerm_storage_account.docs.id
  container_access_type = "private"
}
resource "azurerm_storage_container" "results" {
  name                  = "results"
  storage_account_id    = azurerm_storage_account.docs.id
  container_access_type = "private"
}
output "blob_endpoint" { value = azurerm_storage_account.docs.primary_blob_endpoint }
```

Dla pozostałych pozycji użyj osobnych zasobów. Przykład tożsamości workera skopiuj jeszcze dwa razy, zmieniając etykietę Terraform i nazwę na odpowiednią dla API oraz pobierania obrazów.

```hcl
resource "azurerm_user_assigned_identity" "worker" {
  name                = "id-docs-worker"
  resource_group_name = azurerm_resource_group.lab.name
  location            = azurerm_resource_group.lab.location
}
output "worker_identity_id" { value = azurerm_user_assigned_identity.worker.id }
output "worker_client_id" { value = azurerm_user_assigned_identity.worker.client_id }
```

### 5.2. Nadaj role na najwęższym praktycznym zakresie

| Podmiot | Zakres | Rola |
|---|---|---|
| `id-docs-api` | `incoming` | Storage Blob Data Contributor |
| `id-docs-api` | `results` | Storage Blob Data Reader |
| `id-docs-api` | kolejka `process-document` | Azure Service Bus Data Sender |
| `id-docs-worker` | `incoming` | Storage Blob Data Reader |
| `id-docs-worker` | `results` | Storage Blob Data Contributor |
| `id-docs-worker` | kolejka `process-document` | Azure Service Bus Data Receiver |
| `id-docs-pull` | rejestr ACR w trybie RBAC | AcrPull |
| Osoba budująca obraz lub CI | rejestr ACR w trybie RBAC | AcrPush |

W trybie ABAC zastosuj odpowiednio `Container Registry Repository Reader` i `Container Registry Repository Writer` oraz ograniczenia repozytoriów. Sprawdź obsługę tokenów ARM zgodnie z [instrukcją pobierania obrazu](https://learn.microsoft.com/en-us/azure/container-apps/managed-identity-image-pull). Tożsamość pull jest przypisana obu aplikacjom i służy wyłącznie do odczytu obrazów.

**Przykład przypisania.** Jeśli w HCL nazwałeś zasoby `docs` i `worker`, zbuduj ARM ID kontenera według następującego wzorca. Dla Service Bus jako zakres podaj `azurerm_servicebus_queue.jobs.id`.

```hcl
resource "azurerm_role_assignment" "worker_input_read" {
  scope                = "${azurerm_storage_account.docs.id}/blobServices/default/containers/incoming"
  role_definition_name = "Storage Blob Data Reader"
  principal_id         = azurerm_user_assigned_identity.worker.principal_id
  depends_on           = [azurerm_storage_container.incoming]
}
```

`principal_id` jest odbiorcą roli RBAC. `client_id` podasz SDK jako `AZURE_CLIENT_ID`. Pełny `id` zasobu podasz podczas przypinania tożsamości do Container App. Rola Contributor do blobów pozwala również usuwać dane. Jest wygodna w laboratorium, a w produkcji warto ograniczyć ją rolą niestandardową. Separacja działów jest logiczna wewnątrz API. Przejęcie jego tożsamości dawałoby dostęp do danych obu działów.

### 5.3. Przełącz klientów na Azure

W konstrukcji zależności używaj jawnego profilu lokalnego. W Development lokalny Blob korzysta z Azurite, a Service Bus z konta dewelopera. W Azure każdy proces używa osobnej tożsamości. Przykład dla procesu w Azure z pakietami `Azure.Identity`, `Azure.Storage.Blobs` i `Azure.Messaging.ServiceBus`.

```csharp
var id = Environment.GetEnvironmentVariable("AZURE_CLIENT_ID")
    ?? throw new InvalidOperationException("Brak AZURE_CLIENT_ID");
var cred = new ManagedIdentityCredential(ManagedIdentityId.FromUserAssignedClientId(id));
var blobs = new BlobServiceClient(new Uri(builder.Configuration["Storage:Endpoint"]!), cred);
var bus = new ServiceBusClient(builder.Configuration["ServiceBus:Namespace"]!, cred);
builder.Services.AddSingleton(blobs);
builder.Services.AddSingleton(bus);
```

**Sprawdzenie.** W IAM użyj `Check access` na każdym kontenerze oraz kolejce. Worker ma czytać oryginał, ale nie może go zmienić. API może pobrać wynik, ale nie może go zapisać. Zweryfikuj to także testem w sesji 8. Po propagacji ponowny `terraform -chdir=infra/base plan` nie powinien proponować zmian.

[Tożsamość zarządzana w .NET](https://learn.microsoft.com/en-us/dotnet/azure/sdk/authentication/user-assigned-managed-identity) · [role Storage](https://learn.microsoft.com/en-us/azure/storage/common/storage-auth-aad-rbac-cli) · [role ACR](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-rbac-built-in-roles-overview) · [rola i zakres Azure RBAC](https://learn.microsoft.com/en-us/azure/role-based-access-control/role-assignments-cli) · [zdalny stan Terraform](https://learn.microsoft.com/en-us/azure/terraform/terraform-backend)

<a id="s6"></a>

## Sesja 6. Wdróż API i workera do Container Apps

### 6.1. Zbuduj obrazy

Zapisz poniższy `Dockerfile` w katalogu głównym. Dodaj do `.dockerignore` co najmniej `.git`, `**/bin`, `**/obj`, `infra`, `.local`, `**/.env*`, `**/appsettings.Development.json`. Używaj wersji .NET odpowiadającej projektom. Oba projekty odwołują się do biblioteki Contracts, więc kontekstem kompilacji musi być główny katalog repozytorium. Obraz ASP.NET zawiera też runtime potrzebny workerowi.

```dockerfile
FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
ARG PROJECT
WORKDIR /src
COPY src/ src/
RUN dotnet publish "src/$PROJECT/$PROJECT.csproj" -c Release -o /out --no-self-contained

FROM mcr.microsoft.com/dotnet/aspnet:10.0
ARG PROJECT
ENV APP_DLL=$PROJECT.dll
ENV ASPNETCORE_HTTP_PORTS=8080
WORKDIR /app
COPY --from=build /out/ .
USER $APP_UID
ENTRYPOINT ["sh", "-c", "exec dotnet \"$APP_DLL\""]
```

Zapisz zmiany w Git po przejrzeniu `git status`. Sprawdź dostęp Docker i rolę push. Uruchom z katalogu repozytorium. Obrazy budujesz lokalnie dla Linux x64, również na komputerze ARM.

```bash
ACR="crdocs$TF_VAR_suffix"
LOGIN=$(az acr show -n "$ACR" --query loginServer -o tsv)
TAG=$(git rev-parse --short=12 HEAD)
az acr login --name "$ACR"
docker build --platform linux/amd64 --build-arg PROJECT=Documents.Api -t "$LOGIN/docs-api:$TAG" .
docker build --platform linux/amd64 --build-arg PROJECT=Documents.Worker -t "$LOGIN/docs-worker:$TAG" .
docker push "$LOGIN/docs-api:$TAG"
docker push "$LOGIN/docs-worker:$TAG"
az acr repository show-tags -n "$ACR" --repository docs-api -o table
az acr repository show-tags -n "$ACR" --repository docs-worker -o table
```

Jeżeli kompilacja nie znajduje `Directory.Build.props` lub pliku centralnych wersji pakietów dodanego przez Ciebie, skopiuj go w etapie build przed `dotnet publish`. Nie używaj zmiennego tagu `latest`. Nie nadpisuj już opublikowanych tagów.

### 6.2. Druga konfiguracja Terraform

W `infra/apps` umieść kopię bloku `terraform` i `provider` z sesji 4. To nowy katalog z własnym stanem. Z `infra/base` wystaw zwykłe outputs dla nazwy grupy, ID środowiska, serwera ACR, endpointów, ID i client ID tożsamości. Odczytaj `terraform -chdir=infra/base output`. Przekaż je jako zmienne w lokalnym `infra/apps/lab.auto.tfvars`, którego nie dodajesz do repozytorium. Oddzielenie tych konfiguracji zapobiega próbie uruchomienia aplikacji, zanim pojawi się jej obraz.

Poniższy szablon obejmuje obie aplikacje. Zdefiniuj zmienne z listy przed użyciem. Dla każdej dodaj blok, np. `variable "api_client_id" { type = string }`. Wszystkie są tekstowe. Pole `tag` podawaj przy planowaniu. `api_client_id` i `worker_client_id` dotyczą Managed Identity, a `entra_api_id` rejestracji API.

```hcl
locals {
  services = {
    api = {
      id = var.api_identity_id
      client = var.api_client_id
      image = "docs-api"
    }
    worker = {
      id = var.worker_identity_id
      client = var.worker_client_id
      image = "docs-worker"
    }
  }
}
resource "azurerm_container_app" "docs" {
  for_each                     = local.services
  name                         = "ca-docs-${each.key}"
  resource_group_name          = var.rg
  container_app_environment_id = var.environment_id
  revision_mode                = "Single"
  identity {
    type         = "UserAssigned"
    identity_ids = [var.pull_identity_id, each.value.id]
  }
  registry {
    server   = var.acr_server
    identity = var.pull_identity_id
  }
  template {
    min_replicas = each.key == "worker" ? 1 : 0
    max_replicas = each.key == "worker" ? 1 : 2
    container {
      name   = each.key
      image  = "${var.acr_server}/${each.value.image}:${var.tag}"
      cpu    = 0.25
      memory = "0.5Gi"
      dynamic "env" {
        for_each = merge({
          AZURE_CLIENT_ID       = each.value.client
          Storage__Endpoint     = var.blob_endpoint
          ServiceBus__Namespace = var.sb_fqdn
          ServiceBus__Queue     = "process-document"
        }, each.key == "api" ? {
          AzureAd__Instance = "https://login.microsoftonline.com/"
          AzureAd__TenantId = var.tenant_id
          AzureAd__ClientId = var.entra_api_id
        } : {})
        content {
          name  = env.key
          value = env.value
        }
      }
    }
  }
  dynamic "ingress" {
    for_each = each.key == "api" ? [1] : []
    content {
      external_enabled           = true
      allow_insecure_connections = false
      target_port                = 8080
      traffic_weight {
        latest_revision = true
        percentage      = 100
      }
    }
  }
}
```

**Plik `infra/apps/variables.tf`**

```hcl
variable "rg" { type = string }
variable "environment_id" { type = string }
variable "acr_server" { type = string }
variable "tag" { type = string }
variable "pull_identity_id" { type = string }
variable "api_identity_id" { type = string }
variable "worker_identity_id" { type = string }
variable "api_client_id" { type = string }
variable "worker_client_id" { type = string }
variable "blob_endpoint" { type = string }
variable "sb_fqdn" { type = string }
variable "tenant_id" { type = string }
variable "entra_api_id" { type = string }
```

W pliku `lab.auto.tfvars` wstaw po jednym przypisaniu w każdym wierszu, np. `rg = "rg-docs-zmien123"`. Pomiń `tag`, ponieważ podasz go w CLI. Endpoint Blob ma format `https://NAZWA.blob.core.windows.net/`. ACR i Service Bus podaj jako FQDN bez schematu.

```bash
terraform -chdir=infra/apps init
terraform -chdir=infra/apps fmt
terraform -chdir=infra/apps validate
terraform -chdir=infra/apps plan -var="tag=$TAG" -out=release.tfplan
# Sprawdź wersje obrazów, obie tożsamości i ingress tylko w API.
terraform -chdir=infra/apps apply release.tfplan
RG="rg-docs-$TF_VAR_suffix"
HOST=$(az containerapp show -g "$RG" -n ca-docs-api --query properties.configuration.ingress.fqdn -o tsv)
curl -i "https://$HOST/health/live"
curl -i "https://$HOST/documents/a40450a8-452f-42ca-9e03-11baaabd937f"
```

**Odbiór wdrożenia.** Oczekuj odpowiednio 200 i 401. W kliencie MSAL zamień adres bazowy API na `https://FAKTYCZNY-FQDN/`. Redirect URI klienta pozostaje lokalny. Ponów PUT i GET. Sprawdź w rewizjach, że oba procesy działają, a worker nie ma URL. Jeśli obraz się nie pobiera, sprawdź rolę pull, tryb ACR, tokeny ARM, serwer i tag. Jeśli worker rusza i nie odbiera wiadomości, sprawdź FQDN, nazwę kolejki, rolę Receiver i to, czy nie działa jeszcze lokalny proces.

**Koszt.** Worker ma jedną działającą replikę nawet przy pustej kolejce. Po ćwiczeniu usuń środowisko lub dodaj skalowanie Service Bus z Managed Identity i przetestuj start od zera. Samo ustawienie minimum na zero bez źródła zdarzeń grozi zatrzymaniem przetwarzania.

[Docker i .NET](https://learn.microsoft.com/en-us/dotnet/core/docker/build-container) · [wdrożenie obrazu w ACA](https://learn.microsoft.com/en-us/azure/container-apps/get-started-existing-container-image-portal) · [tożsamość dla pull](https://learn.microsoft.com/en-us/azure/container-apps/managed-identity-image-pull) · [skalowanie](https://learn.microsoft.com/en-us/azure/container-apps/scale-app) · [sondy](https://learn.microsoft.com/en-us/azure/container-apps/health-probes) · [ograniczenie źródłowych IP](https://learn.microsoft.com/en-us/azure/container-apps/ip-restrictions)

<a id="s7"></a>

## Sesja 7. Dostarczanie wersji i obserwowalność

### 7.1. Pipeline GitHub Actions bez hasła do Azure

Wariant bazowy pozostawia wdrożenie Terraform po zatwierdzeniu lokalnie. Poniżej uruchamiasz automatyczny build i publikację obrazów. Pełny automatyczny deploy wymaga osobnego dostępu do stanu.

1. Utwórz prywatne repozytorium. Dodaj środowisko GitHub `lab` i zezwól tylko na chronioną gałąź `main`. Jeśli plan pozwala, dodaj zatwierdzanie wdrożeń. Utwórz w Azure nową tożsamość `id-docs-ci`, bez ról do dokumentów. Nadaj prawo push do ACR oraz możliwość odczytania konfiguracji rejestru, jeżeli jest potrzebna do używanych poleceń.
2. W `Federated credentials → Add credential → GitHub Actions` wybierz właściwą organizację, repozytorium i encję Environment `lab`. Sprawdź issuer `https://token.actions.githubusercontent.com`, subject `repo:ORG/REPO:environment:lab` i audience `api://AzureADTokenExchange`.
3. W zmiennych środowiska GitHub zapisz `AZURE_CLIENT_ID` tożsamości CI, `AZURE_TENANT_ID`, `AZURE_SUBSCRIPTION_ID` i `ACR_NAME`. Nie dodawaj client secret. W osobnym zadaniu PR, bez uprawnień OIDC, wykonuj `dotnet restore`, `dotnet build` i `dotnet test`.
4. W `.github/workflows/release.yml` utwórz workflow po push na `main`, z zadaniem na `ubuntu-latest` i `environment: lab`. Ustaw uprawnienia zadania `contents: read` oraz `id-token: write`. Po checkout i testach użyj `azure/login` zgodnie z [przykładem Microsoft](https://learn.microsoft.com/en-us/azure/developer/github/connect-from-azure-openid-connect), przekazując pola `client-id`, `tenant-id`, `subscription-id` ze zmiennych środowiska. Wybierz wspierane wersje akcji i przypnij zweryfikowane wersje do commitów.
5. Ustaw `ACR` na wartość `ACR_NAME` i powtórz komendy budowania i push z sesji 6 od pobrania `LOGIN`. Zapisz tag w podsumowaniu wykonania. Zaplanuj w `infra/apps` wydanie z identycznym tagiem. Dla rollbacku zbuduj **nowy plan** z poprzednim istniejącym tagiem i przetestuj API oraz workera.
6. Opcjonalny pełny CD. Utwórz osobny prywatny kontener stanu poza grupą, którą usuwasz. Skonfiguruj backend `azurerm` z uwierzytelnianiem Entra, zrób kopię stanu, przenieś `infra/apps` przez `terraform init -migrate-state` i potwierdź brak zmian. Oddzielnej tożsamości wdrażającej nadaj prawo do zapisu stanu na tym kontenerze oraz wymagane prawa do aktualizacji dwóch aplikacji, odczytu środowiska i przypisania wskazanych Managed Identities. Przekaż zmienne przez konfigurację CI. W chronionym zadaniu skonfiguruj OIDC providera i backendu, wykonaj plan, przegląd i apply. Nie publikuj planu w komentarzach PR. Unikaj równoległego zarządzania obrazem przez Terraform i `az containerapp update`.

**Próba.** PR z gałęzi roboczej wykonuje testy i nie publikuje obrazu. Po połączeniu z main w obu repozytoriach ACR powstaje identyczny tag. Powrót do poprzedniego tagu przywraca poprzednią wersję. [OIDC](https://learn.microsoft.com/en-us/azure/developer/github/connect-from-azure-openid-connect) · [rewizje ACA](https://learn.microsoft.com/en-us/azure/container-apps/revisions) · [stan w Blob](https://learn.microsoft.com/en-us/azure/terraform/terraform-backend)

### 7.2. Prześledź jeden dokument

1. Dodaj do API pakiet `Microsoft.OpenTelemetry`. Jeśli w projekcie jest już `var app = builder.Build();`, nie twórz drugiego buildera. Przed `builder.Build()` wywołaj `builder.UseMicrosoftOpenTelemetry(o => { o.Exporters = ExportTarget.AzureMonitor; });` z `using Microsoft.OpenTelemetry;`. Skonfiguruj `APPLICATIONINSIGHTS_CONNECTION_STRING` przez ustawienia aplikacji w Terraformie. Nie publikuj tej wartości ani stanu. Wybierz jedną dystrybucję OpenTelemetry. Nie inicjalizuj drugiej równolegle.
2. Zarówno w API, jak i w workerze dodaj strukturalne logi konsolowe z polami `DocumentId`, `Stage`, `DurationMs` i `Outcome`. Ustal ten sam format GUID bez myślników. Użyj zdarzeń `Accepted`, `Started`, `Completed`, `Duplicate`, `DeadLetter`. ID operacji to pomoc diagnostyczna, a nie mechanizm kontroli dostępu. Nie loguj danych klientów.
3. Powtórz build i wdrożenie. Wyślij nowy plik. W Application Insights sprawdź żądanie API. W Log Analytics wykonaj KQL poniżej, podstawiając właściwe ID. Zapytanie zakłada bezpośrednią integrację logów Container Apps z workspace.

```kusto
let doc = "a40450a8452f42ca9e0311baaabd937f";
ContainerAppConsoleLogs_CL
| where TimeGenerated > ago(1h)
| where ContainerAppName_s in ("ca-docs-api", "ca-docs-worker")
| where Log_s contains doc
| project TimeGenerated, ContainerAppName_s, RevisionName_s, Log_s
| order by TimeGenerated asc
```

4. Dla błędów uruchomienia sprawdź `ContainerAppSystemLogs_CL`. W Azure Monitor ustaw alert metryczny dla liczby wiadomości w DLQ większej od zera, zawężony do kolejki. Skonfiguruj własną grupę akcji i zweryfikuj alert kontrolowanym błędem. Uwzględnij koszt reguły i czas próbkowania.

[OpenTelemetry w .NET](https://learn.microsoft.com/en-us/azure/azure-monitor/app/opentelemetry-enable) · [tabele logów ACA](https://learn.microsoft.com/en-us/azure/container-apps/log-monitoring) · [alerty metryczne](https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-create-metric-alert-rule)

<a id="s8"></a>

## Sesja 8. Testy odbiorowe i naprawa awarii

Dla każdego wiersza zanotuj żądanie, wynik rzeczywisty i dowód w logach. Użyj nowego GUID w każdym niezależnym scenariuszu. Wprowadź jedną zmianę naraz w swoim laboratorium.

| Próba | Jak ją wykonać | Oczekiwany wynik i przywrócenie |
|---|---|---|
| Uwierzytelnianie | GET bez tokenu, następnie z poprawnym tokenem A | 401, następnie prawidłowa odpowiedź dla zasobu A |
| Izolacja | Konto A tworzy plik, B próbuje GET statusu i treści bez uprzedniego PUT | Oba 404 dla B. Konto A nadal pobiera oryginał. |
| Walidacja | Wyślij 1 MiB + 1 bajt, pusty plik i zły MIME | Odpowiednio 413, 400, 415. Brak wiadomości. |
| Ponowienie | Dwa identyczne PUT, a potem inne dane pod tym samym ID | Jeden oryginał i jeden wynik. Zmiana treści daje 409. |
| Brak nadawcy | W wersji testowej podstaw nadawcę zgłaszającego błąd po zapisie oryginału | 503. Po przywróceniu nadawcy ponów z identycznym ID i uzyskaj wynik. |
| Awaria po zapisie | W lokalnym workerze jednorazowo zgłoś wyjątek między zapisem nowego wyniku i Complete | Kolejna dostawa uznaje zgodny wynik za duplikat. Wyłącz symulację. |
| Zły kontrakt | Wyślij testowo syntetyczny JSON z Version 99 przez Explorer | DLQ z powodem InvalidContract. Sprawdź alert, popraw komunikat i ponów jako nową wiadomość. Usuń z DLQ wyłącznie swój test. |
| Uprawnienia procesów | W testowej wersji wykonaj próbę utworzenia nowego kontrolnego bloba z API w results i z workera w incoming | Oczekuj odmowy 403 w obu kierunkach. Usuń kod próby. Jeśli zapis się udał, sprawdź role odziedziczone i usuń plik kontrolny. |
| Odzyskanie | Użyj poprzedniego tagu w planie i ponownie wykonaj komplet PUT, GET i pobranie | Obie aplikacje pracują. Zapisz zmierzony czas powrotu. |

### Rozszerzenie sieciowe po AZ-104

Zamiast od razu blokować sieć przygotuj drugi wariant środowiska ACA ze zintegrowaną siecią. Dla Workload Profiles zarezerwuj osobną podsieć /24 delegowaną do `Microsoft.App/environments` oraz inną na PE. Skonfiguruj Private Endpoint subresource `blob` i strefę `privatelink.blob.core.windows.net` z linkiem do VNet. W kontenerze diagnostycznym sprawdź, czy standardowy FQDN wskazuje prywatny adres. Potwierdź odczyt przez API i workera. Dopiero potem wyłącz publiczny dostęp **do tego konta Storage**, powtórz test z nowym dokumentem i sprawdź odmowę poza VNet. Zapewnij też dostęp sieciowy dla operacji Terraform wymagających dostępu do danych. Nie zamykaj konta stanu ani ACR w tym samym kroku. W tym wariancie Service Bus Standard zostaje na uwierzytelnionym publicznym endpointcie.

[Sieć ACA](https://learn.microsoft.com/en-us/azure/container-apps/custom-virtual-networks) · [konsola diagnostyczna](https://learn.microsoft.com/en-us/azure/container-apps/container-debug-console) · [DNS Private Endpoint](https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-dns)

### Co zachować w portfolio

- [ ] README z architekturą, ograniczeniami i poleceniami startowymi, bez sekretów.
- [ ] Dwie decyzje projektowe. Uzasadnij wybór kolejki i podział uprawnień oraz opisz ograniczenie wspólnej tożsamości API dla obu działów.
- [ ] Macierz testów z faktycznymi wynikami i anonimowym przykładem logu.
- [ ] Instrukcja obsługi zaległych dokumentów i DLQ z warunkiem bezpiecznego ponowienia.
- [ ] Trzyminutowe demo. Pokaż PUT, wynik, odmowę dla HR, duplikat i logi dla jednego ID.
- [ ] Faktyczny koszt sesji, liczba przetworzonych próbek i czas odzyskania. Nie przypisuj laboratorium parametrów dostępności produkcyjnej.

### Sprzątanie

1. Zachowaj potrzebne wyniki. Wyłącz proces publikowania i zatrzymaj lokalnego workera. Sprawdź subskrypcję, sufiks, stan, bieżącą grupę i listę zasobów. Wycofaj ręczne przypisania ról laboratoryjnych. Nie usuwaj współdzielonych tożsamości.
2. Tylko jeśli oba stany dotyczą wyłącznie tego laboratorium, wykonaj po kolei polecenia poniżej. Każdy krok wymaga przeglądu i potwierdzenia. Rozpocznij od aplikacji, ponieważ korzystają ze środowiska i tożsamości w bazie.

```bash
az account show --query '{subscription:name,id:id}' -o table
terraform -chdir=infra/apps state list
terraform -chdir=infra/base state list
terraform -chdir=infra/apps destroy -var="tag=$TAG"
# Dopiero po potwierdzonym usunięciu aplikacji
terraform -chdir=infra/base destroy
docker stop docs-azurite
docker rm docs-azurite
```

3. Jeżeli powstała tylko baza, pomiń polecenia `infra/apps`. Nie kasuj pliku stanu przed usunięciem zasobów. Sprawdź ręcznie utworzone alerty, grupy akcji, tożsamość CI, federację i ewentualny osobny backend. Rejestracje Entra oraz przypisania ról aplikacyjnych nie znikają wraz z grupą zasobów. Usuń wyłącznie obiekty stworzone dla ćwiczenia. Usuń z GitHub zmienne laboratoryjne.
4. Wolumen `docs-azurite` pozostaje lokalnie. Jeżeli nie potrzebujesz próbnych danych, usuń go przez `docker volume rm docs-azurite`. Po aktualizacji danych w Cost Management zweryfikuj koszt i brak osieroconych zasobów.
