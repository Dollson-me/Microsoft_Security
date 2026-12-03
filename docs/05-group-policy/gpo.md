# Group Policy Objects, przetwarzanie i Preferences

GPO to zbiór ustawień zasad komputerów i użytkowników zarządzanych centralnie. GPMC (`gpmc.msc`) tworzy, edytuje, linkuje i raportuje polityki. GPO składa się z obiektu katalogowego oraz danych SYSVOL. Computer Configuration działa względem obiektu komputera (startup i okresowe odświeżanie); User Configuration względem użytkownika (logon i odświeżanie). Policies wymuszają konfigurację; Preferences konfigurują zasoby, np. mapowanie dysków, i mogą pozostawiać efekt po usunięciu (tattooing). Preferencje mogą pozwalać użytkownikowi zmienić ustawienie, ale kolejne odświeżenie może je przywrócić. Item-level targeting (uzupełnienie) zawęża stosowanie preference.

## Kolejność LSDOU
Local → Site → Domain → OU (od rodzica do dziecka). Zwykle ostatnia zastosowana zasada ma pierwszeństwo; link order 1 ma najwyższy priorytet w danym kontenerze. Block Inheritance blokuje dziedziczone linki, ale nie Enforced. Enforced zabezpiecza przed nadpisaniem sprzecznych ustawień przez GPO niższego poziomu. Security Filtering ogranicza stosowanie GPO do obiektów z Read i Apply Group Policy; WMI filter (uzupełnienie) może uzależnić zastosowanie od właściwości systemu. Nie da się linkować GPO bezpośrednio do grupy; linkuj site/domain/OU i filtruj grupą.

Default Domain Policy zawiera standardowe polityki kont (password, lockout, Kerberos); Default Domain Controllers Policy dotyczy DC (user rights, security options). Zalecane osobne GPO dla nowych ustawień. Group Policy Management Editor: Software Settings (dystrybucja), Windows Settings (scripts/security), Administrative Templates (registry-based policies). Restricted Groups: Members definiuje wymagany skład grupy i może usuwać nieujętych członków; Member Of nakazuje członkostwo w innych grupach. Logon/logoff scripts (.bat, .ps1, .vbs) działają dla użytkownika, startup/shutdown dla komputera. ADMX/ADML to definicje szablonów i język; starsze ADM importuje się inaczej.

## Ścieżki konfiguracji
| Cel | Ścieżka od User lub Computer Configuration > Policies |
|---|---|
| Blokada Control Panel | User > Administrative Templates > Control Panel > Prohibit access to Control Panel and PC settings |
| Blokada CMD | User > Administrative Templates > System > Prevent access to the command prompt |
| Blokada regedit | User > Administrative Templates > System > Prevent access to registry editing tools |
| Recycle Bin | User > Administrative Templates > Desktop > Remove Recycle Bin icon from desktop |
| Logon script | User > Windows Settings > Scripts (Logon/Logoff) |
| Restricted Groups | Computer > Windows Settings > Security Settings > Restricted Groups |
| Password / Lockout | Computer > Windows Settings > Security Settings > Account Policies |
| Audit | Computer > Windows Settings > Security Settings > Local Policies > Audit Policy |

```cmd
gpupdate
gpupdate /force
gpresult /r
rsop
```
`gpupdate` odświeża polityki; `/force` wymusza ponowne stosowanie; `gpresult` pokazuje wynikową konfigurację; `rsop` to Resultant Set of Policy (`rsop.msc`). Część zasad wymaga restartu lub nowej sesji.

## Dodatkowe zadanie – dziewięć ustawień
1. Włącz złożoność hasła.
2. Minimalna długość 8 znaków.
3. Historia 10 haseł.
4. Maksymalny wiek 180 dni.
5. Blokada po 3 błędnych próbach.
6. Ostrzeżenie o wygaśnięciu 7 dni wcześniej (Interactive logon: Prompt user to change password before expiration).
7. Interactive logon: Message title – `SYSTEM TELEINFORMATYCZNY „HackerU”`.
8. Interactive logon: Message text – `Witamy na szkoleniu z Windows Server 2016`.
9. Zabroń dostępu do edytora rejestru dla wszystkich użytkowników w zamierzonym zakresie.

Uwaga: są to wartości kursowe, nie uniwersalny standard produkcyjny. Blokada narzędzia GUI nie jest granicą bezpieczeństwa.

[Powrót do działu](index.md) · [Laboratoria](../labs/index.md) · [Polecenia](../reference/commands.md)

## WMI filters, Group Policy Modeling i Results
WMI filter sprawdza właściwości systemu za pomocą WQL. Przykład celu: Windows 7/8 x64, warunki dotyczące Version, ProductType (stacja robocza) i OSArchitecture. Nie potwierdzono każdego znaku zapytania WQL ze slajdu, dlatego nie podano go jako oryginalnego kodu. Przypnij filtr do GPO w GPMC. Group Policy Modeling symuluje wynik dla wybranego użytkownika i komputera; Group Policy Results zbiera rzeczywiste dane RSoP. Troubleshooting: sprawdź zasięg linku, Security Filtering, WMI, replikację, uprawnienia i logi GroupPolicy.
