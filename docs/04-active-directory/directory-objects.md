# AD DS – obiekty, usługi i zarządzanie

Identification określa deklarowaną tożsamość, Authentication potwierdza ją, Authorization rozstrzyga dostęp do zasobu. AD DS przechowuje obiekty w bazie NTDS.dit, replikuje dane między DC odpowiedniej domeny, weryfikuje tożsamości i wspiera autoryzację poprzez grupy i ACL. LDAP służy do odczytu i modyfikacji katalogu; ADUC (Active Directory Users and Computers), AD Administrative Center, Active Directory Domains and Trusts, AD Sites and Services oraz ADSI Edit to konsole katalogowe. Global Catalog zawiera pełne dane własnej domeny oraz częściowy zestaw atrybutów obiektów innych domen lasu. Site odwzorowuje fizyczną topologię IP: definiuje się sites, subnets, site links i koszty, aby klient znajdował odpowiedni DC i kontrolować replikację. OU (Organizational Unit) to logiczny kontener użytkowników, komputerów, grup i zagnieżdżonych OU, służy delegowaniu administracji i linkowaniu GPO. CN oznacza common name, DN distinguished name – pełna ścieżka, np. `CN=test3,CN=Users,DC=cyber,DC=local`.

## Certyfikaty i usługi AD
Certyfikat cyfrowy wiąże publiczny klucz z tożsamością; CA podpisuje certyfikat, umożliwiając weryfikację. AD CS zarządza cyklem życia certyfikatów i PKI. AD FS zapewnia federację tożsamości; AD LDS usługi katalogowe aplikacji bez pełnej domeny; AD RMS ochronę praw do informacji (historyczny kontekst). Role AD DS i DNS są podstawą labów.

## Użytkownicy, profile i grupy
User object zawiera atrybuty imienia, nazwiska, logon name, UPN, sAMAccountName, działu, opisu, grup i profilu. Hasło musi odpowiadać efektywnej polityce (klasyczny wymóg trzech kategorii znaków i nieużywania nazwy użytkownika). Opcje: User must change password at next logon, User cannot change password, Password never expires, Account is disabled. Roaming profile przechowuje profil na serwerze i synchronizuje przy logowaniu/wylogowaniu. Folder Redirection przekierowuje Desktop/Documents do udziału. Home folder to ścieżka zasobów użytkownika.

| Typ grupy | Znaczenie |
|---|---|
| Security | Nadawanie praw i ACL |
| Distribution | Dystrybucja poczty, nie ACL |
| Global | Członkowie głównie z jednej domeny, przypisania w zaufanych domenach |
| Domain Local | Dostęp do zasobów w swojej domenie, członkowie z domen zaufanych |
| Universal | Członkowie z wielu domen lasu |

Grupuj konta według roli, nadawaj prawa grupom zamiast pojedynczym użytkownikom (AGDLP: Accounts → Global → Domain Local → Permissions). Computer object identyfikuje maszynę, jej właściwości i konto zaufania. Domyślne `Users` i `Computers` są kontenerami CN, nie OU. Tworzenie w ADUC: prawy klik na domenie > New > Organizational Unit; na OU > New > User/Group/Computer. Właściwości grupy > Members > Add > Check Names. Kopiowanie konta jako szablonu zachowuje wybrane atrybuty i członkostwo, nie hasło ani unikalny SID.

[Powrót do działu](index.md) · [Laboratoria](../labs/index.md) · [Polecenia](../reference/commands.md)
