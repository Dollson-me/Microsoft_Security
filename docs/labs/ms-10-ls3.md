# MS-10-LS3 — Handling Local Security Policies

## Cel
Odmowa lokalnego logowania, zmiana nazwy administratora, ukrycie ostatniej nazwy logowania.

## Task 1 — Prevent Local Login
1. ADUC > Users > New User `Technician`, hasło testowe `Pa$$w0rd`.
2. cyber.local > New OU `Local Security Policies`.
3. Computers > Client10 > Move.
4. Wybierz Local Security Policies > OK.
5. GPMC > Group Policy Objects > New.
6. `Deny Local Login` > OK.
7. Edit.
8. Computer Configuration > Policies > Windows Settings > Security Settings > Local Policies > User Rights Assignment.
9. Deny log on locally > Define > Add User or Group > Technician > OK.
10. OU Local Security Policies > Link an Existing GPO > Deny Local Login.
11. Client10 jako administrator > `gpupdate /force`.
12. Wyloguj i spróbuj zalogować Technician. Oczekiwana odmowa lokalnego logowania.

## Task 2 — Rename the Administrator
1. Client10: `administrator@cyber.local`.
2. Wyszukaj Edit local users and groups.
3. Users > Administrator (konto lokalne).
4. Server1 GPMC > New GPO `Rename Admin`.
5. Edit > Computer Configuration > Policies > Windows Settings > Security Settings > Local Policies > Security Options.
6. Accounts: Rename administrator account.
7. Ustaw `Generic User` > OK.
8. Link do Local Security Policies.
9. Client10 `gpupdate /force`.
10. Odśwież Local Users and Groups; konto lokalne powinno mieć nową nazwę. SID pozostaje.

## Task 3 — Disabling Account Display
1. Client10 > Sign out; zanotuj wyświetlaną ostatnią nazwę użytkownika.
2. Server1 GPMC > New GPO `Disable Last Login Display`.
3. Edit > Computer Configuration > Policies > Windows Settings > Security Settings > Local Policies > Security Options.
4. Interactive logon: Do not display last username.
5. Enabled > Apply > OK.
6. Link do Local Security Policies.
7. Client10 `gpupdate /force`.
8. Sign out; ostatnia nazwa nie powinna być wyświetlana.

## Uwagi
Nie blokuj kont awaryjnych. Zmiana nazwy nie zastępuje unikalnych haseł i najmniejszych uprawnień. GPO komputerowe stosuje się do OU z obiektem komputera.

## Powiązane zagadnienia

- [Security Policies & Authentication](../10-security-policies-authentication/index.md)
- [Rejestr poleceń](../reference/original-commands.md)
- [Indeks laboratoriów](index.md)
