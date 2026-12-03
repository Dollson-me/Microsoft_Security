# Final Project — Windows Server & Active Directory

## Środowisko i wynik
VirtualBox, Windows Server 2016 Desktop Experience, Windows 10, AD DS, DNS, DHCP, GPMC i SMB. Projekt dokumentuje wdrożenie domeny `cyber.local`. Parametry rzeczywiście użyte w projekcie różnią się od poprzednich laboratoriów.

| Element | Parametr |
|---|---|
| Nazwa VM serwera | AD03 |
| Host Windows Server | Server20 |
| Pamięć / dysk | 4 GB / 50 GB |
| Sieć | Internal Network `intnet` |
| Serwer | 10.0.0.4/24, DNS 127.0.0.1 |
| Klient PC1 | 10.0.0.104/24, DNS 10.0.0.4 |
| Domena | cyber.local |
| Gateway | Nie ustawiono |

```mermaid
flowchart LR
  C[PC1 - 10.0.0.104] --- N[Internal Network - 10.0.0.0/24]
  N --- S[Server20 - 10.0.0.4]
  S --- A[AD DS / DNS / GPO / SMB / DHCP]
```

## Task 1 — Instalacja VM i Windows Server
1. VirtualBox > New; nazwa AD03, wybierz ISO Windows Server 2016.
2. Utwórz dysk wirtualny 50 GB, przydziel 4096 MB RAM. Pomiń unattended installation.
3. Network > Adapter 1 > Internal Network, `intnet`. W projekcie włączono dwukierunkowy schowek i drag-and-drop (niezalecane w labie z niezaufanym kodem).
4. Uruchom VM, wybierz język, czas, klawiaturę, Install now, edycję z Desktop Experience.
5. Akceptuj licencję, Custom: Install Windows only, wybierz nieprzydzielony dysk, Next. Poczekaj na restart.
6. Ustaw hasło Administrator (nie zapisuj go w repozytorium).
7. Devices > Insert Guest Additions CD image, This PC > napęd CD, uruchom instalator Windows Guest Additions 7.0.10, zakończ i zrestartuj.

## Task 2 — Nazwa i adres serwera
1. `sysdm.cpl` > Computer Name > Change > Server20 > OK > restart.
2. `ncpa.cpl` > Ethernet > Properties > IPv4 > Properties. IP 10.0.0.4, maska 255.255.255.0, DNS 127.0.0.1, brama pusta.
3. W projekcie zaporę wyłączono. To konfiguracja szkoleniowa; ogranicz reguły do potrzebnych usług i zachowaj zaporę aktywną poza izolowanym labem.

## Task 3 — Instalacja AD DS
Server Manager > Manage > Add Roles and Features > Role-based or feature-based installation > wybierz lokalny serwer > Active Directory Domain Services > Add Features > Next przez Features i AD DS > Install. Po instalacji pojawia się powiadomienie o konfiguracji po wdrożeniu.

## Task 4 — Promocja do DC
Promote this server to a domain controller > Add a new forest > `cyber.local` > Domain Controller Options (DNS, GC, DSRM password) > Next przez DNS Options, Additional Options, Paths, Review Options > Prerequisites Check > Install > restart. Wynik: kafelki AD DS, DNS i File and Storage Services w Server Manager.

## Task 5 — Windows 10 i dołączenie PC1
1. Utwórz VM Windows 10 podłączoną do `intnet`.
2. `sysdm.cpl` > Computer Name > Change > PC1. Restart, jeśli wymagany.
3. IPv4: 10.0.0.104, maska 255.255.255.0, DNS 10.0.0.4. Brama pusta.
4. Projekt pokazuje zmianę ustawień firewalla oraz włączenie reguł ICMP Echo Request. Użyj reguł ograniczonych do segmentu testowego.
5. Computer Name/Domain Changes > Member of Domain > `cyber.local` > OK > uwierzytelnij konto z prawem join > OK > restart.
6. Udokumentowany komunikat `Welcome to the cyber.local domain`. Network Connection Details: IPv4 10.0.0.104, maska 255.255.255.0, DNS 10.0.0.4, DHCP Enabled: No.
7. Na serwerze wykonano ping 10.0.0.104. Wynik: 4 pakiety wysłane, 4 odebrane, 0% strat.

## Task 6 — OU, użytkownicy i grupy
Server Manager > Tools > Active Directory Users and Computers > prawy przycisk domeny > New > Organizational Unit. Utwórz Developers, IT, QA, HR, Designers (tekst projektu mówi Designs; zrzut przedstawia Designers). W każdej OU utwórz pięć kont (np. Dev1–Dev5) przez New > User; wypełnij imię, nazwę logowania, hasło, opcje konta. Następnie New > Group, np. QA-GRP, wybierz Global/Security, Members > Add > wybierz pięć kont > Check Names > OK. Łącznie 25 kont i 5 grup zgodnie z opisem.

W projekcie dodano po jednym użytkowniku każdej grupy do Domain Admins (Properties > Member Of > Add > Domain Admins). Jest to udokumentowane ustawienie, ale nie rekomendacja produkcyjna. Zwykłe konta działowe nie powinny mieć uprawnień administratorów domeny; deleguj zadania i stosuj osobne konta administracyjne.

## Task 7 — GPO ograniczeń użytkownika
1. Server Manager > Tools > Group Policy Management.
2. OU QA > Create a GPO in this domain, and Link it here > `Disable control panel` > Edit.
3. User Configuration > Policies > Administrative Templates > Control Panel > Prohibit access to Control Panel and PC settings > Enabled > Apply > OK.
4. OU HR > utwórz i linkuj `Disable CMD` > Edit.
5. User Configuration > Policies > Administrative Templates > System > Prevent access to the command prompt > Enabled. Opcja wyłączenia przetwarzania skryptów CMD: No. Apply > OK.
6. Dodatkowa weryfikacja: zaloguj użytkowników QA i HR na PC1, sprawdź `gpresult /r` oraz rzeczywiste zachowanie. Projekt nie dokumentuje testu końcowego obu polityk.

## Task 8 — Account Lockout
1. Utwórz GPO `3 attempt pass`.
2. Computer Configuration > Policies > Windows Settings > Security Settings > Account Policies > Account Lockout Policy.
3. Account lockout threshold ustawiony na 3 invalid logon attempts.
4. Account lockout duration: pokazano okno z odznaczonym Define this policy setting; wartość 30 minut jest nieaktywna. Nie potwierdzono efektywnego czasu ani Reset account lockout counter after.
5. Link GPO do domeny `cyber.local`. Dodatkowo sprawdź wynikową politykę przez `Get-ADDefaultDomainPasswordPolicy`; konfiguruj próg, czas blokady i czas resetu świadomie, uwzględniając polityki o wyższym priorytecie.

## Task 9 — File Sharing
1. Na C: utwórz folder Files.
2. Prawy przycisk > Give access to / Specific people (lub Share with).
3. Wybierz grupy Des-GRP oraz Dev-GRP przez Find people, Check Names, ustaw Read. Administrator ma Read/Write, Administrators jest Owner w widocznym kreatorze.
4. Share > Done. Sam kreator nie dowodzi efektywnych praw NTFS. Sprawdź ACL i dostęp z konta każdej grupy oraz konta nieuprawnionego.

## Task 10 — DHCP
1. Server Manager > Add Roles and Features > DHCP Server > Add Features > Next > Install.
2. Complete DHCP configuration > Authorization > Commit > Close.
3. Tools > DHCP > IPv4 > New Scope.
4. Nazwa `Cyber Scope`; oryginalnie scope 10.0.2.120–10.0.2.150, maska 255.255.255.0, wykluczenie 10.0.2.120–10.0.2.130. Dzierżawa 8 dni (odczyt ze zrzutu), router niepodany, DNS domenowy 10.0.0.4, parent domain cyber.local, brak WINS.
5. Activate this scope > Finish. Konsola pokazuje aktywny scope 10.0.2.0.

**Błąd:** hosty są w 10.0.0.0/24, scope dotyczy 10.0.2.0/24. Brak dowodu drugiego segmentu i relay. Dla tej topologii popraw zakres na 10.0.0.120–10.0.0.150, wykluczenie .120–.130, maska /24, DNS 10.0.0.4, brama tylko jeśli istnieje. Na PC1 przełącz IPv4 na DHCP i zweryfikuj dzierżawę; aktywacja scope sama w sobie nie jest testem.

## Task 10 (powtórzona numeracja) — DNS
Tools > DNS > Forward Lookup Zones > cyber.local > New Host (A or AAAA). Name `Client-A`, FQDN `Client-A.cyber.local`, IP 10.0.0.104, Create associated PTR record niezaznaczone > Add Host. To alias nazwy hosta poprzez rekord A, nie dowód zmiany nazwy komputera. Po zmianie adresu klienta na DHCP zaktualizuj rekord lub zaplanuj rezerwację.

## Dodatkowa weryfikacja (nie jest wynikiem z projektu)
```cmd
ipconfig /all
nslookup Client-A.cyber.local
nslookup -type=SRV _ldap._tcp.dc._msdcs.cyber.local
gpresult /r
```
```powershell
Get-ADDomain
Get-ADDomainController
Get-ADDefaultDomainPasswordPolicy
Get-DhcpServerv4Scope
Get-DhcpServerv4Lease -ScopeId 10.0.0.0
Get-SmbShare
Get-Acl C:\Files
```
Brak wykonania testu nie oznacza niepowodzenia; oznacza brak dowodu w raporcie. Nie przypisuj projektowi niezaobserwowanych rezultatów.
