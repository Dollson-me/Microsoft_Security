# Windows Server, domeny, lasy i role

Windows Server 2016 wydano we wrześniu 2016; kurs porównuje Server 2003, 2008, 2012, 2016 i 2019. Nowości 2016: Nano Server (mniejszy footprint), ReFS, AD FS v4 z OpenID Connect, Hyper-V hot-add virtual hardware, shielded VMs, multi-tenancy, PowerShell Direct. Architektura x64 pozwala adresować więcej pamięci niż 32-bit; 16 GB nie jest maksymalną przestrzenią x64. Windows Server 2016 ma Standard i Datacenter; prawa wirtualizacji Standard obejmują zwykle dwa środowiska OS przy pełnym licencjonowaniu hosta, Datacenter nieograniczoną liczbę; nie jest to techniczny limit tworzenia VM. Server Core nie ma pełnego Desktop Experience; Nano Server to odrębna minimalna opcja historyczna. Nie zakładaj możliwości przełączania Core/GUI po instalacji Server 2016.

## Workgroup i Domain
Workgroup to zdecentralizowany model, z lokalnymi kontami na każdej stacji. Domain centralizuje tożsamość, uwierzytelnianie i zarządzanie; klienci mogą znajdować się w różnych podsieciach przy prawidłowej łączności. Domain Controller (DC) uruchamia AD DS; usługi wspierające to LDAP, Kerberos, DNS i synchronizacja czasu. Serwery członkowskie dostarczają DHCP, pliki, pocztę itd. Forest jest granicą schematu, konfiguracji i zaufania; tree grupuje domeny o ciągłej przestrzeni nazw; root domain jest pierwszą domeną lasu. Child domain np. `students.cyber.com` pod `cyber.com`. Trust umożliwia uwierzytelnienie między domenami; nie nadaje automatycznie dostępu do każdego zasobu. One-way trust: domena ufająca przyjmuje tożsamości domeny zaufanej. Two-way trust działa w obie strony. Transitive trust rozciąga relację na kolejne domeny.
```mermaid
flowchart TD
  F[Forest] --> A[example.com]
  F --> B[cyber.com]
  A --> C[office.example.com]
  B --> D[students.cyber.com]
  A <--> B
```
## Role i funkcje
AD DS – baza obiektów i uwierzytelnienie; DNS – rozwiązywanie nazw, lokalizacja usług; DHCP – dynamiczna adresacja; File Server – udziały; GPMC to konsola zarządzania zasadami (feature, nie samodzielna rola). Server Manager (od 2012) zarządza rolami i zdalnymi serwerami. Manage > Add Roles and Features > Role-based or feature-based installation > wybierz serwer > role > features > potwierdzenie > Install. Rola jest zbiorem składników określających funkcję serwera. Windows Admin Center, RSAT, AD Administrative Center, ESXi, IIS, XAMPP, ManageEngine Desktop Central, Intune, JumpCloud, Jamf i Apple Business Essentials to narzędzia dodatkowe.

## Instalacja serwera
Windows Setup > Install now lub Repair your computer. Wybierz edycję i tryb Desktop Experience/Core, zaakceptuj licencję, Custom na pustym dysku albo zgodny Upgrade dla istniejącego systemu. Minimalne miejsce historycznie 32 GB (więcej zalecane); ustaw silne hasło Administrator. Guest Additions w VirtualBox. Konfiguracja Server Core za pomocą `sconfig`.

## AD DS i promocja
Po instalacji roli należy wykonać DC promotion: Server Manager > flaga powiadomień > Promote this server to a domain controller > Add a new forest (lub istniejąca domena) > nazwa > Domain Controller Options (DNS, GC, functional levels, DSRM password) > DNS Options > NetBIOS > Paths (NTDS, logs, SYSVOL) > Review > Prerequisites Check > Install > restart. DSRM pozwala na naprawę bazy katalogowej offline. W domenie użytkownik może domyślnie dołączyć określoną liczbę komputerów (typowo 10; atrybut ms-DS-MachineAccountQuota, nie bezpośrednio zwykła GPO). Stosuj osobne konto codzienne i administracyjne, deleguj tylko potrzebne prawa.

## Dołączenie komputera
Ustaw poprawny DNS domenowy i unikalny adres; zaloguj się jako lokalny administrator, `sysdm.cpl` > Computer Name > Change > Domain > `cyber.local`; podaj konto upoważnione do dołączenia, potwierdź komunikat Welcome, restart. Logowanie `CYBER\Administrator` lub UPN; lokalnie `.\nazwa`. Wypięcie: Change > Workgroup, autoryzacja i restart; dopiero po potwierdzeniu wycofania stacji rozważ usunięcie jej obiektu w ADUC. W przypadku drugiego serwera samo dołączenie nie oznacza promocji do DC.

[Powrót do działu](index.md) · [Laboratoria](../labs/index.md) · [Polecenia](../reference/commands.md)
