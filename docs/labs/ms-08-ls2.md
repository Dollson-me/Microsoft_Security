# MS-08-LS2 — DFS

## Cel
Namespace, drugi namespace server, folder targets, DFS Replication. Dwa serwery domenowe, uprawnienia administracyjne.

## Task 1 — Installing DFS and Creating a New Namespace
1. Server1 > Add Roles and Features.
2. Next (Before You Begin).
3. Role-based or feature-based installation > Next.
4. Select a server from the server pool: server1.cyber.local.
5. File and Storage Services > File and iSCSI Services > DFS Namespaces, DFS Replication > Add Features.
6. Features bez zmian > Next.
7. Install > Close.
8. Zainstaluj wymagane role także na Server2.
9. Tools > DFS Management > Namespaces > New Namespace.
10. Namespace Server `Server1`.
11. Name `MySpace` > Edit Settings.
12. Local path: utwórz `C:\MySpace`.
13. Full access administrators, read/write users (ustawienie labu) > OK > Next.
14. Domain-based namespace, Enable Windows Server 2008 mode > Next.
15. Review > Create.
16. This PC > `\\cyber.local\MySpace`; pusty katalog.
17. DFS Management > namespace > New Folder (Files).
18. Add Folder Target > Browse > New Shared Folder; utwórz udział z lokalnym folderem Files na Server1.
19. W Files stwórz `Belongs to server1.txt`.
20. Pytanie: jeśli Server1 przestanie działać? Sam jeden namespace server jest single point of failure.
21. Namespace > Add Namespace Server > Server2 (na ilustracji występuje `\\Cyber.com\MySpace`, rzeczywista domena labu cyber.local).
22. Namespace Servers – zweryfikuj oba serwery.
23. Pytanie: czy namespace dostępny po awarii jednego? Tak, gdy drugi działa i klient uzyska referral; same dane wymagają dostępnego folder target.
24. Dodaj folder target wskazujący współdzielony Files na Server2.
25. Sprawdź dwa targety w konsoli.

## Task 2 — Replicate Files Using Two Servers
1. DFS Management > Files > Replicate Folder.
2. Replication Eligibility: oba folder targets kwalifikują się.
3. Primary member SERVER1.
4. Topology Full mesh.
5. Schedule and Bandwidth: Replicate continuously using the specified bandwidth (Full).
6. Review > Create.
7. Sprawdź, czy zadania w kreatorze zakończone.
8. W DFS Management zweryfikuj replication group i membership.
9. Na Server2 w Files sprawdź `Belongs to server1.txt`.
10. Na Server1 utwórz drugi plik; sprawdź replikację na Server2. Nie gwarantuje się natychmiastowości; poczekaj na initial sync i sprawdź logi DFSR.

## Powiązane zagadnienia

- [Shares & Permissions](../08-shares-permissions/index.md)
- [Rejestr poleceń](../reference/original-commands.md)
- [Indeks laboratoriów](index.md)
