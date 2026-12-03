# NTLM, Kerberos i ochrona poświadczeń

NTLM (New Technology LAN Manager) to rodzina protokołów challenge-response używana przed Kerberos i nadal w scenariuszach zgodności (workgroup, dostęp po IP, brak możliwości Kerberos). Hasło nie jest wysyłane wprost: serwer wydaje challenge, klient oblicza odpowiedź na podstawie sekretu/hasza; dla kont domenowych serwer przekazuje walidację do DC, który weryfikuje odpowiedź z materiałem przechowywanym w AD. NTLMv1 i v2 różnią się sposobem obliczania odpowiedzi; nie mylić NT hash z NetNTLM challenge-response. SAM (Security Account Manager) przechowuje lokalne hasze, NTDS.dit dane katalogowe, LSASS (Local Security Authority Subsystem Service, `%WINDIR%\system32\lsass.exe`) obsługuje uwierzytelnianie i politykę bezpieczeństwa. Pass-the-Hash używa posiadanego hasza NT jako materiału uwierzytelniającego bez odzyskania hasła; jest zagrożeniem dla ponownie używanych poświadczeń i kont uprzywilejowanych. Ochrona: unikalne hasła lokalne (LAPS), ograniczenie NTLM, Credential Guard, separacja kont admin, monitoring logowań.

Kerberos to domyślny protokół uwierzytelniania AD, port TCP/UDP 88. KDC (Key Distribution Center) obejmuje Authentication Service (AS) i Ticket Granting Service (TGS). AS-REQ zawiera identyfikator i zwykle preauthentication z timestampem zaszyfrowanym kluczem pochodzącym z hasła, nie wysyła samego hasła. AS-REP daje TGT oraz klucz sesyjny; TGT jest chroniony kluczem krbtgt. Klient wysyła TGS-REQ z TGT, authenticator i SPN docelowej usługi; TGS zwraca service ticket zaszyfrowany kluczem usługi, klient wysyła AP-REQ do serwera, który weryfikuje bilet i może zwrócić AP-REP. Autoryzacja zależy od ACL i danych tożsamości, nie samego posiadania biletu. Czas, prawidłowy DNS i SPN są krytyczne; `klist` (uzupełnienie) pokazuje cache biletów. NTLM fallback nie jest gwarantowany, zależy od ustawień.
```mermaid
sequenceDiagram
 participant C as Client
 participant K as KDC (AS/TGS)
 participant F as File Server
 C->>K: AS-REQ
 K->>C: AS-REP (TGT)
 C->>K: TGS-REQ (TGT + SPN)
 K->>C: TGS-REP (service ticket)
 C->>F: AP-REQ (service ticket)
 F-->>C: AP-REP / access decision
```
Uwaga techniczna: skrót nie jest matematycznie unikalny (kolizje), a NTLM challenge-response nie jest szyfrowaniem transmisji. Weryfikuj nazwę protokołu w zdarzeniach i nie zakładaj, że każdy dostęp domenowy używa Kerberos.

[Powrót do działu](index.md) · [Laboratoria](../labs/index.md) · [Polecenia](../reference/commands.md)
