# Microsoft Security — Knowledge Base

Administracja Windows, budowa domeny Active Directory, usługi sieciowe, automatyzacja i zabezpieczenia punktów końcowych. Środowisko historyczne Windows Server 2016 i Windows 7/10; ustawienia labowe nie są automatycznie rekomendacjami produkcyjnymi.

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

## Laboratories

- [MS-01-LS1 — Installing Windows 10](docs/labs/ms-01-ls1.md)
- [MS-01-LS2 — User & Group Management](docs/labs/ms-01-ls2.md)
- [MS-01-LS3 — RDP](docs/labs/ms-01-ls3.md)
- [MS-02-LS1 — Windows Server Installation](docs/labs/ms-02-ls1.md)
- [MS-02-LS2 — Windows Server Configuration](docs/labs/ms-02-ls2.md)
- [MS-03-LS1 — Configuring DNS](docs/labs/ms-03-ls1.md)
- [MS-04-LS1 — Creating & Managing AD Objects](docs/labs/ms-04-ls1.md)
- [MS-05-LS1 — Basic GPO Configuration](docs/labs/ms-05-ls1.md)
- [MS-05-LS2 — Restricted Groups & Logon Script GPO Configuration](docs/labs/ms-05-ls2.md)
- [MS-05-LS3 — Set up Group Policy for Chrome Browser](docs/labs/ms-05-ls3.md)
- [MS-06-LS1 — Implementing DHCP](docs/labs/ms-06-ls1.md)
- [MS-07-LS1 — Basic PowerShell Commands](docs/labs/ms-07-ls1.md)
- [MS-07-LS2 — PowerShell for Active Directory](docs/labs/ms-07-ls2.md)
- [MS-07-LS3 — Remote PowerShell Commands](docs/labs/ms-07-ls3.md)
- [MS-08-LS1 — Shares & Permissions](docs/labs/ms-08-ls1.md)
- [MS-08-LS2 — DFS](docs/labs/ms-08-ls2.md)
- [MS-09-LS1 — BitLocker](docs/labs/ms-09-ls1.md)
- [MS-09-LS2 — AppLocker](docs/labs/ms-09-ls2.md)
- [MS-09-LS3 — Configuring Windows Firewall](docs/labs/ms-09-ls3.md)
- [MS-10-LS1 — Hardening LLMNR, NetBIOS, & SMB](docs/labs/ms-10-ls1.md)
- [MS-10-LS2 — User Password Policies](docs/labs/ms-10-ls2.md)
- [MS-10-LS3 — Handling Local Security Policies](docs/labs/ms-10-ls3.md)
- [MS-10-LS4 — Audit Policies](docs/labs/ms-10-ls4.md)
- [Short practices](docs/labs/short-practices.md)
- [Demonstracje](docs/labs/demonstrations.md)

## Final Project

- [Windows Server & Active Directory](docs/projects/final-project.md)

## Reference

- [Command Reference](docs/reference/commands.md)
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

## Resources

Historyczne adresy kursowe, bez gwarancji bieżącej dostępności.

- <https://www.hackampus.com/book/475>
- <https://www.instalki.pl/demonstracje/systemowe/11322-virtualbox-przydatne-funkcje-cz-2.html>
- <https://www.virtualbox.org/wiki/Downloads>
- <https://pureinfotech.com/install-guest-additions-windows-10-virtualbox/>
- <https://www.youtube.com/watch?v=m37CkoGbP7w>
- <https://www.isumsoft.com/windows-10/how-to-install-windows-10-enterprise-in-a-virtual-machine.html>
- <https://software-download.microsoft.com/download/pr/Windows_Server_2016_Datacenter_EVAL_en-us_14393_refresh.ISO>
- <https://tech-latest.com/download-windows-7-iso/>
- <https://www.microsoft.com/pl-pl/windows-server/windows-admin-center>
- <https://www.microsoft.com/en-US/download/details.aspx?id=45520>
- <https://www.kali.org/get-kali/#kali-virtual-machines>
- <https://winiso.pl/>
- <https://ochronasieci.pl/sposoby-ochrony-sieci/segmentacja-sieci/>
- <https://mxtoolbox.com/subnetcalculator.aspx>
- <https://datatracker.ietf.org/doc/html/rfc1918>
- <https://pl.wikipedia.org/wiki/Network_Address_Translation>
- <http://www.lomilowka.pl/upload/file/PiMLSK/klasyadres%C3%B3wIP.pdf>
- <https://www.itbridge.pl/baza-wiedzy/adresacja-ip-publiczne-i-prywatne-adresy-ipv4>
- <https://www.lakesidesoftware.com/windows-10-pro-vs-enterprise/>
- <https://snipboard.io/9jKk1W.jpg>
- <https://snipboard.io/KOTcmG.jpg>
- <https://snipboard.io/IbxKuc.jpg>
- <https://snipboard.io/ZrTLs5.jpg>
- <https://snipboard.io/r3k5tG.jpg>
- <https://snipboard.io/6uMBxG.jpg>
- <https://snipboard.io/9SUaLW.jpg>
- <https://snipboard.io/NGHe3E.jpg>
- <https://snipboard.io/xsHV9I.jpg>
- <https://snipboard.io/FDK4SV.jpg>
- <https://snipboard.io/GdVlrM.jpg>
- <https://www.makeuseof.com/tag/windows-run-commands-cheat-sheet/>
- <https://support.microsoft.com/en-us/windows/record-steps-to-reproduce-a-problem-46582a9b-620f-2e36-00c9-04e25d784e47>
- <https://pl.wikipedia.org/wiki/Automatic_Private_IP_Addressing>
- <https://www.microsoft.com/en-us/security/business/microsoft-defender>
- <https://techcommunity.microsoft.com/t5/microsoft-defender-for-endpoint/become-a-microsoft-defender-for-endpoint-ninja/ba-p/1515647>
- <https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-rdpbcgr/5073f4ed-1e93-45e1-b039-6e30c385867c>
- <https://azurecloudai.blog/>
- <https://www.managedsentinel.com/>
- <https://learn.microsoft.com/pl-pl/azure/role-based-access-control/built-in-roles>
- <https://www.azureblog.pl/2020/04/13/deploying-tiering/>
- <https://support.microsoft.com/pl-pl/topic/aktualizacje-credssp-dla-cve-2018-0886-5cbf9e5f-dc6d-744f-9e97-7ba400d6d3ea>
- <https://www.apachefriends.org/>
- <https://www.iis.net/>
- <https://learn.microsoft.com/en-us/security/privileged-access-workstations/privileged-access-access-model>
- <https://www.vmware.com/products/esxi-and-esx.html>
- <https://www.manageengine.com/products/desktop-central/?network=g&device=c&keyword=desktop%20central&campaignid=19654589681&creative=647341417851&matchtype=e&adposition=&placement=&adgroup=149736787910&targetid=kwd-319430052841&gclid=EAIaIQobChMIrYuQmOuBgAMVuiB7Ch2_UgenEAAYAiAAEgJ0__D_BwE>
- <https://learn.microsoft.com/en-us/mem/intune/fundamentals/what-is-intune>
- <https://jumpcloud.com/>
- <https://www.jamf.com/>
- <https://www.apple.com/business/essentials/>
- <https://powershellmagazine.com/>
- <https://www.tutorialspoint.com/powershell/index.htm>
- <https://github.com/PowerShell/PowerShell>
- <https://learn.microsoft.com/en-us/powershell/>
- <https://learn.microsoft.com/en-us/powershell/scripting/samples/sample-scripts-for-administration?view=powershell-7.3>
- <https://learn.microsoft.com/en-us/powershell/scripting/whats-new/differences-from-windows-powershell?view=powershell-7.3>
- <https://code.visualstudio.com/>
- <https://promitel.pl/segmentacja-sieci-lan/>
- <https://www.ietf.org/rfc/rfc1918.txt>
- <https://42.pl/ipcalc/?a=10.0.0.32&m=28>
- <https://softonet.pl/publikacje/poradniki/Tryb.GodMode.w.Windows.10-jak.aktywowac.i.jak.efektywnie.uzywac.Uzyteczne.triki.dla.kazdego,1303>
- <https://soisk.info/index.php/Windows_10_-_Konsola_MMC>
- <https://pasja-informatyki.pl/sieci-komputerowe/active-directory-wstep/>
- <https://e-technikum.pl/podstawowe-pojecia-zwiazane-z-active-directory/>
- <https://www.wanstor.com/documents/white-papers/whitepaper-wanstor-manageengine-activedirectory-quick-guide-for-IT-professionals.pdf>
- <https://howthere.org/pl/jak-naprawic-funkcje-kopiowania-i-wklejania-oracle-vm-virtualbox-schowek-w-systemie-windows-rozwiazany>
- <https://learn.microsoft.com/en-us/windows-server/identity/ad-fs/deployment/join-a-computer-to-a-domain>
- <https://pasja-informatyki.pl/sieci-komputerowe/protokol-dhcp/>
- <https://support.pearson.com/getsupport/s/article/Reset-an-Internet-Connection-Flush-DNS>
- <https://learn.microsoft.com/en-us/powershell/module/dnsserver/get-dnsserverresourcerecord?view=windowsserver2022-ps>
- <https://itsfoss.com/install-kali-linux-virtualbox/>
- <https://www.kali.org/tools/yersinia/>
- <https://www.mozilla.org/pl/firefox/all/#product-desktop-release>
- <https://portable.info.pl/notepad-plus-plus-portable/>
- <http://dl.google.com/dl/edgedl/chrome/policy/policy_templates.zip>
- <https://pl.smartworldclub.net/11703425-how-to-create-a-shared-folder-in-virtualbox-windows-10>
- <https://pl.linuxteaching.com/article/virtualbox_shared_folders>
- <https://learn.microsoft.com/pl-pl/azure/active-directory/roles/custom-overview>
- <https://graph.microsoft.com/.default>
- <https://community.chocolatey.org/install.ps1>
- <https://learn.microsoft.com/en-us/windows/win32/shell/controlpanel-canonical-names>
- <https://activedirectorypro.com/restrict-control-panel-access-using-group-policy/>
- <https://c4model.com/>
- <https://cdimage.kali.org/kali-2023.2/kali-linux-2023.2a-installer-amd64.iso>
- <https://devblogs.microsoft.com/scripting/table-of-basic-powershell-commands/>
- <https://docs.microsoft.com/en-us/powershell/scripting/windows-powershell/ise/introducing-the-windows-powershell-ise?view=powershell-7.2>
- <https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.security/set-executionpolicy?view=powershell-7.2>
- <https://en.wikipedia.org/wiki/Defense_in_depth_(computing)>
- <https://www.imperva.com/learn/application-security/defense-in-depth/>
- <https://learn.microsoft.com/en-us/troubleshoot/windows-server/identity/active-directory-domain-join-troubleshooting-guidance>
- <https://learn.microsoft.com/en-us/troubleshoot/windows-server/identity/active-directory-replication-error-8240>
- <https://social.technet.microsoft.com/Forums/windowsserver/en-US/02b54f96-b50b-47d0-b35b-ecb9d8c2c3a7/gpmc-windows-firewall-with-advanced-security-when-editing-uses-dfferent-dc-than-chosen?forum=winserverGP>
- <https://learn.microsoft.com/pl-pl/powershell/scripting/learn/remoting/wsman-remoting-in-powershell-core?view=powershell-7.3>
- <https://kapitanhack.pl/2020/02/27/nieskategoryzowane/czym-jest-protokol-smbv1-i-dlaczego-powinienes-go-wylaczyc/>
- <https://learn.microsoft.com/en-us/mem/intune/protect/security-baseline-settings-mdm-all?pivots=mdm-november-2021>
- <https://learn.microsoft.com/en-us/mem/intune/apps/apps-win32-prepare>
- <https://cywar.hackeru.com/login>
- <https://twitter.com/hivesystems/status/1499806942897790977?ref_src=twsrc%5Etfw%7Ctwcamp%5Etweetembed%7Ctwterm%5E1499806942897790977%7Ctwgr%5Ed61f5e417a873ceb0a43e15b17bd7dd3414a672e%7Ctwcon%5Es1_&ref_url=https%3A%2F%2Fwww.cnbc.com%2F2022%2F03%2F20%2Fstudy-if-your-passwords-are-less-than-8-characters-long-change-them.html>
- <https://www.gry-online.pl/hardware/tak-szybko-mozna-zlamac-twoje-haslo-w-2022-roku/z22166c>
- <https://pl.wikipedia.org/wiki/RSA_(kryptografia)>
- <https://www.computerweekly.com/news/252491755/EU-moves-closer-to-encryption-ban-after-Austria-France-attacks>
- <https://sekurak.pl/rozwiazanie-konkursu-zlam-sekurakowe-hasla-prezentujemy-rowniez-metody-lamania-hasel-uzyte-przez-zwyciezcow-writeupy/>
- <https://www.karh.pl/prawo-karne-gospodarcze/dzialanie-na-szkode-spolki-art-296-kk/>
- <https://www.youtube.com/watch?v=Qc2CleXFHoQ&list=PL5oyXP-xEiGCuX3ddKYcXZ5KVXlOYBcMw&ab_channel=Office365Concepts>
- <https://askme4tech.com/how-enable-bitlocker-group-policy>
- <https://etcher.balena.io/>
- <https://www.pingcastle.com/>
- <https://learn.microsoft.com/en-us/windows-server/storage/file-server/troubleshoot/detect-enable-and-disable-smbv1-v2-v3?tabs=server>
- <https://kb.iu.edu/d/aumn>
- <https://woshub.com/how-to-disable-netbios-over-tcpip-and-llmnr-using-gpo/>
- <https://techcommunity.microsoft.com/t5/windows-server-for-it-pro/force-users-to-change-their-ad-password/m-p/2207001>
- <https://www.howtogeek.com/123646/htg-explains-what-the-windows-event-viewer-is-and-how-you-can-use-it/>
- <https://www.varonis.com/blog/the-difference-between-active-directory-and-ldap/>
- <https://www.varonis.com/blog/kerberos-authentication-explained/>
- <https://docs.microsoft.com/en-us/windows-server/get-started/2016-edition-comparison>
- <https://docs.microsoft.com/en-us/windows-server/get-started/installation-and-upgrade>
- <https://docs.microsoft.com/en-us/windows-server/get-started/system-requirements>
- <https://docs.microsoft.com/en-us/windows-server/identity/ad-ds/plan/security-best-practices/implementing-least-privilege-administrative-models>
- <https://gs.statcounter.com/os-version-market-share/windows/desktop/worldwide>
- <https://attack.mitre.org/techniques/T1557/001/>
- <https://root-servers.org/> (oryginalny zapis bez schematu: `root-servers.org`)
