# BIT AI Start 2026

Materiały z warsztatów. Notebooki najłatwiej otworzyć w Google Colab: wystarczy kliknąć przycisk w tabeli, niczego nie trzeba instalować.

| Lab | Temat | Otwórz |
| --- | --- | --- |
| 0 | [Wprowadzenie do uczenia maszynowego](lab_0/01_wprowadzenie_ml.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/aghbit/BIT_AI_START_2026/blob/main/lab_0/01_wprowadzenie_ml.ipynb) |

Żeby zachować swoje zmiany, w Colab wybierz **Plik → Zapisz kopię na Dysku**.

## Praca lokalna

Jeśli wolisz pracować na własnym komputerze, potrzebujesz [Pythona](https://www.python.org/downloads/) w wersji 3.10 lub nowszej oraz [Gita](https://git-scm.com/downloads).

1. Pobierz repozytorium:

   ```bash
   git clone https://github.com/aghbit/BIT_AI_START_2026.git
   cd BIT_AI_START_2026
   ```

2. Utwórz i aktywuj środowisko wirtualne.

   macOS i Linux:

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

   Windows (PowerShell):

   ```powershell
   py -m venv .venv
   .venv\Scripts\Activate.ps1
   ```

   Jeśli PowerShell zablokuje skrypt, uruchom najpierw `Set-ExecutionPolicy -Scope Process RemoteSigned`.

3. Zainstaluj biblioteki:

   ```bash
   python -m pip install -r requirements.txt
   ```

4. Uruchom JupyterLab i otwórz notebook z folderu `lab_0`:

   ```bash
   jupyter lab
   ```

Zamiast JupyterLab możesz użyć **VS Code** z rozszerzeniami Python i Jupyter: otwórz w nim folder repozytorium, a potem w notebooku kliknij **Select Kernel** i wybierz środowisko `.venv`.

Dane i obrazki wczytują się z internetu, więc podczas pracy potrzebne jest połączenie z siecią.
