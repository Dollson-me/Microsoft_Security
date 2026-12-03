# MS-04-LS1 — Creating & Managing AD Objects

## Cel
Tworzenie OU, użytkowników, grupy i szablonu. Server1 (DC), ADUC.

## Task 1 — Creating an OU
1. Server Manager > Tools > Active Directory Users and Computers.
2. cyber.local > New > Organizational Unit.
3. Name `Sales` > OK.
4. Prawy klik Sales > New > User.
5. Wprowadź logon name `Salesperson1`, uzupełnij dane > Next.
6. Hasło laboratoryjne `Pa$$w0rd`; odznacz User must change password at next logon > Next.
7. Finish.
8. Powtórz dla Salesperson2 i Salesperson3, zweryfikuj trzy konta.
9. Sales OU > New > Group.
10. `Sales-GRP` (security, global).
11. Properties grupy.
12. Members > Add.
13. Wpisz Sales > Check Names.
14. W oknie Multiple Names Found wybierz trzy konta > OK.
15. Zweryfikuj listę.
16. Apply > OK.

## Task 2 — Creating Users from a Template
1. Utwórz `Sales-Template` w OU Sales.
2. Properties > Organization.
3. Department `Sales`, Company `cyber.local`.
4. Account > Logon Hours > Sunday > Logon Denied > OK.
5. Member Of > Add > Sales-GRP > Check Names > OK.
6. Apply > OK.
7. Prawy klik Sales-Template > Copy; nowe konto `Salesperson4`, hasło laboratoryjne, Finish.
8. Properties Salesperson4: sprawdź Organization, Account/Logon Hours, Member Of. Oczekiwane odziedziczenie atrybutów szablonu i grupy.

## Uwagi
Szablon powinien być wyłączony w rzeczywistej domenie. Skopiowany użytkownik ma nowy SID; hasło nie jest kopiowane. Denied logon hours nie kończy koniecznie istniejącej sesji.

## Powiązane zagadnienia

- [Active Directory](../04-active-directory/index.md)
- [Rejestr poleceń](../reference/original-commands.md)
- [Indeks laboratoriów](index.md)
