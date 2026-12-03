# PowerShell dla AD, CSV, Azure i Microsoft Graph

## Cmdlety AD
| Polecenie | Znaczenie |
|---|---|
| New-ADUser / Set-ADUser / Remove-ADUser | Utworzenie, zmiana, usunięcie konta |
| Set-ADAccountPassword | Zmiana/reset hasła |
| Unlock-ADAccount | Odblokowanie |
| Enable-ADAccount / Disable-ADAccount | Włączenie/wyłączenie |
| Get-ADUser | Pobranie kont |
| New-ADGroup / Set-ADGroup / Remove-ADGroup | Grupy |
| Add-ADGroupMember / Remove-ADGroupMember | Członkostwo |
| Get-ADPrincipalGroupMembership | Grupy podmiotu |
| Get-ADGroupMember | Członkowie grupy |
| New-ADOrganizationalUnit | Nowa OU |
| Get-ADDomain / Get-ADDomainController | Informacje domenowe i DC |

Bulk action to działanie na wielu obiektach przez GUI, CLI lub skrypt. SearchBase określa DN bazowy, SearchScope Base/OneLevel/Subtree głębokość, Properties atrybuty, Filter warunek. Przykład historyczny:
```powershell
Get-ADUser -SearchBase "ou=Managers,dc=Cyber,dc=com" -Filter {lastlogondate -lt "May 1, 2019"}
```
Filtr wyszukuje starsze logowania; `LastLogonDate` pochodzi z replikowanego lastLogonTimestamp i nie jest dokładnym czasem ostatniego logowania. Nie wyłączaj kont masowo bez przeglądu, uwzględniaj konta serwisowe. Import-Csv odczytuje rekordy; foreach iteruje; `$User.Firstname` to wartość kolumny. UPN łączy nazwę i suffix domenowy, SAM jest nazwą zgodności. SecureString nie zabezpiecza CSV zawierającego jawne hasło. W [oryginalnych poleceniach](../reference/original-commands.md) zachowano dwa warianty importu CSV, dziewięć OU z błędną oraz poprawną ścieżką, dsadd/dsmod, skrypt AD DS i przykłady Azure.

## Azure i Graph (wiedza dodatkowa kursowa)
Service principal to tożsamość aplikacji; Client Credentials grant OAuth2 pobiera token dla aplikacji na podstawie tenant, application ID, secret. Scope `https://graph.microsoft.com/.default` wskazuje uprawnienia aplikacji nadane dla Graph. Connect-AzAccount zarządza kontekstem Azure; Disable-AzContextAutosave -Scope Process nie zapisuje kontekstu między sesjami. Invoke-RestMethod wykonuje HTTP POST do endpointu tokenów, Connect-MgGraph wykorzystuje token. New-AzADUser tworzy konto w katalogu chmurowym, różne od lokalnego New-ADUser. RBAC ogranicza zakres działań do roli; Intune zarządza urządzeniami, Autopilot rejestracją i wdrożeniem, Sentinel SIEM/SOAR, Defender for Endpoint EDR. Windows Admin Center i RSAT służą do administracji serwerem lokalnym. Zmiennych AppId/TenantId/ClientSecret nie wypełniaj prawdziwymi wartościami w publicznym repo. Generowanie hasła z Get-Random i obcinanie po walidacji nie gwarantuje złożoności końcowej; użyj kryptograficznego generatora i waliduj wynik końcowy. Nie wypisuj sekretów na konsolę. Chocolatey instaluje pakiety; polecenie instalacyjne z notatek pobiera i wykonuje zdalny skrypt, najpierw sprawdź jego pochodzenie i treść. AutoPilotInfo zapisuje dane sprzętowe do CSV – traktuj jako dane organizacji.

[Powrót do działu](index.md) · [Laboratoria](../labs/index.md) · [Polecenia](../reference/commands.md)
