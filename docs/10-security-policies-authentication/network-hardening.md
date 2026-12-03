# Network hardening – LLMNR, NetBIOS, SMB signing

Hardening redukuje attack surface przez ograniczenie zbędnych usług, funkcji i protokołów. LLMNR (Link-Local Multicast Name Resolution, UDP/TCP 5355) jest mechanizmem rozwiązywania nazw lokalnych w przypadku braku odpowiedzi DNS. NBT-NS (NetBIOS Name Service, UDP 137) także rozwiązuje nazwy lokalnie, NetBIOS datagram UDP 138, session TCP 139. Fałszywa odpowiedź może skierować klienta do nieprawidłowego hosta i wywołać próbę NTLM authentication. SMB relay przekazuje uwierzytelnienie do innego serwisu, jeżeli nie wymaga on odpowiednich zabezpieczeń. SMB signing wymusza podpis komunikatów i ogranicza możliwość relay do SMB; nie rozwiązuje każdego wariantu relay. Wyłącz legacy name resolution po sprawdzeniu zależności, wymuś SMB signing po testach, usuń SMB1, segmentuj sieć, ogranicz NTLM i monitoruj próby uwierzytelniania.

GUI NetBIOS: `ncpa.cpl` > Ethernet Properties > IPv4 Properties > Advanced > WINS > Disable NetBIOS over TCP/IP. LLMNR: GPO Computer Configuration > Policies > Administrative Templates > Network > DNS Client > Turn off multicast name resolution = Enabled. SMB signing: Computer Configuration > Policies > Windows Settings > Security Settings > Local Policies > Security Options > Microsoft network client: Digitally sign communications (always) oraz Microsoft network server: Digitally sign communications (always) = Enabled. Wersje opisów GUI mogą mieć "signed" zamiast "sign". Wyłączenie SMB1 przez cmdlet:
```powershell
Disable-WindowsOptionalFeature -Online -FeatureName SMB1Protocol
Get-ItemProperty HKLM:\SYSTEM\CurrentControlSet\Services\LanmanServer\Parameters | ForEach-Object {Get-ItemProperty $_.pspath}
```
Oryginalna konfiguracja NetBIOS i weryfikacja WMIC znajduje się w rejestrze poleceń; WMIC jest narzędziem historycznym. PingCastle analizuje konfigurację AD i ryzyka. Defense in depth – wiele niezależnych warstw zabezpieczeń (tożsamość, host, sieć, aplikacje, dane i monitoring).

[Powrót do działu](index.md) · [Laboratoria](../labs/index.md) · [Polecenia](../reference/commands.md)
