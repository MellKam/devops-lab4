## Task 3 — Custom Network

```bash
docker compose up -d
docker compose ps

# Sprawdź DNS — ping db z kontenera app
docker exec task3-app-1 ping -c 3 db

# Sprawdź połączenie — czy port 5432 jest dostępny
docker exec task3-app-1 nc -zv db 5432
```


# Odpowiedzi – Zadanie 3

## 1. Jak Docker Compose używa DNS do komunikacji między usługami?

Docker Compose uruchamia wewnętrzny serwer DNS, który rejestruje każdą usługę pod jej nazwą. Dzięki temu ustawienie `DATABASE_HOST: db` działa, bo kontener `app` odpytuje DNS i dostaje adres IP kontenera `db` — bez znajomości jego faktycznego IP.


## 2. Czy trzeba mapować port 5432 na hosta, żeby `app` mogła się połączyć z `db`?

Nie. Mapowanie portów (`ports: 5432:5432`) udostępnia port na zewnątrz — czyli na komputerze hosta. Usługi w tej samej sieci Dockera komunikują się bezpośrednio po wewnętrznym IP, bez przechodzenia przez hosta.


## 3. Bridge network vs host network

Bridge (domyślny) — każdy kontener ma własny izolowany interfejs sieciowy. Kontenery są oddzielone od hosta i komunikują się przez wewnętrzną sieć Dockera.

Host — kontener używa bezpośrednio interfejsu sieciowego hosta, bez izolacji. Może być korzystny gdy potrzebna jest maksymalna wydajność sieciowa lub gdy aplikacja wymaga dostępu do portów hosta bez mapowania, np. przy monitoringu sieci.
