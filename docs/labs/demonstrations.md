# Demonstracje

## MS-02-D1 — Server Promotion
Zainstaluj rolę AD DS przez Server Manager > Add Roles and Features, następnie Promote this server to a domain controller. Wybierz Add a new forest, podaj nazwę domeny, ustaw DSRM, przejdź przez DNS, NetBIOS, Paths, Review Options i Prerequisites Check. Uruchom instalację, po restarcie sprawdź ADUC oraz DNS. Szczegóły: [konfiguracja domeny](ms-02-ls2.md).

## MS-03-D1 — Forward & Reverse Lookups
Forward lookup przekształca FQDN na IP (A/AAAA), reverse lookup IP na nazwę (PTR). W DNS Manager sprawdź Forward Lookup Zones i Reverse Lookup Zones, rekordy oraz powiązanie adresu z właściwą strefą odwrotną. Wykonaj zapytania `nslookup` dla hosta i dla jego adresu. [Konfiguracja DNS](ms-03-ls1.md).

## MS-06-D1 — DHCP Starvation Attack
Demonstracja ma pokazać wyczerpanie puli DHCP w wyniku nadmiernej liczby pozornych klientów, co może uniemożliwić legalnym urządzeniom uzyskanie adresu. Narzędzie kursowe: Yersinia. Nie zamieniono celu demonstracji na inne ćwiczenie. Nie odtworzono sekwencji wywołującej zakłócenie. Obserwacje: gwałtowny wzrost DISCOVER/REQUEST, zajęcie scope, brak dostępnych dzierżaw, adresy APIPA u klientów. Ochrona: DHCP snooping, rate limiting, kontrola dostępu do portów, monitoring dzierżaw. [DHCP](../06-dhcp/dhcp.md).
