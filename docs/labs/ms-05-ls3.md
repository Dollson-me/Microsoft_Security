# MS-05-LS3 — Set up Group Policy for Chrome Browser

## Cel i wymagania
Import zewnętrznych szablonów, konfiguracja Chrome i weryfikacja zasad. Client10, Server1, Salesperson1, `ChromeSetup.exe`, `policy_templates.zip`.

## Task 1 — Adding a Network Adapter
1. VirtualBox Manager > Windows 10 VM > Settings.
2. Network > Adapter 2.
3. Enable Network Adapter > NAT > OK (pierwszy pozostaje Internal Network).

## Task 2 — GPO: Disable Windows Updates
1. Otwórz GPMC.
2. Domena > Default Domain Policy > Edit.
3. Computer Configuration > Policies > Administrative Templates > Windows Components > Windows Update > Configure Automatic Updates.
4. W historycznym ćwiczeniu wybrano Disabled. To ryzykowna konfiguracja szkoleniowa; nie stosuj jej w produkcji i po teście przywróć ustawienia aktualizacji.

## Task 3 — Download Google Chrome
1. Zaloguj Client10 jako Salesperson1. VirtualBox > Devices > Drag and Drop > Bidirectional.
2. Przeciągnij ChromeSetup.exe z hosta na pulpit, uruchom, potwierdź instalację przez uprawnione konto.
3. Sprawdź otwarcie Chrome.

## Task 4 — Set up Google Chrome Browser Policies
1. Przenieś `policy_templates.zip` do udziału, na Server1 skopiuj na pulpit > Extract All.
2. Pozostaw domyślną ścieżkę > Extract.
3. GPMC > cyber.local > utwórz i linkuj GPO `Chrome Settings`.
4. Edit > User Configuration > Policies > Administrative Templates > Add/Remove Templates.
5. Dodaj `chrome.adm` z windows\adm\en-US; OK/Close. Historyczny import ADM, nowszy ADMX/ADML instaluje się do PolicyDefinitions.
6. User Configuration > Policies > Administrative Templates > Classic Administrative Templates (ADM) > Google > Google Chrome.
7. Otwórz Incognito mode availability.
8. Enabled > Incognito mode disabled.
9. Allow download restrictions > Block all downloads.
10. Skonfiguruj listę blokowanych URL: `https://www.netflix.com`.

## Task 5 — Verify Settings on the Client Computer
1. Client10, Salesperson1.
2. Win+R > `gpupdate /force`.
3. Chrome > `chrome://policy`; Reload policies i zweryfikuj wartości.
4. Wejdź na Netflix – oczekiwane zablokowanie.
5. Wejdź na stronę pobierania VirtualBox i spróbuj pobrać plik – pobranie nie powinno się rozpocząć.
6. Menu (trzy kropki) – brak Incognito.

## Uwagi
Reguły dotyczą zakresu użytkowników/komputerów, nie przeglądarki na innych hostach. Po pobraniu plików odłącz NAT jeśli nie jest potrzebny, przywróć aktualizacje. Szablony i nazwy reguł zależą od wersji Chrome.

## Powiązane zagadnienia

- [Group Policy](../05-group-policy/index.md)
- [Rejestr poleceń](../reference/original-commands.md)
- [Indeks laboratoriów](index.md)
