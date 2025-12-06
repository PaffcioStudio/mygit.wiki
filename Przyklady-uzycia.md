# Przykłady użycia

Ta strona prezentuje praktyczne przykłady korzystania z `mygit` w codziennej pracy.  
Pokazuje kompletne scenariusze — od inicjalizacji repozytorium, przez tworzenie snapshotów, aż po ich pobieranie i zarządzanie.

---

## 1. Tworzenie nowego repozytorium

```bash
# Przejdź do katalogu projektu
cd /ścieżka/do/projektu

# Utwórz repozytorium mygit
mygit init
```

Po tej operacji w katalogu pojawi się ukryty folder `.mygit/`, zawierający metadane repozytorium.

---

## 2. Nadanie opisu repozytorium

```bash
mygit comment "Backend API - wersja Node.js"
```

Opis pojawi się zarówno w metadanych repozytorium, jak i w panelu webowym.

---

## 3. Tworzenie snapshotów

### Snapshot z opisem zmian
```bash
mygit save "Dodano obsługę użytkowników"
```

### Kolejny snapshot po następnych zmianach
```bash
mygit save "Poprawiono walidację email"
```

---

## 4. Przegląd historii repozytorium

```bash
mygit log
```

Wyświetla:
- daty snapshotów,
- opisy snapshotów,
- rozmiar snapshotów,
- nazwy plików ZIP.

---

## 5. Sprawdzanie statusu repozytorium

```bash
mygit status
```

Polecenie pokazuje:
- nazwę repozytorium,
- opis,
- liczbę snapshotów,
- lokalizację repo.

---

## 6. Pobieranie snapshotów

### Pobranie najnowszego snapshotu bieżącego repozytorium

```bash
mygit get
```

### Pobranie snapshotu konkretnego repozytorium

```bash
mygit get projekt-api
```

### Pobranie określonego snapshotu po nazwie

```bash
mygit get projekt-api@2025-12-04_15-30-00.zip
```

---

## 7. Pobieranie snapshotów z opcjami GET

### Pobranie z pominięciem konfliktów
```bash
mygit get --skip-conflicts
```

### Wymuszenie nadpisania wszystkich plików
```bash
mygit get --force
```

### Pobranie snapshotu do niestandardowego katalogu
```bash
mygit get --output ./backup
```

### Tryb symulacyjny (nic nie jest zmieniane)
```bash
mygit get --dry-run
```

---

## 8. Regularne backupy projektu

```bash
mygit save "Wersja po dodaniu nowego modułu płatności"
mygit save "Wersja po refaktorze kontrolerów"
mygit log
```

Dzięki snapshotom można wrócić do dowolnej zarejestrowanej wersji projektu.

---

## 9. Używanie `.mygitignore` w praktyce

### Stworzenie pliku ignorowania

Plik `.mygitignore`:

```
node_modules/
dist/
*.log
.env
```

### Tworzenie snapshotu z pominięciem niechcianych plików

```bash
mygit save "Wersja produkcyjna bez śmieci"
```

Snapshot będzie mniejszy i szybszy do utworzenia.

---

## 10. Usuwanie snapshotów

```bash
mygit delete projekt-api_2025-12-01_18-20-00.zip
```

Snapshot zniknie zarówno z katalogu, jak i z logów repozytorium.

---

## 11. Przenoszenie snapshotów między komputerami

Snapshot to zwykły plik ZIP:

```bash
cp .mygit/snapshots/projekt_2025-12-04_15-30-00.zip /mnt/usb/
```

Można go odtworzyć na innym urządzeniu:

```bash
unzip projekt_2025-12-04_15-30-00.zip
```

---

## 12. Przykład pełnego cyklu pracy

```bash
cd /projekty/moje-api
mygit init
mygit comment "API do obsługi zamówień"

mygit save "Dodano endpoint POST /orders"
mygit save "Zaimplementowano tokeny JWT"
mygit save "Refaktor kontrolerów"

mygit log

mygit get --output ./wersja-test
```

---

## Podsumowanie

Przykłady pokazują, że `mygit` jest prostym i elastycznym narzędziem do snapshotów projektów — nadaje się zarówno do szybkich backupów, jak i uporządkowanego archiwizowania kolejnych etapów pracy.

