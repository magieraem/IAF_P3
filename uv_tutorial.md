## Instalacja `uv` (macOS)

```bash
brew install uv
```

lub:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Sprawdzenie:

```bash
uv --version
```

## Nowy projekt

W katalogu projektu:

```bash
uv init
```

Wybierz wersję Pythona:

```bash
uv python pin 3.12
```

## Dodawanie bibliotek

```bash
uv add numpy pandas scipy matplotlib
uv add mne
```

Biblioteki używane tylko do tworzenia notebooków lub testów:

```bash
uv add --dev ipykernel pytest jupyter
```

Po dodaniu bibliotek powstaną m.in.:

- `pyproject.toml` — lista zależności
- `uv.lock` — dokładne wersje pakietów
- `.venv/` — środowisko wirtualne

## Uruchamianie skryptu

```bash
uv run python pawel_projekt_janek.py
```

Można też uruchamiać interaktywnie:

```bash
uv run python
```

## Notebook/Jupyter

Zarejestruj środowisko jako kernel:

```bash
uv run python -m ipykernel install --user --name iaf-p3 --display-name "Python (IAF_P3)"
```

Potem wybierz w VS Code:

```text
Kernel → Python (IAF_P3)
```

Jeśli Python działa przez zainstalowany Jupyter:

```bash
uv run jupyter lab
```

## Przydatne polecenia

```bash
uv sync                  # utworzenie/odtworzenie środowiska z uv.lock
uv add nazwa-pakietu     # dodanie pakietu
uv remove nazwa-pakietu  # usunięcie pakietu
uv tree                  # drzewo zależności
uv lock                  # odświeżenie uv.lock
uv run pytest            # uruchomienie testów
uv run ruff check .      # sprawdzenie kodu
uv python install 3.12   # instalacja konkretnego Pythona
uvx ruff check .         # jednorazowe uruchomienie narzędzia
```

## Typowy proces po pobraniu projektu

```bash
uv sync
uv run python pawel_projekt_janek.py
```

`uv run` zawsze uruchamia polecenie w środowisku projektu, więc zazwyczaj nie trzeba aktywować `.venv` poleceniem `source`.