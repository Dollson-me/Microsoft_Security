# Microsoft Security — Knowledge Base

Administracja Windows, budowa domeny Active Directory, usługi sieciowe, automatyzacja i zabezpieczenia punktów końcowych. Środowisko Windows Server i Windows 7/10

## Learning Path

- [Kolejność nauki](LEARNING-PATH.md)

## Knowledge Base

1. [Introduction to Windows Client](docs/01-windows-client/index.md)
2. [Windows Server & Enterprise Creation](docs/02-windows-server/index.md)
3. [Domain Name System](docs/03-dns/index.md)
4. [Active Directory](docs/04-active-directory/index.md)
5. [Group Policy](docs/05-group-policy/index.md)
6. [DHCP](docs/06-dhcp/index.md)
7. [PowerShell](docs/07-powershell/index.md)
8. [Shares & Permissions](docs/08-shares-permissions/index.md)
9. [Microsoft Endpoint Security](docs/09-endpoint-security/index.md)
10. [Security Policies & Authentication](docs/10-security-policies-authentication/index.md)

## [Laboratories](docs/labs/index.md)

- [MS-01-LS1 - Installing Windows 10](docs/labs/ms-01-ls1.md)
- [MS-01-LS2 - User & Group Management](docs/labs/ms-01-ls2.md)
- [MS-01-LS3 - RDP](docs/labs/ms-01-ls3.md)
- [MS-02-LS1 - Windows Server Installation](docs/labs/ms-02-ls1.md)
- [MS-02-LS2 - Windows Server Configuration](docs/labs/ms-02-ls2.md)
- [MS-03-LS1 - Configuring DNS](docs/labs/ms-03-ls1.md)
- [MS-04-LS1 - Creating & Managing AD Objects](docs/labs/ms-04-ls1.md)
- [MS-05-LS1 - Basic GPO Configuration](docs/labs/ms-05-ls1.md)
- [MS-05-LS2 - Restricted Groups & Logon Script GPO Configuration](docs/labs/ms-05-ls2.md)
- [MS-05-LS3 - Set up Group Policy for Chrome Browser](docs/labs/ms-05-ls3.md)
- [MS-06-LS1 - Implementing DHCP](docs/labs/ms-06-ls1.md)
- [MS-07-LS1 - Basic PowerShell Commands](docs/labs/ms-07-ls1.md)
- [MS-07-LS2 - PowerShell for Active Directory](docs/labs/ms-07-ls2.md)
- [MS-07-LS3 - Remote PowerShell Commands](docs/labs/ms-07-ls3.md)
- [MS-08-LS1 - Shares & Permissions](docs/labs/ms-08-ls1.md)
- [MS-08-LS2 - DFS](docs/labs/ms-08-ls2.md)
- [MS-09-LS1 - BitLocker](docs/labs/ms-09-ls1.md)
- [MS-09-LS2 - AppLocker](docs/labs/ms-09-ls2.md)
- [MS-09-LS3 - Configuring Windows Firewall](docs/labs/ms-09-ls3.md)
- [MS-10-LS1 - Hardening LLMNR, NetBIOS, & SMB](docs/labs/ms-10-ls1.md)
- [MS-10-LS2 - User Password Policies](docs/labs/ms-10-ls2.md)
- [MS-10-LS3 - Handling Local Security Policies](docs/labs/ms-10-ls3.md)
- [MS-10-LS4 - Audit Policies](docs/labs/ms-10-ls4.md)
- [Short practices](docs/labs/short-practices.md)
- [Demonstracje](docs/labs/demonstrations.md)

## Final Project

- [Windows Server & Active Directory](docs/projects/final-project.md)

## Reference

- [Commands Reference](docs/reference/commands.md)
- [Original Commands](docs/reference/original-commands.md)
- [Glossary](docs/reference/glossary.md)
- [Protocols & Ports](docs/reference/protocols-ports.md)
- [Tools & Software](docs/reference/tools.md)
- [Resources](docs/reference/resources.md)

## Tools & Software

| Program / technologia | Zastosowanie |
|---|---|
| Windows 7 / 10 / 11 | Systemy klienckie, konfiguracja lokalna i członkostwo w domenie. |
| Windows Server 2016 / 2019 | Role serwera, AD DS, DNS, DHCP, udziały; historyczne wersje kursowe. |
| VirtualBox | Maszyny wirtualne, Internal Network, dyski VDI, snapshoty. |
| Guest Additions | Sterowniki i integracja systemu gościa; osobne od Extension Pack. |
| VirtualBox Extension Pack | Dodatkowe funkcje hypervisora hosta. |
| VMware / ESXi | Wirtualizacja stacji i serwerów. |
| GNS3 | Emulacja topologii sieci. |
| Kali Linux | Dystrybucja do testów bezpieczeństwa. |
| Control Panel / Settings | Konfiguracja systemu. |
| Computer Management / MMC | Konsole i przystawki zarządzania. |
| Device Manager | Sterowniki i urządzenia. |
| Event Viewer | Dzienniki zdarzeń. |
| Windows Update / Backup | Aktualizacje i kopie. |
| Process Steps Recorder | Rejestrowanie kroków do odtworzenia problemu. |
| CMD / net.exe / netsh | Administracja tekstowa i sieciowa. |
| RDP / MSTSC | Zdalny pulpit. |
| VNC / NX / ICA | Technologie zdalnych sesji. |
| Server Manager | Zarządzanie rolami i serwerami. |
| AD DS / ADUC | Usługi katalogowe i administracja obiektami. |
| AD Administrative Center | Zarządzanie katalogiem. |
| RSAT | Pakiet narzędzi administracji zdalnej. |
| Windows Admin Center | Webowa konsola zarządzania Windows. |
| DNS Manager / nslookup | Strefy i diagnostyka DNS. |
| DHCP Manager / IPAM | Przydziały i inwentaryzacja IP. |
| GPMC / GPEDIT / RSoP | Tworzenie i diagnostyka polityk. |
| PowerShell / PowerShell ISE | Automatyzacja, edytor Windows PowerShell. |
| Visual Studio Code / Notepad++ | Edycja skryptów i konfiguracji. |
| PowerSploit / PowerUp / PowerCat / Nishang | Narzędzia testowania i analizy bezpieczeństwa PowerShell. |
| Yersinia | Badanie bezpieczeństwa protokołów sieciowych. |
| Wireshark | Analiza pakietów. |
| DFS Management | Przestrzenie nazw i replikacja. |
| BitLocker / TPM / EFS | Szyfrowanie woluminów, sprzętowa ochrona kluczy, szyfrowanie plików. |
| AppLocker / AppIDSvc | Reguły uruchamiania aplikacji i usługa identyfikacji. |
| Windows Defender / Defender for Endpoint | Ochrona przed malware, EDR. |
| Windows Firewall with Advanced Security | Reguły hostowego firewalla. |
| Local Security Policy / auditpol | Polityki bezpieczeństwa i audytu. |
| IIS / XAMPP | Usługi WWW i środowisko aplikacji. |
| Chrome / Firefox | Przeglądarki i polityki administracyjne. |
| Chocolatey / mc / ntop.portable | Menedżer pakietów i przykładowe narzędzia. |
| Azure / Microsoft Entra ID / Graph / Az PowerShell | Tożsamość i administracja chmurowa. |
| Microsoft Intune / Autopilot | Zarządzanie i wdrażanie urządzeń. |
| Microsoft Sentinel | SIEM/SOAR. |
| ManageEngine Endpoint Central / JumpCloud / Jamf / Apple Business Essentials | Zarządzanie punktami końcowymi i tożsamością. |
| PingCastle | Ocena bezpieczeństwa Active Directory. |
| balenaEtcher | Zapisywanie obrazów systemowych. |
| Cywar / Hackampus | Platformy kursowe. |
| MXToolbox / IPcalc / root-servers.org | Diagnostyka adresacji i DNS. |
| C4 model | Model dokumentacji architektury. |

