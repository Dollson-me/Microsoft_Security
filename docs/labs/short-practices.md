# Short practices i zadania dodatkowe

## Working with CMD
10–15 minut, lokalny administrator. Przejdź do C:\Program Files, następnie My Documents, stwórz test, wyświetl zawartość, wejdź do test, stwórz me i przenieś me do Program Files. Dodatkowe rozwiązanie (Documents może mieć inną nazwę/ścieżkę):
```cmd
cd /d "C:\Program Files"
cd /d "%USERPROFILE%\Documents"
mkdir test
dir
cd test
mkdir me
move me "C:\Program Files\me"
```

## IPAM – zadanie domowe
IP Address Management centralizuje inwentaryzację, planowanie, monitoring i zarządzanie adresacją, DNS, DHCP; wspomaga wykrywanie konfliktów, historię dzierżaw i delegowanie administracji. Przygotuj opis funkcji oraz przykład infrastruktury ze scope, rezerwacjami i adresami statycznymi.

## Zadanie GPO z zajęć
[Dziewięć wymagań GPO z Riseup](../05-group-policy/gpo.md#dodatkowe-zadanie--dziewięć-ustawień).

## Ćwiczenie mapowania dysków
```cmd
net use x: \\10.0.0.1\Dane
net use y: \\10.0.0.1\Kopie
net use z: \\10.0.0.1\Programy
```

## Weryfikacja
Dla mapowania sprawdź `net use`, a dla GPO `gpresult /r`. Dla IPAM opisz różnicę między zakresem DHCP a pełną inwentaryzacją IP.
