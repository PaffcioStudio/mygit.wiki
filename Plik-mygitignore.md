# Plik .mygitignore

Plik `.mygitignore` pozwala wykluczyć wybrane pliki i katalogi z procesów tworzenia snapshotów w `mygit`.  
Działa analogicznie do `.gitignore` i jest opcjonalny, ale w większości projektów znacząco ułatwia pracę, zmniejsza rozmiar snapshotów oraz przyspiesza ich tworzenie.

## Zasada działania

`mygit` podczas wykonywania polecenia:

```bash
mygit save "Opis snapshotu"
```

sprawdza, czy w katalogu projektu istnieje plik `.mygitignore`.  
Jeżeli tak — każdy wpis pasujący do wzorca zostanie pominięty i nie trafi do snapshotu ZIP.

## Dlaczego warto używać `.mygitignore`?

- zmniejsza rozmiar snapshotów,  
- przyspiesza proces zapisu,  
- zapobiega archiwizowaniu plików tymczasowych, buildów i danych wrażliwych,  
- utrzymuje snapshoty w czystości i porządku.

## Lokalizacja pliku

Plik `.mygitignore` powinien znajdować się w głównym katalogu repozytorium:

```
projekt/
├── src/
├── .mygit/
├── .mygitignore
└── inne pliki projektu
```

## Przykładowa zawartość

Najczęściej ignorowane katalogi i pliki:

```
# Katalogi buildów
dist/
build/
out/

# Środowiska
venv/
.env

# Node.js
node_modules/

# Pliki logów
*.log
npm-debug.log*
yarn-debug.log*
yarn-error.log*

# Pliki systemowe
.DS_Store
Thumbs.db

# Pliki tymczasowe
*.tmp
*.swp
*.cache
```

## Reguły i składnia

Format pliku jest zgodny z klasycznymi zasadami ignorowania plików:

- `folder/` — ignoruje katalog i całą jego zawartość,  
- `*.rozszerzenie` — ignoruje wszystkie pliki danego typu,  
- `plik.ext` — ignoruje pojedynczy plik,  
- `!nazwa.ext` — wyjątek (nie ignoruj tego pliku),  
- `**/folder/` — ignoruje katalog o tej nazwie w dowolnym miejscu projektu.

Przykład:

```
logs/
*.log
!ważne.log
```

## Co nie jest ignorowane automatycznie?

`mygit` nie ignoruje żadnych plików domyślnie — cała kontrola leży po stronie użytkownika.  
Jeśli dany element ma **nie trafić do snapshotu**, musi zostać jawnie wpisany w `.mygitignore`.

## Typowe zastosowania

- pomijanie ciężkich katalogów (np. `node_modules/`, `venv/`, `dist/`),  
- ukrywanie lokalnych konfiguracji `.env`,  
- unikanie zapisu plików tymczasowych tworzonych przez edytory,  
- zmniejszenie rozmiaru snapshotów w dużych projektach,  
- zachowanie czystej i przewidywalnej historii snapshotów.

## Wpływ na snapshoty

Użycie `.mygitignore` może obniżyć rozmiar snapshotów nawet o 70–90% w projektach z dużymi zależnościami (np. Node.js lub Python).  
Dodatkowo zmniejsza czas potrzebny na tworzenie snapshotu, ponieważ mniej danych musi zostać przetworzonych i spakowanych.

## Przykład minimalnego `.mygitignore`

```
node_modules/
.env
*.log
dist/
```

To najprostszy i najczęściej spotykany wariant.

## Podsumowanie

Plik `.mygitignore` jest kluczowym elementem optymalizacji pracy z `mygit`.  
Pozwala kontrolować, co trafia do snapshotów, utrzymując je lekkimi, uporządkowanymi i szybkoprzetwarzalnymi.

