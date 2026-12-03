# MS-09-LS2 — AppLocker

## Cel
Application Identity, audit-only, reguły hash Allow/Deny. Server1, Client7/Client10, pliki `Cyber.bat`, `VIRUS.bat` z Extra Files (nie załączono osobno).

## Task 1 — Application Identity Configuration
1. ADUC > cyber.local > New OU `Client Computers`.
2. Przenieś wskazane obiekty klientów (w instrukcji Client7, na ilustracji również Client10) z Computers do OU.
3. GPMC > Group Policy Objects > New `AppLocker`.
4. Edit.
5. Computer Configuration > Policies > Windows Settings > Security Settings > System Services.
6. Application Identity > Define this policy setting > Automatic > OK.

## Task 2 — Rule Auditing Configuration
1. Ten sam GPO > Computer Configuration > Policies > Windows Settings > Security Settings > Application Control Policies > AppLocker.
2. Prawy klik kolekcji > Create Default Rules dla dostępnych kolekcji.
3. AppLocker > Configure rule enforcement.
4. Ustaw tryb Audit only dla wskazanej kolekcji skryptów (sprawdź checkbox Configured i tryb).
5. Client Computers OU > Link an Existing GPO > AppLocker.
6. Odśwież GPO (`gpupdate /force`) i w razie potrzeby restart.
7. Na kliencie wyszukaj Services.
8. Zweryfikuj, czy Application Identity działa.
9. W VirtualBox Devices > Drag and Drop > Bidirectional; skopiuj pliki ćwiczeniowe na pulpit.
10. Uruchom Cyber.bat; obserwuj zachowanie (okno może zamknąć się od razu, nie oznacza blokady).
11. Event Viewer.
12. Applications and Services Logs > Microsoft > Windows > AppLocker (MSI and Script); odczytaj zdarzenia. W audit-only reguły nie powinny blokować wykonania.

## Task 3 — Custom Rule Enforcement
1. GPMC > AppLocker > Script Rules > Create New Rule.
2. Before You Begin > Next > Permissions: Deny, Everyone.
3. Condition File hash > Next.
4. Browse Files > Desktop > `VIRUS.bat` (filtr plików .bat), Create.
5. Druga reguła Allow, File hash dla `Cyber.bat` > Create.
6. Configure rule enforcement > Script Rules: Enforce rules.
7. Client > `gpupdate /force`.
8. Uruchom oba pliki. Oczekiwany wynik: Cyber.bat dozwolony, VIRUS.bat zablokowany; sprawdź zdarzenia AppLocker.

## Uwagi
Nie zakładaj, że nazwa VIRUS.bat oznacza malware; treść plików nie jest potwierdzona. Nie uruchamiaj niezweryfikowanych skryptów poza izolowaną VM. Hash zmienia się przy modyfikacji pliku. AppLocker wymaga obsługiwanej edycji/wersji systemu.

## Powiązane zagadnienia

- [Microsoft Endpoint Security](../09-endpoint-security/index.md)
- [Rejestr poleceń](../reference/original-commands.md)
- [Indeks laboratoriów](index.md)
