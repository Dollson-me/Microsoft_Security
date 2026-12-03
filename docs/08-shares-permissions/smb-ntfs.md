# SMB, UNC, udziały i NTFS Permissions

SMB (Server Message Block) to protokół współdzielenia plików, drukarek i innych zasobów (TCP 445, starszy NetBIOS TCP 139). Samba jest implementacją SMB dla systemów Unix/Linux; SMB1 jest historyczny i podatny, SMB2/3 mają ulepszenia, SMB3 wspiera szyfrowanie. SMB może uwierzytelniać za pomocą Kerberos lub NTLM. UNC ma postać `\\server\share\optional\path` (server, share, dalsza ścieżka). Udziały administracyjne np. `C$`, `D$`, `ADMIN$`; DC posiada `SYSVOL`, `NETLOGON`. `$` ukrywa udział w zwykłym przeglądaniu, ale nie chroni go. Użytkownik może użyć bezpośredniej ścieżki, jeśli ma prawa.

| Share permissions | NTFS permissions |
|---|---|
| Full Control – pełny dostęp do udziału | Full Control – także zarządzanie ACL |
| Change – odczyt/zapis/usuwanie | Modify – odczyt/zapis/usuwanie |
| Read – odczyt | Read & Execute, List Folder Contents, Read, Write |

NTFS (New Technology File System) wspiera ACL, dziedziczenie, auditing, journaling, EFS i duże pliki; FAT/FAT32 jest prostszy i nie ma NTFS ACL, FAT32 ma limit pojedynczego pliku poniżej 4 GiB. Lokalnie obowiązuje NTFS ACL; przez SMB jednocześnie share i NTFS, efektywny dostęp nie może przekraczać żadnego z obu. DACL zawiera ACE Allow/Deny; SACL określa audyt. Explicit deny zwykle ma pierwszeństwo przed odpowiadającym allow; kolejność ACE i dziedziczenie mają znaczenie. Advanced Security Settings > Disable inheritance pozwala konwertować dziedziczone wpisy na jawne lub usunąć je. Effective Access sprawdza prawa konkretnego użytkownika. Przy testach zmieniaj konto i odśwież token; nie usuwaj dostępu SYSTEM/Administrators bez planu odzyskiwania.
```cmd
net share
net share shared=c:\share
net share c:\share /delete
net use z: \\servername\foldername persistent:yes
```
Ostatni wariant w oryginale ma brak `/` przed `persistent:yes`; poprawnie `net use z: \\servername\foldername /persistent:yes`. Polecenia mapowania kursowego:
```cmd
net use x: \\10.0.0.1\Dane
net use y: \\10.0.0.1\Kopie
net use z: \\10.0.0.1\Programy
```
GUI: właściwości folderu > Sharing > Advanced Sharing > Share this folder > Permissions; Security > Advanced > ACL. Map Network Drive w This PC; sprawdź dostęp po UNC. SMB signing chroni integralność i autentyczność ruchu, SMB encryption poufność; różne funkcje.

[Powrót do działu](index.md) · [Laboratoria](../labs/index.md) · [Polecenia](../reference/commands.md)
