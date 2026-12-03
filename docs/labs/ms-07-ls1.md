# MS-07-LS1 — Basic PowerShell Commands

## Cel
PowerShell, ISE, cmdlety, filtrowanie, prosty skrypt, testy łączności, enumeracja administracyjna. Server1.

## Task 1 — Manage Windows using Basic PS Commands
1. Na Server1 uruchom PowerShell jako administrator.
2. Wyświetl wszystkie dostępne polecenia.
3. Get-Help dla Get-Process; w historycznym kroku odmów Update-Help (N), gdy pyta.
4. Wyświetl procesy.
5. Wypisz nazwy procesów na żółto.
```powershell
Get-Command
Get-Help Get-Process
Get-Process
Get-Process | ForEach-Object {Write-Host $_.name -foregroundcolor yellow}
```
Sprawdź również listę usług i filtrację. `ForEach-Object` stosuje blok dla każdego obiektu, `$_` reprezentuje dany proces.

## Task 2 — Write Your First Script
1. Prawy klik ikony PowerShell > Windows PowerShell ISE. Jeśli ISE nie ma w menu, uruchom PowerShell i sprawdź ponownie.
2. New (lub użyj pustej karty).
3. Zapisz na pulpicie jako `Hello_World.ps1`.
4. Wpisz:
```powershell
Echo 'Hello world'
```
5. Zapisz. W labie do uruchomienia skryptu ustawiono liberalną Execution Policy; nie jest to bariera bezpieczeństwa, w produkcji nie zmieniaj jej globalnie. Uruchom podpisany/zaufany skrypt zgodnie z lokalną polityką.
6. Przejdź na pulpit i wywołaj:
```powershell
.\hello_world
```
Wynik: `Hello world`.

## Task 3 — Automate Connection Testing using PS Scripts
1. Otwórz ISE > New.
2. Zapisz na pulpicie `Test_con.ps1`.
3. Oryginalny szablon (nazwy zastąp własnymi hostami domeny):
```powershell
$computers = "Computer1","Computer2"
Foreach($computer in $computers)
{Test-Connection -Cn $computer -Count 1 -ea 0}
```
4. F5 / zielony Play. -Cn to ComputerName, -Count 1 jeden ping, -ea 0 oznacza SilentlyContinue. Wynik pokazuje osiągalne hosty; Client10 był offline, dlatego nie pojawił się. Brak wyniku nie jest dowodem wyłączenia – ICMP może być filtrowany.

## Task 4 — Enumeration Commands (Bonus)
```powershell
Get-Command -Module ActiveDirectory
Get-ADDomain
Get-ADDomainController -filter * | select hostname, operatingsystem
Get-ADDefaultDomainPasswordPolicy
Systeminfo
Get-NetAdapter | Restart-NetAdapter
Get-WMIObject -Class Win32_LogicalDisk
Get-WMIObject -Class Win32_Processor
$PSVersionTable
```
Znaczenie: cmdlety AD, dane domeny, DC/OS, polityka haseł, dane hosta, restart kart (ostrożnie przy zdalnej pracy), dyski, CPU i wersja PS. Get-WmiObject jest historyczny (Windows PowerShell); w PS 7 używaj Get-CimInstance.

## Powiązane zagadnienia

- [PowerShell](../07-powershell/index.md)
- [Rejestr poleceń](../reference/original-commands.md)
- [Indeks laboratoriów](index.md)
