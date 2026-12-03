# MS-01-LS2 — User & Group Management

## Cel i środowisko
Windows 10 w VirtualBox, podstawy CMD. 20–35 minut. Utworzenie użytkowników i grup przez GUI oraz CMD.

## Task 1 — Add Users and Groups via GUI
1. Wyszukaj Computer Management.
2. Rozwiń Local Users and Groups.
3. Users > New User...
4. Utwórz `John` (John Doe), z hasłem laboratoryjnym `Pa$$w0rd` (sprawdź wymogi polityki), zatwierdź Create.
5. Zweryfikuj konto na liście Users.
6. Groups > New Group; nazwa `TEST` > Create.
7. Otwórz właściwości TEST > Add...
8. Wpisz John > Check Names > OK.
9. Apply > OK. W Members musi być John.

## Task 2 — Add Users and Groups via CMD
1. Wyszukaj CMD.
2. Run as administrator.
3. Utwórz użytkownika `bob`.
4. Utwórz grupę `group1`.
5. Dodaj bob do group1.
6. Sprawdź listę członków grupy.
```cmd
net user bob Pa$$w0rd /add
net localgroup group1 /add
net localgroup group1 bob /add
net localgroup group1
```
Wynik: `The command completed successfully.` W sekcji Members grupy group1 znajduje się bob. Hasło jest przykładem ćwiczeniowym, nie produkcyjnym. Jeśli Access is denied, sprawdź podniesienie uprawnień; jeśli obiekt już istnieje, nie twórz duplikatu.

## Powiązane zagadnienia

- [Introduction to Windows Client](../01-windows-client/index.md)
- [Rejestr poleceń](../reference/original-commands.md)
- [Indeks laboratoriów](index.md)
