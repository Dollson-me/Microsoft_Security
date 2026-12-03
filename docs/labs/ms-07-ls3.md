# MS-07-LS3 — Remote PowerShell Commands

## Cel i środowisko
Zdalne polecenia administracyjne między Server1 i Client10 w własnej domenie cyber.local.

## Lab Task — Remote PowerShell Commands
1. Na Client10 jako administrator w PowerShell:
```powershell
Enable-PSRemoting -force
```
2. Test łączności:
```cmd
ping 10.0.0.1
```
3. `services.msc` > Windows Remote Management > Start; sprawdź listener i reguły ograniczone do labu.
4. Na Server1 jako administrator:
```powershell
Invoke-Command -ComputerName Client10 -Credential Cyber\administrator -ScriptBlock {hostname}
```
5. Utwórz lokalne konto testowe na zdalnej własnej VM:
```powershell
Invoke-Command -ComputerName Client10 -Credential Cyber\administrator -ScriptBlock {net user invoke_user PasswOrd123 /add}
```
6. Weryfikacja:
```powershell
Invoke-Command -ComputerName Client10 -Credential Cyber\administrator -ScriptBlock {net user}
```
7. Rozpocznij sesję interaktywną:
```powershell
Enter-PSSession Client10
```
8. `hostname` – powinien być Client10.
9. Sprawdź kontekst sesji i poświadczenia.
10. `Get-Process` – lista procesów klienta.
11. Utwórz katalog na pulpicie administratora:
```powershell
cd C:\Users\administrator\Desktop
mkdir Test_File
```
12. `dir` – obecność katalogu. Zakończ `Exit-PSSession` (uzupełnienie).

## Troubleshooting
WinRM (domyślnie HTTP 5985 / HTTPS 5986), nazwy DNS i Kerberos, członkostwo i prawa endpointu. Nie konfiguruj TrustedHosts jako * bez potrzeby. Hasło w przykładzie jest testowe; nie umieszczaj rzeczywistych sekretów w poleceniu/historii. Po zakończeniu usuń konto testowe zgodnie z planem.

## Powiązane zagadnienia

- [PowerShell](../07-powershell/index.md)
- [Rejestr poleceń](../reference/original-commands.md)
- [Indeks laboratoriów](index.md)
