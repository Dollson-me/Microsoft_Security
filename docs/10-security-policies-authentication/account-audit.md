# Account policies, Local Security Policies i Audit

Zasada least privilege wymaga przydzielania minimalnych praw. Oddziel konto standardowe od administracyjnego; wyłącz nieużywane konta po weryfikacji, deleguj role, ogranicz logowanie administratorów na stacjach niższego zaufania (tiering/privileged access model). Nie wyłączaj ostatniego konta odzyskiwania. Konta Administrator i Guest, grupy Domain Admins i Enterprise Admins mają różny zakres; nie nadawaj DA zwykłym pracownikom.

Password Policy (GPO na poziomie domeny dla kont domenowych): Enforce password history, Maximum password age, Minimum password age, Minimum password length, Password must meet complexity requirements, Store passwords using reversible encryption (wyłącz). Account Lockout Policy: threshold (liczba błędnych prób), duration (czas), reset counter after (okno resetu licznika). Threshold 0 oznacza brak blokady, duration 0 wymaga odblokowania przez administratora. Fine-grained password policy (uzupełnienie) pozwala stosować różne polityki do użytkowników/grup globalnych. Historyczne wartości kursowe nie są aktualnym uniwersalnym baseline.

Local Policies obejmują User Rights Assignment (Allow/Deny log on locally, access this computer from network, RDP), Security Options (Rename administrator, Interactive logon: Don't display last signed-in, komunikat logowania). Deny log on locally wygrywa z Allow log on locally, ale nie oznacza automatycznego zakazu każdego typu logowania. Rename zmienia nazwę, nie SID. Interactive logon nie jest wyłącznie logowaniem fizycznym (typy sesji są rozróżniane). Polityka dostępu sieciowego nie blokuje automatycznie całego ruchu poza ping.

Audit Policy kontroluje logowanie Success/Failure: account logon, account management, directory service access, logon events, object access, policy change, privilege use, process tracking, system events. Advanced Audit Policy Configuration daje granularne podkategorie. Dla file system audit potrzebna jest odpowiednia polityka oraz SACL na obiekcie. Event Viewer > Windows Logs > Security > Filter Current Log. 4624 udane logowanie, 4625 nieudane logowanie, 4663 dostęp do obiektu (wymaga audytu); konto domenowe może mieć dodatkowe logi na DC (np. 4771, 4776). Sprawdzaj Subject, TargetUserName, LogonType, ObjectName, AccessMask, czas i host. Różne zdarzenia nie muszą powstać na tym samym urządzeniu.
```powershell
Get-WinEvent -LogName Security | Where-Object {$_.Id -eq 4624}
Get-WinEvent -LogName Security | Where-Object {$_.Id -eq 4625}
Get-WinEvent -LogName System -MaxEvents 100
Get-WinEvent -ListLog *
```
Dalsze zabezpieczenia: monitoring usług, aktualizacje, usuwanie zbędnych usług, dezaktywacja nieaktywnych kont, kontrola fizycznego dostępu, szyfrowanie EFS/BitLocker i planowanie udostępniania plików. Fizyczne środki obejmują ograniczenie dostępu do serwerowni, zabezpieczenie boot i nośników. Odczyt logów należy uzupełniać synchronizacją czasu, centralnym zbieraniem i retencją.

[Powrót do działu](index.md) · [Laboratoria](../labs/index.md) · [Polecenia](../reference/commands.md)
