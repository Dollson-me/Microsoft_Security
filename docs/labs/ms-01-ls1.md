# MS-01-LS1 — Installing Windows 10

## Cel, środowisko i wymagania
Instalacja Windows 10 jako gościa w VirtualBox. Czas 30–60 minut. Wymagana podstawowa znajomość VirtualBox, ISO Windows 10. Używaj licencjonowanego obrazu / legalnej wersji ewaluacyjnej, izolowanego labu.

## Task 1 — Configure Virtual Machine
1. Otwórz VirtualBox.
2. Kliknij New.
3. Nazwij VM `Client1`; Type Microsoft Windows, Version Windows 10 (64-bit). Na ilustracji występuje także nazwa Windows 10 VM.
4. Przydziel 4 GB RAM (można tymczasowo zwiększyć na instalację).
5. Create a virtual hard disk now > Create.
6. VDI > Dynamically allocated.
7. Przydziel 40 GB > Create.

## Task 2 — Install Windows 10
1. Uruchom maszynę dwuklikiem.
2. Wybierz ISO Windows 10 > Start.
3. Pozostaw domyślne ustawienia języka i czasu > Next.
4. Install now.
5. Pomiń wpisywanie klucza produktu podczas instalacji (aktywacja zgodnie z licencją).
6. Wybierz Windows 10 Pro > Next.
7. Zaakceptuj warunki licencji > Next.
8. Custom: Install Windows only (advanced).
9. Na ekranie wyboru dysku kliknij Next bez zmian (pusty wirtualny dysk).
10. Poczekaj na instalację i automatyczny restart.

## Task 3 — Post Installation Configuration
1. Ekran klucza > Do this later.
2. Use Express settings (historyczny kreator; współczesne wersje różnią się).
3. Who owns this PC? > I own it > Next.
4. Pomiń logowanie kontem Microsoft.
5. Utwórz konto lokalne, nazwę i hasło > Next.
6. Zaloguj się do nowego konta.

## Wynik i troubleshooting
Pulpit Windows 10 po instalacji, konto lokalne działa. Weryfikuj edycję i przydzielony dysk. Dodatkowy wariant zajęciowy: 50 GB zamiast 40, offline account > Limited experience, pytania odzyskiwania. Jeśli No bootable medium found, Devices > Optical Drives > Choose/select disk image, wskaż ISO, uruchom ponownie. Zainstaluj Guest Additions z Devices > Insert Guest Additions CD image, restart, sprawdź automatyczne skalowanie. Przygotuj snapshot.

## Powiązane zagadnienia

- [Introduction to Windows Client](../01-windows-client/index.md)
- [Rejestr poleceń](../reference/original-commands.md)
- [Indeks laboratoriów](index.md)
