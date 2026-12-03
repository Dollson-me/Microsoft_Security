# MS-03-LS1 — Configuring DNS

## Cel
Dodawanie i rozwiązywanie A i CNAME; bonus reverse lookup PTR. Server1, klient Windows 10, DNS domenowy.

## Task 1 — Configure DNS
1. Server Manager > Tools > DNS.
2. SERVER1 > Forward Lookup Zones > cyber.local.
3. Prawy klik > New Host (A or AAAA).
4. Name `test-client`, IP `10.0.0.10` > Add Host > OK.
5. Zaloguj się do Client10.
6. CMD:
```cmd
nslookup test-client.cyber.local
```
7. Wróć do DNS Manager na Server1.
8. Rozwiń SERVER1 > Forward Lookup Zones > cyber.local.
9. New Alias (CNAME).
10. Alias `MY-FAVORITE-CLIENT`.
11. Browse > SERVER1 > Forward Lookup Zones > cyber.local > test-client; target FQDN `test-client.cyber.local` > OK.
12. Zaloguj się na Client10.
13. CMD:
```cmd
nslookup my-favorite-client.cyber.local
```
14. Pytanie: po co CNAME? Umożliwia wiele nazw (usług/klientów) wskazujących jedną nazwę kanoniczną; zmiana adresu A nie wymaga zmiany wszystkich aliasów.

## Task 2 — Bonus
1. Server Manager > DNS > prawy klik SERVER1 > DNS Manager.
2. Reverse Lookup Zones > New Zone.
3. Next > Primary zone.
4. Replication scope: To all DNS servers running on domain controllers in this domain: cyber.local.
5. IPv4 Reverse Lookup Zone.
6. Network ID `10.0.0`.
7. W ćwiczeniu wybrano `Allow both nonsecure and secure dynamic updates`; w normalnej strefie AD zaleca się Secure only.
8. Finish; strefa `0.0.10.in-addr.arpa`.
9. Forward Lookup Zones > cyber.local > test-client.
10. Włącz Update associated pointer (PTR) record > OK.
11. Klient:
```cmd
nslookup 10.0.0.10
```
Wynik: nazwa test-client.cyber.local. A i CNAME wskazują ten sam adres. Jeśli brak PTR, sprawdź strefę, dynamic update i wpis rekordu.

## Powiązane zagadnienia

- [Domain Name System](../03-dns/index.md)
- [Rejestr poleceń](../reference/original-commands.md)
- [Indeks laboratoriów](index.md)
