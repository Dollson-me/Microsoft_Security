# MS-10-LS1 — Hardening LLMNR, NetBIOS, & SMB

## Cel
Ograniczenie legacy name resolution i wymuszenie SMB signing w domenie.

## Task 1 — Disable NetBIOS
1. Server1 > Ethernet / Network Connections.
2. Prawy klik adaptera > Properties.
3. IPv4 > Properties > Advanced.
4. WINS > Disable NetBIOS over TCP/IP > OK. Powtórz w wymaganym zakresie urządzeń, po ocenie zgodności.

## Task 2 — Disable LLMNR
1. Server1 > GPMC.
2. Group Policy Objects > New `LLMNR Disabled`.
3. Edit.
4. Computer Configuration > Policies > Administrative Templates > Network > DNS Client.
5. Turn off multicast name resolution > Enabled.
6. Link GPO do domeny (w części instrukcji Cyber.com; rzeczywista cyber.local).

## Task 3 — SMB Signing
1. Group Policy Objects > New `SMB Signing Enabled`.
2. Edit.
3. Computer Configuration > Policies > Windows Settings > Security Settings > Local Policies > Security Options.
4. Microsoft network server: Digitally sign communications (always) i Microsoft network client: Digitally sign communications (always) > Enabled.
5. Link do domeny cyber.local; `gpupdate /force`.

## Uzupełniająca weryfikacja
```powershell
Get-SmbClientConfiguration | Select-Object RequireSecuritySignature, EnableSecuritySignature
Get-SmbServerConfiguration | Select-Object RequireSecuritySignature, EnableSecuritySignature
```
Wynik RequireSecuritySignature True w zamierzonym zakresie; sprawdź skutki dla starszych klientów. Celem jest hardening, nie wykonanie ataku relay. NetBIOS i LLMNR są odrębnymi mechanizmami.

## Powiązane zagadnienia

- [Security Policies & Authentication](../10-security-policies-authentication/index.md)
- [Rejestr poleceń](../reference/original-commands.md)
- [Indeks laboratoriów](index.md)
