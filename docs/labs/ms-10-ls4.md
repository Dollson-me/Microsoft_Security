# MS-10-LS4 — Audit Policies

## Cel
Audyt dostępu do obiektów i logowań domenowych. Server1, Client10, Salesperson1.

## Task 1 — Auditing Policy Configuration
1. Server1 jako domain admin > GPMC > Group Policy Objects > New `Audit Policy` > OK.
2. Zweryfikuj utworzenie GPO.
3. Edit.
4. Computer Configuration > Policies > Windows Settings > Security Settings > Local Policies > Audit Policy.
5. Audit object access.
6. Define policy, Success i Failure > Apply > OK.
7. Zweryfikuj zmianę.
8. Link do odpowiedniego kontenera obejmującego Server1 (w labie domenę); odśwież polityki.

## Task 2 — Creating an Audited Directory
1. Na Server1 C: utwórz `Audited`.
2. Properties > Sharing > Advanced Sharing.
3. Share this folder > Permissions.
4. Add `Salesperson1` > Change + Read > Apply > OK.
5. Security > Advanced.
6. Auditing > Add > Select a principal > `Domain Users` > Check Names > OK.
7. Wpis audytowy typu All (Success and Failure), zastosowanie This folder, subfolders and files, read/write/execute zgodnie z ćwiczeniem.
8. Apply > OK.
9. Zaloguj Client10 jako Salesperson1, otwórz `\\Server1\Audited`, utwórz plik tekstowy i otwórz go.
10. Server1 > Event Viewer > Windows Logs > Security > Filter Current Log > Event ID `4663`. Odczytaj użytkownika, nazwę obiektu i prawa operacji.

## Task 3 — Auditing Domain Logons
1. Audit Policy > Edit > Computer Configuration > Policies > Windows Settings > Security Settings > Local Policies > Audit Policy > Audit account logon events; Success i Failure.
2. Server1 CMD:
```cmd
gpupdate /force
```
3. W kontrolowanym labie spróbuj logowania z błędnym hasłem własnego konta testowego, a następnie poprawnym.
4. Po udanym logowaniu odszukaj zapis nieudanej próby.
5. Odszukaj zapis udanego logowania. Zdarzenia 4624/4625 są logon events na hoście przyjmującym logowanie; account logon events na DC mogą mieć inne ID (Kerberos 4768/4771, NTLM 4776). Upewnij się, że odpowiednie podkategorie są włączone.

## Oczekiwany wynik i troubleshooting
Audyt polityki + SACL tworzy logi przy operacjach. Sprawdź czas, host, user i Object Name zamiast opierać się jedynie na ID. `Get-WinEvent -LogName Security | Where-Object {$_.Id -eq 4624}` oraz analogicznie 4625. W przypadku braku wpisów sprawdź `auditpol /get /category:*` (dodatkowy przykład), wynikową GPO oraz SACL.

## Powiązane zagadnienia

- [Security Policies & Authentication](../10-security-policies-authentication/index.md)
- [Rejestr poleceń](../reference/original-commands.md)
- [Indeks laboratoriów](index.md)
