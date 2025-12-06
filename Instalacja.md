# Instalacja

`mygit` działa jako samodzielny skrypt Python i nie wymaga instalacji pakietów zewnętrznych.  
Całość sprowadza się do pobrania pliku wykonywalnego i uruchamiania go z terminala.

## Wymagania systemowe

- Python 3.7 lub nowszy  
- System operacyjny z terminalem (Linux, macOS, Windows)  
- Prawa do zapisu w katalogu projektu  
- Opcjonalnie: dostęp do sieci lokalnej, jeśli korzystasz z web panelu

## Pobranie pliku

1. Pobierz plik `mygit.py` z repozytorium projektu.
2. Umieść go w dowolnym katalogu — może to być:
   - katalog projektu,
   - katalog dostępny w zmiennej środowiskowej `PATH`,
   - własna lokalna ścieżka, np. `~/bin/`.

Plik działa samodzielnie i nie wymaga instalatora.

## Dodanie aliasu (opcjonalne)

Aby uruchamiać `mygit` krótką komendą, można dodać alias w powłoce:

### Bash / Zsh
```bash
alias mygit='python3 /pełna/ścieżka/do/mygit.py'
```

### PowerShell (Windows)
```powershell
Set-Alias mygit "C:\ścieżka\do\mygit.py"
```

Alias utrwali się po dodaniu go do:
- `.bashrc`, `.zshrc` lub
- `$PROFILE` w PowerShell.

## Sprawdzenie instalacji

```bash
mygit help
```

Jeżeli komenda wyświetli listę dostępnych opcji, instalacja przebiegła prawidłowo.

## Aktualizacja

Aby zaktualizować `mygit`, wystarczy ponownie pobrać nową wersję `mygit.py` i zastąpić istniejący plik.  
Nie ma potrzeby reinstalacji ani migracji danych — wszystkie repozytoria zachowują pełną kompatybilność.

## Deinstalacja

Aby usunąć `mygit`:
1. Usuń plik `mygit.py`.
2. Usuń alias (jeśli został dodany).
3. (Opcjonalnie) usuń katalogi `.mygit` z projektów, jeśli repozytoria nie będą już potrzebne.

Usunięcie `mygit` **nie usuwa snapshotów** — pozostają jako archiwa ZIP.
