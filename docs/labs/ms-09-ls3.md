# MS-09-LS3 — Configuring Windows Firewall

## Cel
Wdrożenie reguły blokującej RDP do Client10 przez GPO i weryfikacja.

## Task 1 — Enable Remote Connection
1. Zaloguj Client10.
2. Control Panel > System and Security > System.
3. Remote settings > Allow remote connections; nadaj prawo odpowiedniemu kontu.
4. Na Server1 Remote Desktop Connection > Client10 > Connect. Potwierdź, że działa przed zmianą.
5. Disconnect z sesji (Start > Power > Disconnect).
6. Na kliencie uruchom Windows Firewall with Advanced Security jako administrator.
7. Inbound Rules; sprawdź Remote Desktop User Mode TCP-In, port 3389, Allow.

## Task 2 — Firewall Rule Policy Configuration
1. ADUC > cyber.local > New OU `RDP Restricted`.
2. Przenieś Client10 do tej OU.
3. GPMC > Group Policy Objects > New `RDP Restriction`.
4. Edit > Computer Configuration > Policies > Windows Settings > Security Settings > Windows Firewall with Advanced Security > Inbound Rules.
5. New Rule.
6. Port > Next.
7. TCP > Specific local ports `3389` > Next.
8. Block the connection > Next.
9. Profile: Domain, Private, Public (All) > Next.
10. Name `Custom RDP Rule` > Finish.
11. RDP Restricted OU > Link an Existing GPO.
12. Wybierz RDP Restriction > OK.

## Task 3 — Rule Verification
1. Na kliencie:
```cmd
gpupdate /force
```
2. `wf.msc` > Inbound Rules: Custom RDP Rule, Enabled Yes, Action Block, Profile All.
3. Na Server1 uruchom Remote Desktop Connection i ponów próbę. Oczekiwane niepowodzenie; nie blokuj własnego jedynego zdalnego kanału zarządzania.

## Dodatkowa weryfikacja
`gpresult /r` i `Test-NetConnection Client10 -Port 3389` (z Server1). Blokada TCP wystarcza do tego testu RDP; politykę UDP 3389 rozważ oddzielnie. W razie problemu sprawdź profil zapory, GPO i DNS.

## Powiązane zagadnienia

- [Microsoft Endpoint Security](../09-endpoint-security/index.md)
- [Rejestr poleceń](../reference/original-commands.md)
- [Indeks laboratoriów](index.md)
