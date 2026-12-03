# MS-05-LS1 — Basic GPO Configuration

## Cel
Zastosowanie polityk użytkowników i weryfikacja na kliencie, istniejące Sales OU i Salesperson1.

## Task 1 — Create Organizational Units & Group Policy Objects
1. Server Manager > Tools > Group Policy Management.
2. Forest cyber.local > Domains > cyber.local > Sales > Create a GPO in this domain, and Link it here... > `Disable Control Panel`.
3. Prawy klik GPO > Edit.
4. User Configuration > Policies > Administrative Templates > Control Panel > Prohibit access to Control Panel and PC settings > Edit.
5. Enabled > Apply > OK.
6. W Sales utwórz i linkuj `Disable CMD` > Edit.
7. User Configuration > Policies > Administrative Templates > System > Prevent access to the command prompt.
8. Enabled > Apply > OK.
9. W Sales utwórz `Disable Registry Editor` > Edit.
10. User Configuration > Policies > Administrative Templates > System > Prevent access to registry editing tools.
11. Enabled > Apply > OK.
12. Prawy klik na domenie cyber.local (nie Sales) > Create a GPO in this domain, and Link it here...
13. Nazwa `Disable Recycle Bin` > Edit.
14. User Configuration > Policies > Administrative Templates > Desktop > Remove Recycle Bin icon from desktop.
15. Enabled > Apply > OK; może wymagać ponownego logowania.

## Task 2 — Verify GPO Configuration
1. Zaloguj Client jako Salesperson1; nowy profil pobierze zasady.
2. Sprawdź brak ikony Recycle Bin.
3. Spróbuj otworzyć CMD i Registry Editor; powinny być ograniczone.
4. Spróbuj otworzyć Control Panel – oczekiwany komunikat ograniczenia.

## Troubleshooting
Z konta administracyjnego sprawdź `gpupdate /force` i `gpresult /r` lub Group Policy Results. W kolejnych labach CMD trzeba ponownie udostępnić do celów ćwiczenia. Ukrycie kosza nie usuwa danych i nie blokuje wszystkich dróg dostępu.

## Powiązane zagadnienia

- [Group Policy](../05-group-policy/index.md)
- [Rejestr poleceń](../reference/original-commands.md)
- [Indeks laboratoriów](index.md)
