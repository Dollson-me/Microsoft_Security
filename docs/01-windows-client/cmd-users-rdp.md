# CMD, lokalne konta i Remote Desktop

## CMD
Command Prompt jest interpreterem poleceń tekstowych Windows; historycznie wywodzi się z interfejsu DOS. Polecenia umożliwiają pracę na systemie plików i automatyzację batch. Ścieżka bezwzględna zaczyna się od dysku/korzenia; ścieżka względna jest interpretowana względem bieżącego katalogu.
```cmd
cd Users
cd ..
cd Windows\system32
cd c:\Windows\system32
dir
dir /A H
dir /O N
copy 1.txt 2.txt
move 1.txt Users\2.txt
mkdir MyFolder
rmdir MyFolder
rmdir /?
```
`dir` podaje zawartość, rozmiar i czas modyfikacji; `/A H` filtruje ukryte pliki, `/O N` sortuje po nazwie. `rmdir /S` usuwa drzewo katalogów, `/Q` przy `/S` nie pyta o potwierdzenie. `/?` otwiera pomoc. [Pełny katalog CMD](../reference/commands.md).

## Użytkownicy i grupy
Użytkownik jest podmiotem mającym tożsamość i zestaw uprawnień; grupa umożliwia nadawanie praw zbiorczo. Standard User wykonuje codzienne zadania, Administrator zarządza systemem, Guest to ograniczone konto (często wyłączone), `NT AUTHORITY\SYSTEM` to uprzywilejowana tożsamość systemowa usług. Groups: Administrators, Users, Guests. Konto standardowe może uruchomić instalator, ale instalacja systemowa wymaga eskalacji. Nie wszystkie wymienione typy to faktycznie cztery wbudowane konta. Computer Management > Local Users and Groups pozwala tworzyć, edytować i usuwać konta/grupy oraz zmieniać członkostwo.
```cmd
net user [name] [password] /ADD
net localgroup [name] /ADD
net localgroup [group name] [username] /ADD
net users
net user Robert 1Qazxsw2 /ADD
net localgroup "Restricted Users" /ADD
net localgroup "Restricted Users" Robert /ADD
```
Wartości haseł są historycznymi przykładami laboratoryjnymi, nie używaj ich w realnym środowisku. Przełączanie użytkownika przez Start > Switch user pozostawia poprzednią sesję.

## Zdalna kontrola
RDP (Remote Desktop Protocol) umożliwia graficzną sesję na hoście docelowym, standardowo TCP/UDP 3389. Inne rozwiązania: VNC, NX, ICA. Na celu: System > Remote settings > Allow remote connections; nadaj prawo właściwej grupie, używaj NLA. Na kliencie `mstsc` > nazwa/IP > Connect > uwierzytelnienie. Zamknięcie okna RDP albo Disconnect pozostawia sesję; Sign out ją kończy. Nie wystawiaj RDP bezpośrednio do internetu. W labie legacy ustawienie zgodności jest celowo inne; używaj izolacji.

[Powrót do działu](index.md) · [Laboratoria](../labs/index.md) · [Polecenia](../reference/commands.md)
