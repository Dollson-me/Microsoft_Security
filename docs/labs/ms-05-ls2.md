# MS-05-LS2 — Restricted Groups & Logon Script GPO Configuration

## Cel
Udział sieciowy, skrypt logowania i członkostwo lokalne. Server1, Sales OU, Client7, Client10, Salesperson1. Plik Welcome.bat z Extra Files nie został oddzielnie załączony.

## Task 1 — Folder Sharing
1. Na Server1 zaloguj się i otwórz File Explorer.
2. This PC > C:.
3. Utwórz folder `Share`.
4. Prawy klik > Give access to / Specific people.
5. Everyone > Add.
6. Nadaj dostęp wymagany do ćwiczenia i Share.
7. Sprawdź UNC `\\SERVER1\Share` > Done.

## Task 2 — Logon Script GPO Configuration
1. W Sales OU utwórz GPO `Logon`.
2. Edit > User Configuration > Policies > Windows Settings > Scripts (Logon/Logoff).
3. Logon > Properties > Show Files.
4. Skopiuj `Welcome.bat` do folderu skryptów GPO.
5. Add > Browse > wybierz Welcome.bat. Skrypt mapuje udział Server1 na dysk O:.
6. Apply > OK.
7. Zaloguj się jako Salesperson1 na Windows 7; odśwież politykę.
8. Restart i ponowne logowanie; This PC/Computer – nowa lokalizacja O:.

**Przykład uzupełniający (nie potwierdzony dosłowny kod Welcome.bat):**
```cmd
net use O: \\SERVER1\Share
```

## Task 3 — Restricted Groups
1. ADUC > Computers > CLIENT10 > Move > Sales.
2. GPMC > Sales > nowy GPO `Local Admin` > Edit.
3. Computer Configuration > Policies > Windows Settings > Security Settings > Restricted Groups > Add Group > Administrators.
4. Members of this group > Add > Browse.
5. Wpisz Salesperson > Check Names > wybierz Salesperson1.
6. Dodaj Domain Admins, zachowując istniejący wymagany dostęp administracyjny. Apply/OK.
7. Odśwież politykę na Client10, zaloguj się ponownie.
8. Computer Management > Local Users and Groups > Groups > Administrators > Properties.
9. Oczekiwani członkowie: Salesperson1 i Domain Admins.

## Uwagi bezpieczeństwa
Oryginalny cel to nauczenie zarządzania członkostwem. Members może zastąpić istniejący skład lokalnej grupy; testuj na VM i zachowaj dostęp awaryjny. Nie nadaje się uprawnień lokalnego admina wszystkim pracownikom.

## Powiązane zagadnienia

- [Group Policy](../05-group-policy/index.md)
- [Rejestr poleceń](../reference/original-commands.md)
- [Indeks laboratoriów](index.md)
