# MS-10-LS2 — User Password Policies

## Cel
Wymuszenie polityki haseł i blokady konta, próby z kontem laboratoryjnym.

## Task 1 — Create and Apply Password Group Policy
1. GPMC > Forest cyber.local > Domains > cyber.local > Default Domain Policy > Edit.
2. Computer Configuration > Policies > Windows Settings > Security Settings > Account Policies > Password Policy.
3. Minimum password length > Define this policy setting > 10.
4. Password must meet complexity requirements > Enabled.
5. Maximum password age > 30 dni.
6. Minimum password age > 0 dni (do testów szybkiej zmiany).
7. Sprawdź pozostałe wartości; odwracalne szyfrowanie haseł nie powinno być włączone.
8. Enforce password history > 3.
9. Account Policies > Account Lockout Policy > Account lockout threshold.
10. Threshold 5 błędnych prób; zaakceptuj sugerowane zależne ustawienia.
11. Account lockout duration > 5 minut; zaakceptuj zgodną zmianę reset counter after.

## Task 2 — Verify Password Policies
1. Client10 – zwykłe konto testowe, `gpupdate /force`.
2. Alt+Ctrl+Del (VirtualBox Input > klawisze) > Change a password.
3. Próba ustawienia `Abc123!` – nie spełnia długości.
4. Oczekiwany komunikat odmowy.
5. Powtórz z `Presto123!` – 10 znaków, złożoność, zmiana powinna przejść o ile historia i pozostałe warunki pozwalają.
6. Wyloguj się z własnego konta testowego, wykonaj pięć błędnych prób, oczekiwana blokada. Nie testuj na koncie produkcyjnym lub awaryjnym.

## Weryfikacja
`Get-ADDefaultDomainPasswordPolicy`; `Get-ADUser` z właściwościami konta; sprawdź Event Viewer i odblokowanie zgodne z polityką. Wartości różnią się od zadania Riseup (8 znaków, 10 historii, 180 dni, 3 próby).

## Powiązane zagadnienia

- [Security Policies & Authentication](../10-security-policies-authentication/index.md)
- [Rejestr poleceń](../reference/original-commands.md)
- [Indeks laboratoriów](index.md)
