# MS-01-LS3 — RDP

## Cel i środowisko
45–60 min. Dwie VM Windows 7 i Windows 10; ISO Windows 7 oraz instrukcja SIP (oddzielnej instrukcji SIP nie dostarczono). Połączenie RDP z kontem uprawnionym do administracji.

## Task 1 — Create a Windows 7 Virtual Machine
Zainstaluj Windows 7 według SIP. Wariant Riseup: 4096 MB RAM, VDI dynamiczny, 32 GB, ISO w Storage. System historyczny, izoluj od Internetu.

## Task 2 — Environment Configuration
1. W VirtualBox wybierz kolejno obie VM > Settings > Network.
2. Attached to: Internal Network, ta sama nazwa (intnet).
3. Windows 7: Control Panel > System and Security > System > Change settings > Change > `Client7`; restart. Network and Sharing Center > Change adapter settings > Local Area Connection Properties > IPv4: `10.0.0.3`, maska `255.255.255.0`.
4. Windows 10: analogicznie nazwa `Client10`, IP `10.0.0.4`, maska `255.255.255.0`; restart. W instrukcji ćwiczeniowej firewall został tymczasowo wyłączony na obu maszynach. Bezpieczniejsza konfiguracja: pozostawić włączony i dopuścić wymagane reguły wyłącznie w izolowanym segmencie.
5. Sprawdź łączność z Win10 do Win7:
```cmd
ping 10.0.0.3
```

## Task 3 — Enable Remote Connection
Na Client7 otwórz System > Remote settings; wybierz dopuszczenie Remote Desktop. Oryginalny wariant używa zgodności ze starszymi klientami RDP; w normalnym środowisku wymagaj NLA. Konto musi mieć prawo do zdalnego logowania.

## Task 4 — Establish Remote Connection
Na Client10 uruchom Remote Desktop Connection (`mstsc`), podaj adres `10.0.0.3`, wybierz Connect, wpisz konto Client7 i hasło; zweryfikuj tożsamość hosta przy komunikacie certyfikatu. Utwórz plik na zdalnym pulpicie.

## Task 5 — Safe Disconnection
Start > Log off / Disconnect (w ćwiczeniu wybierane jest Disconnect). Zaloguj się lokalnie na Client7 tym samym kontem i sprawdź obecność pliku. Uwaga: Disconnect pozostawia sesję; Sign out ją zamyka. Po ćwiczeniu usuń niepotrzebny dostęp i przywróć ustawienia ochrony.

## Powiązane zagadnienia

- [Introduction to Windows Client](../01-windows-client/index.md)
- [Rejestr poleceń](../reference/original-commands.md)
- [Indeks laboratoriów](index.md)
