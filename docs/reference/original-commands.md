# Oryginalne polecenia i konfiguracje

Polecenia historyczne dla izolowanego labu. Nie wykonuj całych bloków zbiorczo. Poszczególne przykłady mają różne wymagania i niektóre zawierają błędy. Hasła przykładowe nie nadają się do produkcji.

## Narzędzia uruchamiane z CMD i Run

```text
winver - wersja os windows
systeminfo - informacja nt hosta
wf.msc - ustawienia firewalla
tpm.msc - trusted platform module

sysdm.cpl - właściwości systemu
msconfig - system configuration/tools - narzędzia administracyjne
devmgmt.dsc - device manager
eventvwr - konsola ebent viewer // zakładki windows log i security
ncpa.cpl - ustawienia karty sieciowej
psr - rejestrator problemów
```

**Uwaga techniczna:** `devmgmt.dsc` jest literówką; poprawnie `devmgmt.msc`.


## God Mode

```text
GodMode.{ED7BA470-8E54-465E-825C-99712043E01C} 
```


## Konfiguracja IP i DNS

```cmd
Netsh Interface IP Set Address "Połączenie lokalne" static 192.168.2.5 255.255.255.0 192.168.2.1
Netsh Interface IP Set Dns "Połączenie lokalne" static 194.204.159.1
Netsh Interface IP Set Address "Połączenie lokalne" DHCP
Netsh Interface IP Set Dns "Połączenie lokalne" DHCP
```
Nazwa interfejsu musi być zgodna z systemem.

## Wyłączenie systemu

```cmd
shutdown /s /f /t 0
```
`/f` wymusza zamknięcie aplikacji; niezapisane dane mogą zostać utracone.

## Historyczne obejście problemu zgodności CredSSP

```cmd
REG  ADD HKLM\Software\Microsoft\Windows\CurrentVersion\Policies\System\CredSSP\Parameters\ /v AllowEncryptionOracle /t REG_DWORD /d 2
```

**Uwaga techniczna:** Osłabia ochronę CredSSP; nie jest poprawką bezpieczeństwa. Aktualizuj oba końce RDP, zamiast utrwalać tryb Vulnerable. Ten wariant występuje ponownie w notatkach.


## New-ADUser – test3

```powershell
New-ADUser -Name "test3" -GivenName "test3" -SamAccountName "test3" -UserPrincipalName "test3@cyber.local" -Path "CN=Users,DC=cyber,DC=local"-AccountPassword (Read-Host "Enter password: " -AsSecureString) -Enabled $true
```

**Uwaga techniczna:** Brakuje odstępu przed -AccountPassword. Poprawiona składnia: rozdziel argumenty spacją.


## Tworzenie pięciu kont – dsadd

```bat
@echo
dsadd user "CN=informatyk01,OU=informatycy,DC=cyber,DC=local" -samid informatyk01 -upn informatyk01@cyber.local -pwd P@$$w0rd -mustchpwd yes -canchpwd yes -disabled no
dsadd user "CN=informatyk02,OU=informatycy,DC=cyber,DC=local" -samid informatyk02 -upn informatyk02@cyber.local -pwd P@$$w0rd -mustchpwd yes -canchpwd yes -disabled no 
dsadd user "CN=informatyk03,OU=informatycy,DC=cyber,DC=local" -samid informatyk03 -upn informatyk03@cyber.local -pwd P@$$w0rd -mustchpwd yes -canchpwd yes -disabled no 
dsadd user "CN=informatyk04,OU=informatycy,DC=cyber,DC=local" -samid informatyk04 -upn informatyk04@cyber.local -pwd P@$$w0rd -mustchpwd yes -canchpwd yes -disabled no 
dsadd user "CN=informatyk05,OU=informatycy,DC=cyber,DC=local" -samid informatyk05 -upn informatyk05@cyber.local -pwd P@$$w0rd -mustchpwd yes -canchpwd yes -disabled no  
pause
```

**Uwaga techniczna:** To skrypt CMD, nie natywny PowerShell; używa jawnego szkoleniowego hasła. OU musi istnieć. @echo nie jest tym samym co @echo off.


## Grupa Serwis

```cmd
dsadd group "CN=Serwis,CN=Users,DC=cyber,DC=local" -secgrp yes -scope g
```


## Członkostwo Serwis

```cmd
dsmod group "CN=Serwis,CN=Users,DC=cyber,DC=local" -addmbr "CN=test3,CN=Users,DC=cyber,DC=local"
```


## Diagnostyka DHCP i DNS

```text
arp -a wyświetlenie tablicy arp
ipconfig /flushdns 
ipconfig /registerdns
ipconfig /release - zwalnia adres 
ipconfig /renew - pobiera adres
```

**Uwaga techniczna:** Opisy obok poleceń nie są częścią składni.


## Yersinia – nazwa pakietu

```bash
sudo apt install yerisnia
```

**Uwaga techniczna:** W nazwie pakietu jest literówka. Narzędzie służy do badań protokołów warstwy drugiej; używaj tylko w izolacji.


## GPMC

```cmd
gpmc.msc 
```


## Control Panel i RSoP

```text
cmd control.exe
rsop
```

**Uwaga techniczna:** Osobno uruchom control.exe oraz rsop.msc.


## Mapowanie udziałów

```cmd
net use x: \\10.0.0.1\Dane
net use y: \\10.0.0.1\Kopie
net use z: \\10.0.0.1\Programy
```


## Connect-toAzure

```powershell
function Connect-toAzure{
    $InformationPreference = "Continue"
    Disable-AzContextAutosave -Scope Process | Out-Null
    $creds = [System.Management.Automation.PSCredential]::new($AppId, (ConvertTo-SecureString $ClientSecret -AsPlainText -Force))
    Connect-AzAccount -Tenant $TenantId -Credential $creds -ServicePrincipal | Out-Null
    Write-Information "Connected to Azure..."
}
Connect-toAzure
```

**Uwaga techniczna:** Wymaga modułu Az.Accounts i prawidłowych zmiennych; nie publikuj sekretów aplikacji.


## OAuth2 client credentials i Microsoft Graph

```powershell
#Generation oauth2 token.
$body =  @{
    Grant_Type    = "client_credentials"
    Scope         = "https://graph.microsoft.com/.default"
    Client_Id     = $AppId
    Client_Secret = $ClientSecret
}
$connection = Invoke-RestMethod `
    -Uri https://login.microsoftonline.com/$TenantId/oauth2/v2.0/token `
    -Method POST `
    -Body $body
$token = $connection.access_token

Connect-MgGraph -AccessToken $token
```

**Uwaga techniczna:** Wymaga zarejestrowanej aplikacji i nadanych uprawnień. Typ tokenu przy Connect-MgGraph zależy od wersji SDK.


## Generate-Password

```powershell
Function Generate-Password {

    $uppercase = 65..90 | ForEach-Object {[char]$_}
    $lowercase = 97..122 | ForEach-Object {[char]$_}
    $numbers = 48..57 | ForEach-Object {[char]$_}
    $special = '!@#$%^*()+-=[]{}:. -split '

    do {
        $password = $null
        $password += $uppercase | Get-Random
        $password += $lowercase | Get-Random
        $password += $numbers | Get-Random
        $password += $special | Get-Random
        1..12 | ForEach-Object {
            $password += ($uppercase + $lowercase + $numbers + $special) | Get-Random
        }
        $password = ($password -join '')
    } until ($password -cmatch '(?=.*\d)(?=.*[a-z])(?=.*[A-Z])(?=.*\W)')
$length = 12

    while ($password.Length -lt $length) {
        do {
            $new_password = $null
            $new_password += $uppercase | Get-Random
            $new_password += $lowercase | Get-Random
            $new_password += $numbers | Get-Random
            $new_password += $special | Get-Random
            1..8 | ForEach-Object {
                $new_password += ($uppercase + $lowercase + $numbers + $special) | Get-Random
            }
            $password = $new_password
        } until ($password -cmatch '(?=.*\d)(?=.*[a-z])(?=.*[A-Z])(?=.*\W)')
    }

    $cut_password = $password.Substring(0, $length)

    return $cut_password
}
```

**Uwaga techniczna:** Ciąg $special zawiera tekst -split zamiast operacji podziału, Get-Random nie zapewnia właściwości generatora kryptograficznego w historycznej wersji; obcięcie do 12 znaków po walidacji może naruszyć wymagania. Waliduj ostateczny wynik.


## Tworzenie konta Azure

```powershell
New-AzADUser -UserPrincipalName $NewUPN -PasswordProfile $PasswordProfile -DisplayName $DisplayName -GivenName $FirstName -Surname $LastName -JobTitle $JobTitle -Department $Department -mailNickname $mailNickname -City $City -postalCode $zipcode -Country $Country -AccountEnabled $true
                Write-host "working on $NewUPN with $SecretValue as temp password for an account is needed."
```

**Uwaga techniczna:** Nie wypisuj hasła do konsoli lub logów. Zmienne muszą być zdefiniowane.


## Get-WinEvent – wariant 700

```powershell
Get-WinEvent -LogName Security | Where-Object {$_.Id -eq 4624}
```


## Get-WinEvent – wariant 702

```powershell
Get-WinEvent -LogName Security | Where-Object {$_.Id -eq 4625}
```


## Get-WinEvent – wariant 704

```powershell
Get-WinEvent -LogName System -MaxEvents 100
```


## Get-WinEvent – wariant 706

```powershell
Get-WinEvent -ListLog *
```


## Instalacja Chocolatey

```powershell
Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))
```

**Uwaga techniczna:** Historyczny instalator pobiera i wykonuje skrypt przez Internet. Zweryfikuj źródło, treść, podpis i aktualną instrukcję przed uruchomieniem.


## Pakiety Chocolatey

```text
choco install mc
choco install ntop.portable
ps
```

**Uwaga techniczna:** ps jest osobnym poleceniem/aliasem, nie częścią nazwy pakietu.


## OU – wariant błędny

```powershell
New-ADOrganizationalUnit -Name "TechnicalDepartment" -Path "DC=cyber.DC=local"
New-ADOrganizationalUnit -Name "IT" -Path "DC=cyber.DC=local"
New-ADOrganizationalUnit -Name "Management" -Path "DC=cyber.DC=local"
New-ADOrganizationalUnit -Name "Sales" -Path "DC=cyber.DC=local"
New-ADOrganizationalUnit -Name "Accounting" -Path "DC=cyber.DC=local"
New-ADOrganizationalUnit -Name "Production" -Path "DC=cyber.DC=local"
New-ADOrganizationalUnit -Name "Service" -Path "DC=cyber.DC=local"
New-ADOrganizationalUnit -Name "London" -Path "DC=cyber.DC=local"
New-ADOrganizationalUnit -Name "Warsaw" -Path "DC=cyber.DC=local"
```

**Uwaga techniczna:** DN wymaga przecinka między składnikami DC, a nie kropki. Patrz kolejny wariant.


## Import CSV – pierwszy wariant

```powershell
$Users = Import-Csv -Path C:\CSV.csv -Delimiter ";"            
foreach ($User in $Users)
{
    $Displayname = $User.Firstname + " "+ $User.Lastname
    $UserFirstname = $User.Firstname
    $UserLastname = $User.Lastname       
    $OU = $User.OU
    $SAM = $User.SAM
    $UPNA = $User.Firstname + "." + $User.Lastname
    $UPNB = $UPNA + '@'
    $UPN = $UPNB + $User.Maildomain
    $Description = $User.Description
    $Passcode = $User.Password
    $Password = (ConvertTo-SecureString $Passcode -AsPlainText -Force)
        $server = cyber.local

New-ADUser -Name $Displayname -DisplayName $Displayname -SamAccountName $SAM -UserPrincipalName $UPN -GivenName $UserFirstname -Surname $UserLastname -AccountPassword $Password -Enabled $true -Path "$OU" -ChangePasswordAtLogon $false –PasswordNeverExpires $true -server $server 
}
```

**Uwaga techniczna:** cyber.local bez cudzysłowów nie jest literałem tekstowym. CSV zawiera jawne hasła; nie publikuj. PasswordNeverExpires jest ustawieniem kursowym, nie domyślną rekomendacją.


## Execution Policy i import AD

```text
Set-ExecutionPolicy Unrestricted
---
import-module ActiveDirectory
```

**Uwaga techniczna:** Linia --- rozdziela przykłady. Nie zmieniaj globalnie polityki bez potrzeby.


## Import CSV – drugi wariant

```powershell
$Users = Import-Csv -Path C:\CSV.csv -Delimiter ";"            
foreach ($User in $Users)
{
    $Displayname = $User.Firstname + " "+ $User.Lastname
    $UserFirstname = $User.Firstname
    $UserLastname = $User.Lastname       
    $OU = $User.OU
    $SAM = $User.SAM
    $UPNA = $User.Firstname + "." + $User.Lastname
    $UPNB = $UPNA + '@'
    $UPN = $UPNB + $User.Maildomain
    $Description = $User.Description
    $Passcode = $User.Password
    $Password = (ConvertTo-SecureString $Passcode -AsPlainText -Force)
        $server = "cyber.local"

New-ADUser -Name $Displayname -DisplayName $Displayname -SamAccountName $SAM -UserPrincipalName $UPN -GivenName $UserFirstname -Surname $UserLastname -AccountPassword $Password -Enabled $true -Path "$OU" -ChangePasswordAtLogon $false –PasswordNeverExpires $true -server $server 
}
```

**Uwaga techniczna:** Wariant z cytowaną nazwą serwera; nadal wymaga prawidłowego CSV, OU i uprawnień. Zachowano typografię myślnika w źródle.


## OU – wariant z przecinkiem

```powershell
New-ADOrganizationalUnit -Name "TechnicalDepartment" -Path "DC=cyber,DC=local"
New-ADOrganizationalUnit -Name "IT" -Path "DC=cyber,DC=local"
New-ADOrganizationalUnit -Name "Management" -Path "DC=cyber,DC=local"
New-ADOrganizationalUnit -Name "Sales" -Path "DC=cyber,DC=local"
New-ADOrganizationalUnit -Name "Accounting" -Path "DC=cyber,DC=local"
New-ADOrganizationalUnit -Name "Production" -Path "DC=cyber,DC=local"
New-ADOrganizationalUnit -Name "Service" -Path "DC=cyber,DC=local"
New-ADOrganizationalUnit -Name "London" -Path "DC=cyber,DC=local"
New-ADOrganizationalUnit -Name "Warsaw" -Path "DC=cyber,DC=local"
```


## Get-Command

```powershell
Get-Command
```


## Kosz

```powershell
Clear-RecycleBin -Force
```

**Uwaga techniczna:** Usuwa zawartość kosza; nie uruchamiaj podczas zabezpieczania dowodów.


## Execution Policy – przykład historyczny

```powershell
Set-ExecutionPolicy -ExecutionPolicy Bypass
```

**Uwaga techniczna:** Execution Policy nie jest granicą bezpieczeństwa; nie zmieniaj globalnej polityki bez potrzeby.


## Inwentaryzacja autostartu

```powershell
Get-CimInstance -ClassName Win32_StartupCommand |
  Select-Object -Property Command, Description, User, Location |
  Out-GridView
```


## Odświeżanie GPO

```cmd
gpupdate
```


## AD DS Deployment – nowy las

```powershell
#
# Windows PowerShell script for AD DS Deployment
#

Import-Module ADDSDeployment
Install-ADDSForest `
-CreateDnsDelegation:$false `
-DatabasePath "C:\Windows\NTDS" `
-DomainMode "WinThreshold" `
-DomainName "cyber.local" `
-DomainNetbiosName "CYBER" `
-ForestMode "WinThreshold" `
-InstallDns:$true `
-LogPath "C:\Windows\NTDS" `
-NoRebootOnCompletion:$false `
-SysvolPath "C:\Windows\SYSVOL" `
-Force:$true
```

**Uwaga techniczna:** Tworzy nowy las i restartuje serwer; wykonuj wyłącznie na przeznaczonej do tego maszynie. WinThreshold odpowiada poziomowi Windows Server 2016.


## Batch i dysk sieciowy

```bat
@echo off
echo Hello, world!
pause

echo Connection NetworkDrive
net use S: \\AD01\NetworkDrive
```


## Konto AD – zmienne i niepełny przykład

```powershell
Import-Module ActiveDirectory

$password = ConvertTo-SecureString 'P@ssw0rd' -AsPlainText -Force
$password = ConvertTo-SecureString $generowanehaslo -AsPlainText -Force
$givenName = 'John'
$surname = 'Doe'
$displayName = 'John Doe'
$userPrincipalName = 'john.doe@yourdomain.com'
$samAccountName = 'jdoe'
$ouPath = 'OU=Users,DC=yourdomain,DC=com'

New-ADUser -SamAccountName $samAccountName -UserPrincipalName $userPrincipalName -GivenName $givenName -Surname $surname -DisplayName $displayName -Enabled $true -PasswordNeverExpires $true -AccountPassword $password -Path 
```

**Uwaga techniczna:** Przykład wymaga uzupełnienia argumentu Path oraz Name; zachowano oryginalną niepełną postać.


## Konto Franek Kimono

```powershell
New-ADUser -Name "Franek Kimono" -GivenName "Franek" -Surname "Kimono" -SamAccountName "fkimono" -UserPrincipalName "fkimono@cyber.local" -Enabled $true -AccountPassword (ConvertTo-SecureString -AsPlainText "P@ssw0rd123" -Force)
```


## SMB – utworzenie, usunięcie, lista

```powershell
New-SmbShare -Name "share" -Path "C:\share" -FullAccess "fkimono"

Remove-SmbShare -Name "share" -CimSession (Get-SmbShare -Name "share" | Where-Object { $_.Path -like "C:\share" } | Select-Object -ExpandProperty CimSession)

Get-SmbShare
```

**Uwaga techniczna:** Remove-SmbShare wymaga prawidłowej sesji CIM lub lokalnego wywołania. Usuń udział tylko po weryfikacji skutków.


## DNS na kartach sieciowych

```powershell
$dnsServers = "8.8.8.8", "8.8.4.4"
Get-NetAdapter | Set-DnsClientServerAddress -ServerAddresses $dnsServers
Get-DnsClientServerAddress
Get-NetAdapter | Select-Object Name, DriverVersion
```

**Uwaga techniczna:** Nie ustawiaj publicznego DNS na karcie członka domeny zamiast DNS domenowego. Przykład zmienia wszystkie adaptery.


## Restart

```powershell
Restart-Computer -force
```
Wymusza restart; zapisz pracę.

## SMB1

```powershell
Disable-WindowsOptionalFeature -Online -FeatureName SMB1Protocol
```


## Rejestr LanmanServer

```powershell
Get-ItemProperty HKLM:\SYSTEM\CurrentControlSet\Services\LanmanServer\Parameters | ForEach-Object {Get-ItemProperty $_.pspath}
```


## Windows Autopilot

```powershell
Set-ExecutionPolicy -ExecutionPolicy Unrestricted
Install-Script -Name Get-WindowsAutoPilotInfo
Get-WindowsAutoPilotInfo -Outputfile c:\autopilot.csv
```

**Uwaga techniczna:** Zapisuje inwentaryzację sprzętu; plik CSV nie powinien być publikowany.


## Odświeżenie GPO – force

```cmd
gpupdate /force
```


## Wyłączenie NetBIOS over TCP/IP

```powershell
$regkey = "HKLM:SYSTEM\CurrentControlSet\services\NetBT\Parameters\Interfaces"
Get-ChildItem $regkey |foreach { Set-ItemProperty -Path "$regkey\$($_.pschildname)" -Name NetbiosOptions -Value 2 -Verbose}

wmic nicconfig get caption,index,TcpipNetbiosOptions
```

**Uwaga techniczna:** Zmienia ustawienia wszystkich wskazanych interfejsów; może zepsuć starsze aplikacje. WMIC jest historyczny.


## Local Users and Groups

```cmd
lusrmgr
```

**Uwaga techniczna:** Pełna nazwa konsoli to lusrmgr.msc.


## Polecenia z laboratoriów i teorii

Poniższy indeks zawiera odczytane przykłady w kontekście poszczególnych ćwiczeń. Nie oznacza pełnej weryfikacji każdego zrzutu ekranu.

### MS-01-LS2 — User & Group Management

```text
net user bob Pa$$w0rd /add
net localgroup group1 /add
net localgroup group1 bob /add
net localgroup group1
```

Część bloków zawiera dodatkowe przykłady i weryfikację, opisane na stronie laboratorium.

### MS-01-LS3 — RDP

```text
ping 10.0.0.3
```

Część bloków zawiera dodatkowe przykłady i weryfikację, opisane na stronie laboratorium.

### MS-02-LS1 — Windows Server Installation

```text
Shutdown /r /t 30
```

```text
ping 10.0.0.1
```

Część bloków zawiera dodatkowe przykłady i weryfikację, opisane na stronie laboratorium.

### MS-02-LS2 — Windows Server Configuration

```text
ipconfig /all
nslookup server1.cyber.local
whoami
```

Część bloków zawiera dodatkowe przykłady i weryfikację, opisane na stronie laboratorium.

### MS-03-LS1 — Configuring DNS

```text
nslookup test-client.cyber.local
```

```text
nslookup my-favorite-client.cyber.local
```

```text
nslookup 10.0.0.10
```

Część bloków zawiera dodatkowe przykłady i weryfikację, opisane na stronie laboratorium.

### MS-05-LS2 — Restricted Groups & Logon Script GPO Configuration

```text
net use O: \\SERVER1\Share
```

Część bloków zawiera dodatkowe przykłady i weryfikację, opisane na stronie laboratorium.

### MS-06-LS1 — Implementing DHCP

```text
ipconfig /all
```

```text
ipconfig /renew
ipconfig
```

Część bloków zawiera dodatkowe przykłady i weryfikację, opisane na stronie laboratorium.

### MS-07-LS1 — Basic PowerShell Commands

```text
Get-Command
Get-Help Get-Process
Get-Process
Get-Process | ForEach-Object {Write-Host $_.name -foregroundcolor yellow}
```

```text
Echo 'Hello world'
```

```text
.\hello_world
```

```text
$computers = "Computer1","Computer2"
Foreach($computer in $computers)
{Test-Connection -Cn $computer -Count 1 -ea 0}
```

```text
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

Część bloków zawiera dodatkowe przykłady i weryfikację, opisane na stronie laboratorium.

### MS-07-LS2 — PowerShell for Active Directory

```text
New-ADOrganizationalUnit IT
New-ADUser -Name Josep -SamAccountName Josep -path "OU=IT, DC=cyber, DC=local"
Set-ADAccountPassword Josep
Enable-ADAccount Josep
New-ADGroup "IT-GRP" -path "ou=IT, dc=Cyber, dc=local" -GroupScope Global -GroupCategory Security
Add-ADGroupMember "IT-GRP" -Members Josep
```

```text
New-ADUser -Name Test1 -SamAccountName Test1 -path "OU=IT, DC=Cyber, DC=local"
New-ADUser -Name Test2 -SamAccountName Test2 -path "OU=IT, DC=Cyber, DC=local"
```

```text
Get-ADUser -Filter * -SearchBase "OU=IT, DC=Cyber, DC=local" -SearchScope subtree
```

```text
Get-ADUser -Filter {department -notlike "*"} -SearchBase "ou=IT, dc=Cyber,dc=local" | Set-ADUser -Department "IT"
```

```text
Get-ADUser -Filter {department -eq 'IT'} -Properties Department
```

Część bloków zawiera dodatkowe przykłady i weryfikację, opisane na stronie laboratorium.

### MS-07-LS3 — Remote PowerShell Commands

```text
Enable-PSRemoting -force
```

```text
ping 10.0.0.1
```

```text
Invoke-Command -ComputerName Client10 -Credential Cyber\administrator -ScriptBlock {hostname}
```

```text
Invoke-Command -ComputerName Client10 -Credential Cyber\administrator -ScriptBlock {net user invoke_user PasswOrd123 /add}
```

```text
Invoke-Command -ComputerName Client10 -Credential Cyber\administrator -ScriptBlock {net user}
```

```text
Enter-PSSession Client10
```

```text
cd C:\Users\administrator\Desktop
mkdir Test_File
```

Część bloków zawiera dodatkowe przykłady i weryfikację, opisane na stronie laboratorium.

### MS-08-LS1 — Shares & Permissions

```text
net use S: \\server1\Resource /persistent:yes
```

Część bloków zawiera dodatkowe przykłady i weryfikację, opisane na stronie laboratorium.

### MS-09-LS3 — Configuring Windows Firewall

```text
gpupdate /force
```

Część bloków zawiera dodatkowe przykłady i weryfikację, opisane na stronie laboratorium.

### MS-10-LS1 — Hardening LLMNR, NetBIOS, & SMB

```text
Get-SmbClientConfiguration | Select-Object RequireSecuritySignature, EnableSecuritySignature
Get-SmbServerConfiguration | Select-Object RequireSecuritySignature, EnableSecuritySignature
```

Część bloków zawiera dodatkowe przykłady i weryfikację, opisane na stronie laboratorium.

### MS-10-LS4 — Audit Policies

```text
gpupdate /force
```

Część bloków zawiera dodatkowe przykłady i weryfikację, opisane na stronie laboratorium.
