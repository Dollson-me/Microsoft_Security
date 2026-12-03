# Windows Client – środowisko i administracja

Windows Client jest systemem przeznaczonym do pracy użytkownika końcowego, a Windows Server dostarcza usługi i zarządza zasobami przedsiębiorstwa. Windows 1.0 wydano w 1985 r.; Windows 7 w 2009, Windows 10 w 2015. Windows Vista, 7, 8, 10, 11 stanowią kolejne generacje klienta. Windows 7 utracił zwykłe wsparcie 14.01.2020; historyczne wersje są przydatne do badań w izolacji. Historyczne udziały rynku: podręcznik podaje 26% Windows 7 i 57% Windows 10; slajdy podają ok. 69% Windows 10 i 26% Windows 11. Nie są to dane bieżące.

## Narzędzia systemowe
| Narzędzie | Funkcja |
|---|---|
| Control Panel / Settings | Konfiguracja systemu, sieci, aplikacji i zabezpieczeń |
| System Properties (`sysdm.cpl`) | Nazwa hosta, domena/workgroup, zdalny dostęp |
| Computer Management (`compmgmt.msc`) | Zbiorcza konsola zarządzania, lokalne konta, dyski, usługi |
| Device Manager | Sprzęt, sterowniki, włączanie/wyłączanie urządzeń |
| Event Viewer (`eventvwr`) | Logi Application, System, Security, kanały usług; filtrowanie i eksport |
| Windows Firewall (`wf.msc`) | Reguły portów, protokołów, adresów oraz aplikacji |
| `winver`, `systeminfo` | Wersja OS i szczegóły hosta |
| `msconfig` | Opcje rozruchu, usługi i narzędzia |
| `tpm.msc` | Stan modułu TPM |
| `psr` | Rejestrator kroków odtwarzających problem |
| `ncpa.cpl` | Ustawienia interfejsów |
| MMC | Microsoft Management Console, kontener przystawek administracyjnych |

Oryginalny zapis `devmgmt.dsc` jest błędny; poprawnie `devmgmt.msc`. Tryb odzyskiwania: przytrzymanie Shift przy Restart. Dodatkowe funkcje systemu: Control Panel > Programs > Turn Windows features on or off. GodMode: utwórz folder `GodMode.{ED7BA470-8E54-465E-825C-99712043E01C}`. Jest to katalog skrótów do konfiguracji, nie zwiększa uprawnień.

## Instalacja i konserwacja
ISO, instalacja, wybór wersji Pro (lub Enterprise), partycje, pierwsze konto lokalne / Microsoft. Aktualizacje usuwają błędy i podatności oraz dodają funkcje; w domenie można centralnie zarządzać ich instalacją. Backup to kopia danych/systemu na wypadek awarii, uszkodzenia lub ransomware. Sprawdzaj odtwarzanie, nie tylko obecność kopii. Guest Additions to sterowniki wewnątrz VM, Extension Pack to odrębny dodatek na hoście. Devices > Insert Guest Additions CD image > uruchom instalator w gościu > restart; zmiana rozmiaru okna pozwala sprawdzić sterownik grafiki. W kursie także udostępniony schowek, drag-and-drop, seamless mode, poprawa wydajności. Host key w VirtualBox zależy od hosta; notatki podają prawy Ctrl+F (fullscreen), prawy Ctrl+C (scaled mode).

## Funkcje bezpieczeństwa klienta
BitLocker szyfruje wolumin; UAC (User Account Control) kontroluje podnoszenie uprawnień; Microsoft Defender Antivirus obejmuje real-time protection, cloud-delivered protection, okresowe skanowanie. Exploit Guard to mechanizmy ograniczające ataki (ASR, network protection, controlled folder access, exploit protection). Application Guard izolował przeglądanie w odseparowanym środowisku. Defender ATP (historyczna nazwa rozwiązania EDR) wykorzystuje czujniki behawioralne, analitykę chmurową i threat intelligence (TTP) do wykrywania i alertowania. Controlled Folder Access ogranicza modyfikację chronionych folderów przez nieufne aplikacje. Nie należy traktować tego jako zamiennika kopii zapasowych.

[Powrót do działu](index.md) · [Laboratoria](../labs/index.md) · [Polecenia](../reference/commands.md)
