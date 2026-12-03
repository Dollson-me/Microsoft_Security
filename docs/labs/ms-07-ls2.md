# MS-07-LS2 — PowerShell for Active Directory

## Cel
Tworzenie i modyfikacja obiektów AD z PowerShell, import CSV i bulk action. Server1, ActiveDirectory module. Dodatkowe pliki Create-Users.ps1 i Userlist.csv nie są oddzielnie dostępne; w dokumentacji zachowane są znane kroki i przykład Riseup, nie pełny niezweryfikowany skrypt z obrazu.

## Task 1 — Manage Active Directory with PS
1. Utwórz OU IT.
2. Utwórz użytkownika Josep w IT.
3. Ustaw hasło (jeśli pyta o dotychczasowe, w nowym koncie puste; reset wymaga uprawnień).
4. Włącz konto.
5. Utwórz IT-GRP (Global, Security, OU IT).
6. Dodaj Josep do grupy, zweryfikuj.
```powershell
New-ADOrganizationalUnit IT
New-ADUser -Name Josep -SamAccountName Josep -path "OU=IT, DC=cyber, DC=local"
Set-ADAccountPassword Josep
Enable-ADAccount Josep
New-ADGroup "IT-GRP" -path "ou=IT, dc=Cyber, dc=local" -GroupScope Global -GroupCategory Security
Add-ADGroupMember "IT-GRP" -Members Josep
```
Jeśli ścieżka DN ze spacjami sprawia problem, użyj `OU=IT,DC=cyber,DC=local`. Weryfikacja dodatkowa: `Get-ADGroupMember IT-GRP`.

## Task 2 — PowerShell Scripting
1. Zainstaluj Guest Additions (SIP) i udostępnij pliki do Server1.
2. Przenieś Create-Users.ps1 i Userlist.csv do `C:\`.
3. Włącz rozszerzenia plików w zakładce View.
4. Otwórz Create-Users.ps1 w ISE, sprawdź ścieżkę `C:\Userlist.csv`, kolumny i parametry.
5. Edytuj CSV w Excelu lub Notepad; dopisz pięciu użytkowników do listy, unikalne Firstname/SamAccountName.
6. F5 / Play w ISE (prawidłowa ścieżka pliku, moduł AD, prawa).
7. ADUC – zweryfikuj utworzone konta.

Osobne warianty importu CSV z zajęć znajdują się w [rejestrze](../reference/original-commands.md), nie są utożsamiane z plikiem Create-Users.ps1.

## Task 3 — Manage a User Account via the Bulk Action Method
1. Utwórz Test1 i Test2 bez Department.
```powershell
New-ADUser -Name Test1 -SamAccountName Test1 -path "OU=IT, DC=Cyber, DC=local"
New-ADUser -Name Test2 -SamAccountName Test2 -path "OU=IT, DC=Cyber, DC=local"
```
2. Pokaż wszystkich z IT:
```powershell
Get-ADUser -Filter * -SearchBase "OU=IT, DC=Cyber, DC=local" -SearchScope subtree
```
3. Pokaż konta z Department IT (Test1/Test2 nie pojawiają się, bo nie mają atrybutu).
4. Ustaw Department dla pustego atrybutu w IT OU:
```powershell
Get-ADUser -Filter {department -notlike "*"} -SearchBase "ou=IT, dc=Cyber,dc=local" | Set-ADUser -Department "IT"
```
5. Powtórz filtr z kroku 3; oczekiwane nowe konta. Dodatkowy przykład weryfikacji:
```powershell
Get-ADUser -Filter {department -eq 'IT'} -Properties Department
```

## Powiązane zagadnienia

- [PowerShell](../07-powershell/index.md)
- [Rejestr poleceń](../reference/original-commands.md)
- [Indeks laboratoriów](index.md)
