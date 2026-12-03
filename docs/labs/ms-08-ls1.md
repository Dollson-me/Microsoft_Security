# MS-08-LS1 — Shares & Permissions

## Cel
Współdzielenie folderów, share/NTFS, testy uprawnień i ukryty udział. Server1, Client7, Salesperson1, worker1. Konta testowe i GPO CMD.

## Task 1 — Create a New Shared Resource
1. Na DC C: utwórz `Resource`.
2. Podfoldery `Sales`, `Workers`, pliki tekstowe `ForSalesPersonnel` i `ForWorkersPersonnel` odpowiednio.
3. Resource > Properties > Sharing > Advanced Sharing > Share this folder > Permissions: Everyone Full Control (konfiguracja ćwiczeniowa do demonstracji NTFS).
4. Klient jako salesperson1, Win+R > `\\server1`, Resource; sprawdź Sales i Workers.
5. Na Client7 mapuj udział jako dysk S: persistent. Jeżeli w MS-05-LS1 wyłączono CMD, przywróć dostęp na potrzeby labu.
```cmd
net use S: \\server1\Resource /persistent:yes
```
Oczekiwany zmapowany dysk w This PC.

## Task 2 — Grant Permission Levels
1. Na DC Resource > Properties > Security > Advanced > Disable inheritance. Skonfiguruj ACL, tak aby salesperson1 miał Modify (ćwiczeniowo). Usuń niepotrzebne odziedziczone prawa; zachowaj SYSTEM/administrację do odzyskiwania.
2. Wybierz principal Salesperson1, typ Allow, prawa Modify; potwierdź i zweryfikuj efektywny dostęp.
3. Na kliencie zweryfikuj, że użytkownik ma prawo modyfikacji plików w zamierzonym zakresie.
4. Na DC skonfiguruj Workers, tak aby worker1 miał dostęp; w Advanced Security Settings rozłącz dziedziczenie i przypisz właściwego użytkownika (sprawdź pozostałe wpisy).
5. Zweryfikuj, że salesperson1 nie powinien uzyskiwać dostępu do Workers po odebraniu praw.
6. Wyloguj klienta, zaloguj worker1.
7. Otwórz `\\server1\Resource`; sprawdź dostęp do Workers.
8. Przetestuj tworzenie folderu/pliku i odmowę dostępu do zasobów niedozwolonych. Zmieniaj prawa w ACL Workers i powtórz test na worker1; odnotuj, które operacje są dozwolone.

**Ograniczenie:** dokładne kombinacje pojedynczych checkboxów ACL i wyników z części ekranów Task 2 nie zostały zweryfikowane; nie przedstawiam powyższego jako dosłownego kompletnego rozwiązania wszystkich kroków.

## Task 3 — Create a Hidden Folder
1. Na DC utwórz udział `You_can't_see_me` z końcowym `$` w nazwie udziału; Everyone Full Control w share permissions, nie zmieniaj NTFS w tym kroku.
2. Otwórz `\\server1` z klienta i sprawdź, że udział nie jest widoczny na liście.
3. Użyj pełnej ścieżki UNC z `$`; dostęp zależy od ACL. Ukrycie nie oznacza zabezpieczenia.

## Powiązane zagadnienia

- [Shares & Permissions](../08-shares-permissions/index.md)
- [Rejestr poleceń](../reference/original-commands.md)
- [Indeks laboratoriów](index.md)
