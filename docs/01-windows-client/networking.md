# Adresacja i sieci maszyn wirtualnych

## IPv4 i podział adresu
IPv4 to 32-bitowy adres zapisany jako cztery oktety (każdy 0–255), np. `192.168.26.1`. Maska podsieci oddziela część sieciową od hosta. Historyczny podział klasowy:

| Klasa | Zakres | Maska | Prefiks |
|---|---|---|---|
| A | 1.0.0.0–126.255.255.255 | 255.0.0.0 | /8 |
| B | 128.0.0.0–191.255.255.255 | 255.255.0.0 | /16 |
| C | 192.0.0.0–223.255.255.255 | 255.255.255.0 | /24 |

RFC 1918 rezerwuje prywatne zakresy `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`. Nie są globalnie routowane. NAT tłumaczy adresy (często również porty), umożliwiając współdzielenie publicznego IP. Brama domyślna przekazuje pakiety do sieci innych niż lokalna; może być routerem, serwerem, firewallem lub proxy. Serwer zwykle ma stabilny adres statyczny; DHCP automatycznie rozdziela adresy, maskę, bramę i DNS. DNS odwzorowuje nazwy na adresy.

## VirtualBox – tryby kart
| Tryb | Komunikacja | Zastosowanie |
|---|---|---|
| NAT | Gość inicjuje połączenia na zewnątrz; domyślnie odrębny NAT dla każdej VM | Pobranie aktualizacji |
| NAT Network | Wspólna sieć NAT, unikalne adresy VM, komunikacja między gośćmi | Wielomaszynowy lab z wyjściem |
| Bridged | Karta VM podłączona logicznie do fizycznej sieci | Host równorzędny w LAN |
| Internal Network | Tylko VM na tym samym nazwanym segmencie | Izolowany lab domenowy |

**Uwaga techniczna:** NAT zwykle umożliwia połączenia wychodzące również do LAN hosta, jeżeli routing i firewall na to pozwalają. NAT Network nie oznacza automatycznie dostępności gościa z hosta. Tryb Host-only (uzupełnienie) pozwala na komunikację z hostem bez bezpośredniego wyjścia do LAN. Klasy adresowe są historyczne; stosuje się CIDR.

## Dwa warianty adresacji szkoleniowej
| Host | Laboratoria MS-01/MS-02 | Wariant Riseup |
|---|---|---|
| Server1 / DC01 | 10.0.0.1 | 10.0.0.1 |
| Server2 / DC02 | 10.0.0.2 | 10.0.0.2 |
| Client7 | 10.0.0.3 | 10.0.0.4 |
| Client10 | 10.0.0.4 | 10.0.0.3 |

Maska /24, DNS domenowy 10.0.0.1. W izolowanym segmencie nie trzeba ustawiać bramy, jeśli nie istnieje router. Nie łącz wariantów adresacji.

## Konfiguracja GUI
Control Panel > Network and Internet > Network and Sharing Center > Change adapter settings > Ethernet/Wi-Fi > Properties > Internet Protocol Version 4 (TCP/IPv4) > Properties > Use the following IP address. Wpisz IP, maskę, bramę (jeśli istnieje) i DNS, potwierdź OK. `ncpa.cpl` otwiera listę kart. APIPA (169.254.0.0/16) to mechanizm samodzielnego przydzielania adresu przy niedostępności DHCP. GNS3 emuluje urządzenia sieciowe Cisco/Juniper i łączy je z VM.

### Oryginalne polecenia konfiguracji
```cmd
Netsh Interface IP Set Address "Połączenie lokalne" static 192.168.2.5 255.255.255.0 192.168.2.1
Netsh Interface IP Set Dns "Połączenie lokalne" static 194.204.159.1
Netsh Interface IP Set Address "Połączenie lokalne" DHCP
Netsh Interface IP Set Dns "Połączenie lokalne" DHCP
```
Pierwsze ustawia IP, maskę i gateway, drugie DNS; pozostałe przywracają dynamiczne ustawienia. Nazwa interfejsu musi odpowiadać rzeczywistej nazwie połączenia. Nie wykonuj na zdalnym interfejsie bez dostępu konsolowego.

[Powrót do działu](index.md) · [Laboratoria](../labs/index.md) · [Polecenia](../reference/commands.md)
