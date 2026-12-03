# MS-02-LS1 — Windows Server Installation

## Cel, wymagania
60–90 min, VirtualBox, Server 2016 GUI i Non-GUI, Windows 10 i Windows 7. Osobne pliki SIP dla instalacji nie zostały dostarczone; nie rekonstruuję ich jako oryginału.

## Task 1 — Install VirtualBox on Host System
Zainstaluj VirtualBox na hoście zgodnie z SIP; jeżeli jest zainstalowany, przejdź dalej.

## Task 2 — Install Windows 2016 in a Virtual Machine (VM) Guest
1. Utwórz `Server1` z Windows Server 2016 Desktop Experience (GUI).
2. Utwórz `Server2` z Windows Server 2016 bez GUI (Server Core).
3. W Manager > Settings > Network ustaw Internal Network dla obu VM.
4. Uruchom VM i zaloguj się.

## Task 3 — Configuring the Windows 2016 Server1
1. Server Manager > Local Server.
2. Computer name > Change > `Server1` > OK > restart.
3. IPv4 address assigned by DHCP > Ethernet > Properties > IPv4 > statyczne `10.0.0.1`, maska `255.255.255.0`.
4. Oryginalny lab przewiduje tymczasowe wyłączenie zapory public/private w izolowanej sieci. W środowisku rzeczywistym pozostaw zaporę aktywną i dopuść tylko wymagane usługi.
5. Zweryfikuj Local Server Properties.

## Task 4 — Configuring the Windows 2016 Server2 Non-GUI
1. W Server Core uruchom `sconfig`.
2. Opcja 2, Computer Name; wpisz `Server2`.
3. Odłóż restart do zakończenia konfiguracji.
4. Opcja 8 Network Settings.
5. Wybierz adapter nr 1.
6. Wybierz S (Static IP): `10.0.0.2`, maska `255.255.255.0`; gateway pusty.
7. Opcja 2 DNS: preferowany `10.0.0.1`, alternatywny historyczny `8.8.8.8`; 4 powrót do menu głównego. Uwaga: drugi DNS klienta domenowego powinien również obsługiwać AD.
8. Opcja 15 – powrót do command line; oryginalnie lab przewiduje czasowe wyłączenie zapory. Restart:
```cmd
Shutdown /r /t 30
```
9. Po restarcie sprawdź `sconfig`.
10. Test:
```cmd
ping 10.0.0.1
```

## Task 5 — Install Windows 10 VM on Host System
Zainstaluj Client10 zgodnie z SIP, ustaw Internal Network. IP `10.0.0.4/24`.

## Task 6 — Install Windows 7 VM on Host System
Zainstaluj Client7 zgodnie z SIP, ustaw Internal Network. IP `10.0.0.3/24`.

## Oczekiwany stan
Dwie VM serwerowe, dwie klienckie, wspólna izolowana sieć i brak kolizji adresów. Nie są jeszcze domeną.

## Powiązane zagadnienia

- [Windows Server & Enterprise Creation](../02-windows-server/index.md)
- [Rejestr poleceń](../reference/original-commands.md)
- [Indeks laboratoriów](index.md)
