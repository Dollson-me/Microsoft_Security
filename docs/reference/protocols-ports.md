# Protocols & Ports

| Protokół | Port / transport | Rola |
|---|---|---|
| DNS | 53 TCP/UDP | Rozwiązywanie nazw, transfer stref TCP |
| DHCPv4 | 67/68 UDP | DORA, dzierżawy |
| Kerberos | 88 TCP/UDP | Uwierzytelnianie biletami |
| LDAP | 389 TCP/UDP | Katalog / CLDAP |
| LDAPS | 636 TCP | LDAP w TLS |
| Global Catalog | 3268/3269 TCP | Wyszukiwanie w lesie / TLS |
| SMB | 445 TCP | Udziały i transport niektórych RPC |
| NetBIOS | 137 UDP/TCP, 138 UDP, 139 TCP | Historyczne nazwy i sesje |
| LLMNR | 5355 UDP/TCP | Rozwiązywanie nazw w lokalnym segmencie |
| RDP | 3389 TCP/UDP | Pulpit zdalny |
| WinRM | 5985/5986 TCP | WS-Man HTTP/HTTPS |
| RPC | 135 TCP i dynamiczne porty | Endpoint mapper i usługi RPC |
| NTP | 123 UDP | Synchronizacja czasu |
| HTTP/HTTPS | 80/443 TCP | WWW |
| FTP | 21 TCP; 20 TCP dla aktywnego data channel | Transfer plików |
| Telnet | 23 TCP | Nieszyfrowany terminal |
| TFTP | 69 UDP (żądanie początkowe) | Prosty transfer plików |
| ICMP | Bez portu TCP/UDP | Diagnostyka IP, echo |

Tabela jest uzupełnieniem referencyjnym; porty mogą zależeć od konfiguracji. NTLM to mechanizm uwierzytelniania przenoszony w innych protokołach, nie odrębna usługa z własnym portem.
