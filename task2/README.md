## PostgreSQL + Volume

```bash
docker compose up -d
docker compose ps

# Sprawdź czy wolumin istnieje
docker volume ls | grep task2

# Test trwałości — zapisz dane
docker exec task2-db-1 psql -U postgres -d lab4db -c \
  "CREATE TABLE test (id SERIAL PRIMARY KEY, name TEXT); INSERT INTO test (name) VALUES ('test');"

# Zrestartuj bez usuwania woluminu
docker compose down
docker compose up -d

# Sprawdź czy dane przetrwały
docker exec task2-db-1 psql -U postgres -d lab4db -c "SELECT * FROM test;"
```

# Odpowiedzi – Zadanie 2

## 1. Różnica między woluminem nazwanym a bind mount

Bind mount podpina konkretny folder z hosta do kontenera, więc jest zależny od struktury katalogów na danym komputerze. Named volume jest zarządzany przez Dockera — jest przenośny i Docker automatycznie obsługuje uprawnienia, co jest ważne dla PostgreSQL.

## 2. Ryzyko braku woluminu dla bazy danych

Dane są zapisane wewnątrz kontenera i znikają razem z nim przy `docker compose down`. Każde ponowne uruchomienie zaczyna od pustej bazy.

## 3. Jak Docker Compose tworzy sieć automatycznie?

Jeśli nie zdefiniujemy sekcji `networks`, Compose automatycznie tworzy sieć bridge o nazwie `<projekt>_default` i podłącza do niej wszystkie usługi. Dzięki temu usługi mogą się komunikować po nazwie, np `db`
