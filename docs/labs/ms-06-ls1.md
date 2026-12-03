# MS-06-LS1 — Implementing DHCP

## Cel, środowisko
Server1 w cyber.local, Client7, adresacja 10.0.0.0/24; instalacja/autoryzacja DHCP, scope, lease, reservation.

## Lab Task — Install and Configure DHCP
1. Server Manager > Manage > Add Roles and Features > Role-based or feature-based installation > Server1 > DHCP Server > Add Features > Next > Install.
2. Complete DHCP configuration; Next (Description), administrator w Authorization > Commit.
3. Summary – sprawdź status utworzenia security groups i autoryzacji.
4. Tools > DHCP > server1 > IPv4 > New Scope.
5. Nazwa `Cyber Scope`.
6. Zakres `10.0.0.1`–`10.0.0.200`; maska `255.255.255.0`.
7. Exclusions `10.0.0.1`–`10.0.0.10` > Add.
8. Lease Duration 7 dni.
9. Configure DHCP options now: Yes.
10. Router (Default Gateway) pusty.
11. Parent domain `cyber.local`, DNS `10.0.0.1` > Add.
12. WINS pusty > Next.
13. Activate scope now > Next > Finish.
14. Zweryfikuj Scope w DHCP console; Address Pool, Address Leases, Reservations, Scope Options.
15. Na Client7 Network Connections > IPv4 > Obtain an IP address automatically i DNS automatically.
16. CMD:
```cmd
ipconfig /all
```
Sprawdź IP, maskę, DHCP Enabled, DHCP Server, Lease Obtained/Expires oraz Physical Address.
17. Server1 > DHCP > IPv4 > scope > Address Leases; odszukaj Client7.
18. Reservations > New Reservation.
19. Name `For Client7`, IP `10.0.0.50`, MAC z kroku 16 (własny, nie zrzut cudzej VM), Support types Both > Add.
20. Na kliencie:
```cmd
ipconfig /renew
ipconfig
```
Oczekiwane 10.0.0.50; przy błędzie renew sprawdź, czy rezerwacja już się pojawiła. Jeśli potrzebne, zwolnij dzierżawę przed odnowieniem.

## Troubleshooting
APIPA świadczy o braku prawidłowej dzierżawy; sprawdź scope Active, autoryzację, usługę, tę samą podsieć, MAC i reguły. Inne wartości w Riseup (8 dni, pula do .253) to osobny wariant, nie zamiana powyższego.

## Powiązane zagadnienia

- [DHCP](../06-dhcp/index.md)
- [Rejestr poleceń](../reference/original-commands.md)
- [Indeks laboratoriów](index.md)
