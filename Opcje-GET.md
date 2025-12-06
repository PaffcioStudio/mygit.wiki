# Opcje GET

Komenda `mygit get` służy do pobierania snapshotów repozytorium — zarówno najnowszego, jak i konkretnego, wskazanego po nazwie.  
Polecenie GET umożliwia także kontrolę konfliktów, automatyczne tworzenie backupów, nadpisywanie plików, zmianę katalogu docelowego oraz pracę w trybie „dry run”.

Ta strona opisuje wszystkie opcje GET, ich działanie oraz przykłady użycia.

---

## 1. Podstawowa składnia

```bash
mygit get [repo[@snapshot]] [opcje]
```

Przykłady:

```bash
mygit get                     # Pobiera najnowszy snapshot bieżącego repo
mygit get projekt             # Pobiera najnowszy snapshot repo 'projekt'
mygit get projekt@2025.zip    # Pobiera konkretny snapshot
```

---

## 2. Lista dostępnych opcji

| Flaga | Pełna nazwa | Opis | Domyślna wartość |
|-------|--------------|------|------------------|
| `-f` | `--force` | Nadpisuje wszystkie lokalne pliki bez pytania | ❌ |
| `-b` | `--backup` | Tworzy backup plików przed nadpisaniem | ✔️ |
| `-d` | `--dry-run` | Tryb symulacji – pokazuje, co by zostało wykonane | ❌ |
| `-o DIR` | `--output DIR` | Katalog docelowy dla snapshotu | `.` |
| `-s` | `--skip-conflicts` | Pomija pliki, które lokalnie są nowsze | ❌ |
| `-t SEC` | `--timeout SEC` | Limit czasu pobierania snapshotu | `60` |

---

## 3. Opis działania opcji

### `--force` / `-f`
Wymusza nadpisywanie wszystkich plików snapshotu w katalogu docelowym, niezależnie od konfliktów.

Użycie:
```bash
mygit get --force
```

---

### `--backup` / `-b`
Przed nadpisaniem plików tworzy folder backupu:

```
.mygit-backup-<timestamp>
```

Backup zawiera tylko pliki, które mają zostać nadpisane.

Użycie:
```bash
mygit get --backup
```

*(Ta opcja jest domyślnie włączona.)*

---

### `--dry-run` / `-d`
Symulacja wykonania polecenia bez zmian w plikach.

Wyświetla:
- snapshot,
- listę konfliktów,
- opcje wykonania,
- folder docelowy.

Użycie:
```bash
mygit get --dry-run
```

---

### `--output DIR` / `-o DIR`
Określa folder docelowy, do którego snapshot zostanie wypakowany.

Użycie:
```bash
mygit get --output ./backup
```

---

### `--skip-conflicts` / `-s`
Pomija pliki konfliktowe, jeśli lokalna wersja jest nowsza niż ta w snapshotcie.

Konflikty są porównywane na podstawie timestampów plików.

Użycie:
```bash
mygit get --skip-conflicts
```

---

### `--timeout SEC` / `-t SEC`
Ustawia limit czasu pobierania snapshotu przez HTTP (działa z backendem Synology).

Użycie:
```bash
mygit get --timeout 120
```

---

## 4. Mechanizm konfliktów

Konflikty są wykrywane wtedy, gdy:

- plik istnieje lokalnie,
- snapshot zawiera inną wersję tego pliku,
- lokalna wersja jest nowsza niż wersja snapshotu.

GET w takim przypadku może:
- przerwać (domyślnie),
- nadpisać (`--force`),
- pominąć (`--skip-conflicts`),
- wykonać backup przed nadpisaniem (`--backup`).

---

## 5. Tworzenie backupów

Jeśli opcja `--backup` jest aktywna i wystąpiły konflikty, tworzony jest katalog:

```
.mygit-backup-<timestamp>
```

Backup zawiera jedynie pliki, które mają zostać nadpisane.  
Wyświetlana jest liczba zapisanych plików oraz całkowity rozmiar.

---

## 6. Rozpakowywanie snapshotu

Snapshot ZIP jest rozpakowywany do folderu docelowego.  
mygit:

- analizuje strukturę ZIP,
- tworzy niezbędne katalogi,
- zapisuje pliki,
- pomija katalogi,
- respektuje konflikty i decyzje użytkownika.

Przykład:
```bash
mygit get projekt --skip-conflicts
```

---

## 7. Przykłady użycia

### Pobranie najnowszego snapshotu
```bash
mygit get
```

### Pobranie snapshotu z pominięciem konfliktów
```bash
mygit get --skip-conflicts
```

### Pobranie snapshotu i wymuszenie nadpisania
```bash
mygit get --force
```

### Tylko symulacja – bez zmian w plikach
```bash
mygit get --dry-run
```

### Pobranie snapshotu do osobnego katalogu
```bash
mygit get --output ./kopie
```

### Pobranie konkretnego snapshotu
```bash
mygit get projekt@2025-12-04_15-30-00.zip
```

---

## 8. Obsługa błędów

Najczęstsze błędy GET:

### „Nie można pobrać pliku snapshotu”
- błędny URL backendu,
- snapshot nie istnieje,
- timeout zbyt krótki.

### „Pobrano pusty plik”
- błąd serwera,
- snapshot uszkodzony lub brak uprawnień.

### „Konflikt plików”
- lokalne pliki są nowsze → użyj `--skip-conflicts` lub `--force`.

---

## 9. Podsumowanie

GET to najbardziej rozbudowana komenda w `mygit`.  
Pozwala nie tylko pobierać snapshot, ale też:

- analizować konflikty,
- wykonywać backupy,
- kontrolować nadpisywanie,
- zmieniać kierunek wypakowania,
- pracować w trybie symulacyjnym.

Dzięki opcjom GET snapshoty można bezpiecznie przywracać w każdym środowisku — lokalnie lub zdalnie (np. Synology DSM).

