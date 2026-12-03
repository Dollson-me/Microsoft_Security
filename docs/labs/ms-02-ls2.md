# MS-02-LS2 — Windows Server Configuration

## Cel
Instalacja AD DS, promocja Server1, dołączenie Server2 i klientów do cyber.local. Wymagania: MS-02-LS1, uprawnienia lokalnego admina, prawidłowa sieć wewnętrzna.

## Task 1 — Install Active Directory Domain Services
1. Na Server1 otwórz Server Manager > Manage > Add Roles and Features.
2. Wybierz Role-based or feature-based installation, Server1 z server pool, Active Directory Domain Services; Add Features (m.in. AD DS Tools, AD Administrative Center, AD PowerShell, GPMC).
3. Przejdź do Confirm installation selections, kliknij Install. Po sukcesie zamknij kreator.

## Task 2 — Promotion to DC
1. Flaga w Server Manager > Promote this server to a domain controller.
2. Add a new forest; Root domain name `cyber.local`.
3. Domain Controller Options: DNS/GC, poziomy domyślne, DSRM password laboratoryjny `Pa$$w0rd`.
4. DNS delegation alert > Next.
5. NetBIOS `CYBER`; domyślne Paths, Review Options, Prerequisites Check; jeśli sprawdzenie przejdzie, Install.
6. Automatyczny restart, Applying computer settings, zaloguj się `CYBER\Administrator`.

## Task 3 — Adding Server2 to the Domain
1. Na Core `sconfig`.
2. Opcja 1 Domain/Workgroup, D, `cyber.local`.
3. Konto `cyber\administrator`, hasło z labu. Nie zmieniaj nazwy, zaakceptuj restart.

## Task 4 — Checking Server2 in Server1
Server1 > All Servers > Add Servers > Name Server2 > Find Now > wybierz Server2, strzałka do prawej kolumny > OK. Sprawdź widoczność serwera. To nie jest promocja Server2 do DC.

## Task 5 — Adding Clients to the Domain
1. Client10: Network Settings > Change adapter options > Ethernet > Properties > IPv4. Ustaw `10.0.0.4/24`, DNS `10.0.0.1` (historycznie alternate `8.8.8.8`).
2. This PC > Properties > Change settings > Change > nazwa `Client10`, Domain `cyber.local`.
3. Uwierzytelnij `cyber\administrator`; po komunikacie Welcome restart.
4. Client7: Network and Sharing Center > Change adapter settings > Local Area Connection > IPv4 `10.0.0.3/24`, DNS `10.0.0.1` (historycznie alternate `8.8.8.8`).
5. Start > Computer > Properties > Change Settings > Change > Domain `cyber.local`. Podaj uprawnione konto; Welcome > OK > Close > Restart Now.
6. Switch User > Other User > `Cyber\Administrator`.

## Weryfikacja
ADUC > Computers – obiekty klientów i serwera członkowskiego; Server Manager > AD DS; DNS Manager > cyber.local. Dodatkowe polecenia diagnostyczne:
```cmd
ipconfig /all
nslookup server1.cyber.local
whoami
```
Nie używaj publicznego DNS jako alternatywnego DNS domenowego. DSRM i Administrator to różne hasła/role.

## Powiązane zagadnienia

- [Windows Server & Enterprise Creation](../02-windows-server/index.md)
- [Rejestr poleceń](../reference/original-commands.md)
- [Indeks laboratoriów](index.md)
