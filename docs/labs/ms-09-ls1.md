# MS-09-LS1 — BitLocker

## Cel
Wdrożenie BitLocker w labie bez TPM, recovery key, test restartu. Server1 oraz Client10.

## Task 1 — BitLocker Role Installation
1. Server Manager > Manage > Add Roles and Features.
2. Before You Begin > Next.
3. Role-based or feature-based installation.
4. Server1.cyber.local z puli.
5. Features > BitLocker Drive Encryption > Add Features (wymagane składniki).
6. Next > Install; restart, jeśli wymagany.

## Task 2 — Authentication Without TPM
1. GPMC > Group Policy Objects > New.
2. Nazwa `TPM` > OK.
3. Edit > Computer Configuration > Policies > Administrative Templates > Windows Components > BitLocker Drive Encryption.
4. Operating System Drives.
5. Require additional authentication at startup.
6. Enabled, Allow BitLocker without a compatible TPM (password/startup key), zatwierdź.
7. cyber.local > Link an Existing GPO > TPM. Odśwież politykę na kliencie.

## Task 3 — BitLocker Activation
1. Client10 > Start > Manage BitLocker.
2. Turn on BitLocker dla C:.
3. Enter a password.
4. Wprowadź hasło i potwierdź.
5. Back up recovery key. W przykładzie druk do PDF, lokalny katalog `C:\Keys`, plik `Recovery_Key.pdf`. Nie kopiuję wartości klucza ze zrzutu; jest sekretem odzyskiwania. Bezpieczna praktyka: zapisać go poza szyfrowanym woluminem i zabezpieczyć.
6. Otwórz PDF i sprawdź identyfikator/klucz; zarchiwizuj bezpiecznie poza VM.
7. Encrypt used disk space only > Next.
8. New encryption mode > Next.
9. Run BitLocker system check > Continue.
10. Restart.
11. Przy rozruchu wprowadź hasło; po logowaniu zweryfikuj status i zakończenie szyfrowania. W labie można potem wyłączyć BitLocker, aby wykonać następne ćwiczenia.

## Uzupełnienie
`manage-bde -status` pokazuje stan. Sam ekran hasła przy boot nie dowodzi pełnego zakończenia szyfrowania. Wybór używanego miejsca nadaje się dla świeżego dysku, nie zawsze dla wcześniej używanego.

## Powiązane zagadnienia

- [Microsoft Endpoint Security](../09-endpoint-security/index.md)
- [Rejestr poleceń](../reference/original-commands.md)
- [Indeks laboratoriów](index.md)
