# DHCP – adresacja dynamiczna, zakresy, rezerwacje i failover

DHCP (Dynamic Host Configuration Protocol) przydziela klientom IP, maskę, bramę, DNS i inne opcje. IPv4 używa UDP 67 (serwer), 68 (klient). DHCP rozwiązuje problemy ręcznej konfiguracji, konfliktów adresów i zmian parametrów. DORA: Discover (broadcast poszukujący serwera), Offer (proponowana konfiguracja), Request (wybór/żądanie), Acknowledge (potwierdzenie dzierżawy). DHCPNAK odrzuca nieprawidłowe żądanie. Lease to czas ważności adresu; typowo Windows DHCP 8 dni, T1 przy 50%, T2 przy 87,5%. Pierwsza próba odnowienia zwykle unicast do dotychczasowego serwera, potem broadcast rebinding, po upływie adres nie może być dalej używany. APIPA 169.254/16 oznacza, że klient nie uzyskał normalnej konfiguracji. DHCP relay przekazuje komunikaty między podsieciami.
```mermaid
sequenceDiagram
 participant C as Client
 participant S as DHCP server
 C->>S: Discover
 S->>C: Offer
 C->>S: Request
 S->>C: ACK
```
Scope definiuje zakres IP i maskę; exclusion wyłącza adresy z puli; reservation wiąże identyfikator klienta (zwykle MAC) z adresem; lease to aktualne przydzielenie. Server Options dotyczą serwera, Scope Options konkretnego zakresu, np. 003 Router, 006 DNS Servers, 015 DNS Domain Name, 044 WINS, 046 WINS/NBT Node Type. W domenie DHCP należy autoryzować. Server Manager > Manage > Add Roles and Features > DHCP Server > Install > Complete DHCP configuration > Commit. Tools > DHCP > IPv4 > New Scope > name > start/end IP + mask > exclusions/delay > lease > gateway > DNS/domain > WINS > activate. Zwróć uwagę na adresy statyczne serwerów i drukarek. Dwa serwery DNS podnoszą dostępność. DHCP failover (load balance lub hot standby) synchronizuje dzierżawy między partnerami; nie mylić z samym niezależnym drugim serwerem. DHCP filtering wykorzystuje allow/deny listy MAC (nie jest silnym uwierzytelnianiem). IPAM (zadanie domowe): centralne planowanie, monitoring, zarządzanie DNS/DHCP i przestrzenią IP.

## Wariant Riseup
DC01 10.0.0.1, DC02 10.0.0.2; pula 10.0.0.1–10.0.0.253 /24, wykluczenia 10.0.0.1–10.0.0.10, lease 8 dni, brama 10.0.0.254, alternatywny DC02 10.0.0.2. Brama musi rzeczywiście istnieć. Wariant ćwiczeniowy różni się od projektu.
```cmd
arp -a
ipconfig /flushdns
ipconfig /registerdns
ipconfig /release
ipconfig /renew
```
ARP wyświetla cache adresów MAC; flushdns czyści cache resolvera; registerdns inicjuje rejestrację DNS; release zwalnia dzierżawę, renew ją odnawia. Yersinia to narzędzie testowania protokołów warstwy drugiej, m.in. DHCP; DHCP starvation/rogue DHCP mogą wyczerpać pulę lub podać fałszywą konfigurację. Kontrola: DHCP snooping, port security, autoryzacja i monitoring. Używaj izolacji.

[Powrót do działu](index.md) · [Laboratoria](../labs/index.md) · [Polecenia](../reference/commands.md)
