# Podstawowe komendy

Poniżej znajduje się pełna lista podstawowych komend dostępnych w `mygit`.  
Każda komenda jest opisana w sposób prosty i jednoznaczny, aby ułatwić codzienną pracę oraz integrację narzędzia z dowolnym projektem.

---

## 1. `mygit init`
Tworzy nowe repozytorium w bieżącym katalogu.

```bash
mygit init
```

Po wykonaniu polecenia powstaje folder `.mygit/` zawierający metadane repozytorium oraz katalog snapshotów.

---

## 2. `mygit comment "opis"`
Ustawia lub zmienia opis repozytorium.

```bash
mygit comment "Mój projekt Node.js"
```

Opis wyświetla się w panelu webowym oraz w poleceniu `status`.

---

## 3. `mygit save "opis snapshotu"`
Tworzy nowy snapshot projektu.

```bash
mygit save "Dodano obsługę logowania"
```

Snapshot zapisany zostanie do katalogu:

```
.mygit/snapshots/
```

---

## 4. `mygit log`
Wyświetla historię snapshotów repozytorium.

```bash
mygit log
```

Zawiera:
- nazwy snapshotów,
- daty ich utworzenia,
- ich rozmiary,
- opisy snapshotów.

---

## 5. `mygit status`
Pokazuje najważniejsze informacje o repozytorium, w tym:

- nazwę repozytorium,
- opis,
- liczbę snapshotów,
- lokalizację repo.

```bash
mygit status
```

---

## 6. `mygit list`
Wyświetla listę wszystkich repozytoriów wykrytych w systemie.

```bash
mygit list
```

Przydatne, gdy pracujesz z wieloma projektami jednocześnie.

---

## 7. `mygit info`
Pokazuje informacje o wersji systemu, konfiguracji i środowisku.

```bash
mygit info
```

---

## 8. `mygit get [repo[@snapshot]]`
Pobiera snapshot repozytorium i wypakowuje go do wskazanego folderu.

```bash
mygit get
mygit get projekt
mygit get projekt@2025-12-04_15-30-00.zip
```

Opcje GET (szczegółowo opisane na osobnej stronie):
- `--force`
- `--backup`
- `--dry-run`
- `--output`
- `--skip-conflicts`
- `--timeout`

---

## 9. `mygit delete <snapshot>`
Usuwa wskazany snapshot z repozytorium.

```bash
mygit delete projekt_2025-12-01_15-00-00.zip
```

Usuwa zarówno plik ZIP, jak i wpis w logach.

---

## 10. `mygit help`
Wyświetla pomoc w terminalu.

```bash
mygit help
```

Pokazuje listę wszystkich dostępnych komend i opcji.

---

## 11. Dodatkowe komendy (Synology DSM – wrapper)
Jeśli korzystasz z wrappera Bash (np. zdalnego na Synology DSM), dostępne są dodatkowe funkcje:

- przesyłanie snapshotów przez `save`,
- pobieranie snapshotów przez HTTP,
- analiza konfliktów,
- automatyczne tworzenie backupów,
- progres podczas rozpakowywania snapshotów.

Szczegóły działania tych funkcji zależą od konfiguracji wrappera i backendu DSM.

---

## Podsumowanie

Komendy `mygit` są zaprojektowane tak, aby były proste i intuicyjne.  
Nie wymagają skomplikowanych konfiguracji i umożliwiają szybkie zarządzanie snapshotami projektów w codziennej pracy programisty.

