# PowerShell – obiekty, cmdlety, pipeline i remoting

PowerShell jest powłoką i językiem skryptowym Microsoft do automatyzacji. CMD przekazuje głównie tekst, PowerShell przekazuje obiekty .NET z właściwościami/metodami. PowerShell 1.0 (XP SP2/Vista/2003); 2.0 (Windows 7/2008 R2); 3.0 (Windows 8/2012); 4.0 (8.1/2012 R2); 5.0/5.1 klasy, Script Block Logging, Desktop/Core; 6.0–6.2 Core na Windows/macOS/Linux; 7.0 cross-platform .NET Core 3.1 w historycznej wersji. Windows PowerShell 5.1 (`powershell.exe`) i PowerShell 7 (`pwsh`) mogą współistnieć. ISE obsługuje Windows PowerShell 5.1 (edytor, debugger, kolorowanie, multiline, auto-completion), VS Code nadaje się do PowerShell 7. Zapis pliku `.ps1`. Cmdlet ma formę Verb-Noun, np. Get-Process. `Get-Command` wyszukuje polecenia; Tab uzupełnia; Get-Help [cmdlet] pokazuje pomoc; `Update-Help` aktualizuje. `-Examples`, `-Detailed`, `-Full`, `-Online` sterują zakresem.
```powershell
Get-Command
Get-Help Get-Process
Update-Help
Get-Process -Name explorer
Get-Service | Where-Object {$_.Status -eq 'Running'}
Get-Process | Select-Object -Property Name, ID
Import-Module ActiveDirectory
Enter-PSSession cybertest01
```
Pipeline `|` przekazuje obiekty do następnego cmdletu; `Where-Object` filtruje według predykatu; `Select-Object` wybiera właściwości; `ForEach-Object` działa na kolejnych elementach; `$_` bieżący obiekt. `-eq`, `-ne`, `-lt`, `-le`, `-gt`, `-ge`, `-like` to porównania. Moduł pakuje cmdlety, funkcje, zmienne; musi być dostępny przed importem. WMI/CIM/RPC/WSMan pozwalają zarządzać zdalnie. Invoke-Command wykonuje ScriptBlock na jednym lub wielu hostach i zwraca wynik; Enter-PSSession otwiera interaktywną sesję jednego hosta; Exit-PSSession kończy. Uwierzytelnienie i dostęp wymagają konfiguracji WinRM i uprawnień. Script Block Logging rejestruje wykonywane bloki (np. 4104), Module Logging i transkrypcja to inne warstwy monitoringu.

## Execution Policy
Restricted – brak skryptów, AllSigned – wymagane podpisy, RemoteSigned – pobrane skrypty wymagają podpisu, Unrestricted – liberalne wykonywanie z ostrzeżeniami, Bypass – bez ostrzeżeń, Undefined – brak ustawienia w danym zakresie, Default – domyślna polityka platformy. Scope Process, CurrentUser, LocalMachine, UserPolicy, MachinePolicy; GPO ma pierwszeństwo. Execution Policy nie jest granicą bezpieczeństwa. Oryginalne warianty ustawień i skryptów są w [rejestrze](../reference/original-commands.md). Nie stosuj globalnie słabszej polityki w produkcji.

## PowerShell jako narzędzie ofensywne
PowerSploit to zbiór skryptów testowania zabezpieczeń obejmujący rozpoznanie, wykonanie kodu, persistence i eksfiltrację; Keylogger rejestruje klawisze, co zagraża hasłom. PowerCat zapewnia funkcje podobne do Netcat, Nishang gromadzi skrypty ofensywne, PowerUp sprawdza ścieżki eskalacji uprawnień. Legalna administracja i ataki mogą wykorzystywać te same mechanizmy. Wykrywanie: logi PowerShell, procesy potomne, podejrzane sieciowe połączenia, kontekst tożsamości i skryptów. Praktyczne polecenie rejestrowania klawiatury nie jest reprodukowane.

[Powrót do działu](index.md) · [Laboratoria](../labs/index.md) · [Polecenia](../reference/commands.md)
