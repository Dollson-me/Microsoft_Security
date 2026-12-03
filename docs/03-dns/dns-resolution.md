# DNS – hierarchia, rekordy i strefy

DNS (Domain Name System) to rozproszony hierarchiczny system nazw. Resolver klienta sprawdza lokalny cache; recursive resolver szuka odpowiedzi, zwykle od root (13 logicznych identyfikatorów A–M, wiele instancji anycast) przez serwery TLD (.com, .org) do serwera autorytatywnego domeny (SLD). Root i TLD zwracają delegacje, autorytatywny zwraca rekord; resolver buforuje odpowiedzi według TTL i odpowiada klientowi. Przykład historyczny `google.com` → `172.217.18.100`. Zapytanie klienta jest zwykle rekurencyjne, zapytania do root/TLD iteracyjne. DNSSEC zapewnia uwierzytelnianie danych i integralność podpisanych rekordów (łańcuch zaufania), nie szyfruje zapytań i nie gwarantuje bezpieczeństwa serwisu WWW. DNS poisoning i on-path mogą podmieniać odpowiedzi; walidacja DNSSEC przeciwdziała podmianie podpisanych danych.

| Rekord | Znaczenie |
|---|---|
| A | Nazwa → IPv4 |
| AAAA | Nazwa → IPv6 |
| CNAME | Alias wskazujący nazwę kanoniczną |
| MX | Serwer pocztowy domeny, priorytet |
| NS | Autorytatywny serwer nazw |
| PTR | Odwrotne mapowanie IP → nazwa |
| SOA | Metadane strefy, numer seryjny, czasy |
| TXT | Dane tekstowe, np. SPF |
| SRV | Lokalizacja usług, port, priorytet i waga (np. LDAP/Kerberos AD) |

Strefa DNS to administracyjnie zarządzany fragment przestrzeni nazw. Primary ma kopię do zapisu, Secondary to kopia tylko do odczytu przez transfery strefy, Stub zawiera ograniczone dane delegacji (SOA, NS, glue A/AAAA). AD-integrated przechowuje strefę w katalogu i replikuje przez AD. Forward lookup zone rozwiązuje nazwę na adres; reverse lookup zone wykorzystuje `in-addr.arpa` lub `ip6.arpa`. Root hints wskazują serwery root; forwarder przekazuje nierozwiązane zapytania wskazanemu resolverowi. W DNS Manager: serwer > Properties > Interfaces / Forwarders / Root Hints; strefa > Properties > General / SOA / Name Servers / Zone Transfers / Security. Rekord dodajesz przez New Host (A or AAAA), New Alias (CNAME) lub New Pointer (PTR).
```cmd
nslookup test-client.cyber.local
nslookup my-favorite-client.cyber.local
ipconfig /flushdns
ipconfig /registerdns
```
`nslookup` rozwiązuje nazwy i rekordy (także reverse); `dig` (ISC) daje szczegółowe wyniki DNS; `ping` testuje ICMP i może wykazać rozwiązywanie nazwy. W AD publiczny DNS nie jest poprawnym zapasowym resolverem klienta domenowego; zewnętrzne zapytania przekazuj z DNS AD przez forwardery. LLMNR opisano w [hardeningu](../10-security-policies-authentication/network-hardening.md).

[Powrót do działu](index.md) · [Laboratoria](../labs/index.md) · [Polecenia](../reference/commands.md)
