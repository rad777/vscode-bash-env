# Konfiguracja VS Code do pisania skryptów w Bash

## 0. Szybki start

### Struktura repozytorium

```text
.
├── .vscode/
│   ├── extensions.json  # Lista rekomendowanych wtyczek (instalacja 1 kliknięciem)
│   └── settings.json    # Ustawienia projektu (formater, linter, końce linii LF)
├── src/
│   └── example.sh       # Przykładowy skrypt do testów shfmt, ShellCheck i SFTP
├── .editorconfig        # Uniwersalne zasady formatowania (LF, UTF-8, 4 spacje)
├── .gitattributes       # Wymusza końce linii LF dla plików *.sh w Git (ważne na Windows)
├── .gitignore           # Chroni .vscode/sftp.json przed wysłaniem na GitHuba
├── LICENSE              # Licencja projektu
└── README.md            # Pełna instrukcja krok po kroku
```

Repozytorium jest gotowym szablonem roboczym z plikami konfiguracyjnymi (`.gitattributes`, `.editorconfig`, `.vscode/settings.json`, `.gitignore`). Sklonowanie go **nie instaluje programów ani rozszerzeń**, dlatego najpierw wykonaj krok 1.

1. **Zainstaluj programy** (szczegóły w punktach 2–4). Windows, PowerShell:
   ```powershell
   winget install --id Git.Git -e
   winget install --id mvdan.shfmt -e
   winget install --id koalaman.shellcheck -e
   ```
   Linux / Raspberry Pi:
   ```bash
   sudo apt update
   sudo apt install -y git shfmt shellcheck
   ```
   Po instalacji na Windows uruchom ponownie terminal i VS Code. Jeśli używasz Claude Code, zainstaluj go zgodnie z osobnym poradnikiem.

2. **Skonfiguruj Git** (jednorazowo na danym komputerze):
   ```bash
   git config --global user.name "Imię Nazwisko"
   git config --global user.email "twoj@e-mail.pl"
   ```

3. **Sklonuj repozytorium i otwórz je w VS Code:**
   ```bash
   git clone https://github.com/rad777/vscode-bash-env.git
   code vscode-bash-env
   ```
   Gdy VS Code zapyta, potwierdź zaufanie do folderu (**Yes, I trust the authors**).

4. **Zainstaluj rozszerzenia VS Code**
   W prawym dolnym rogu VS Code kliknij **Install All** w oknie *„Do you want to install the recommended extensions?”* — zainstalujesz cały zestaw wtyczek jednym kliknięciem.
   Albo zainstaluj je ręcznie (Ctrl+Shift+X) lub poprzez terminal:
   ```bash
   code --install-extension mkhl.shfmt
   code --install-extension timonwong.shellcheck
   code --install-extension mads-hartmann.bash-ide-vscode
   code --install-extension EditorConfig.EditorConfig
   code --install-extension Natizyskunk.sftp
   ```

5. **Ustaw ścieżkę do shfmt (tylko jeśli formatowanie zgłasza błąd ścieżki).** Ta ścieżka jest inna na każdym komputerze, dlatego wpisz ją w ustawieniach **użytkownika** (`Ctrl + ,` → `shfmt executable path`), a nie w ustawieniach projektu. Patrz punkt 3.3A.

6. **Skonfiguruj połączenie SFTP.** Plik `.vscode/sftp.json` nie jest przechowywany w repozytorium (jest w `.gitignore`), więc utwórz go przez `Ctrl + Shift + P` → `SFTP: Config` i uzupełnij według punktu 6.3.

7. **Sprawdź środowisko:** otwórz plik `src/example.sh` i sprawdź, czy:
   * w prawym dolnym rogu okna widać końce linii **LF**,
   * `Shift + Alt + F` formatuje kod,
   * `echo $1` jest podkreślone ostrzeżeniem **SC2086**.

8. **(Opcjonalnie) Uruchom Claude Code** w terminalu VS Code poleceniem `claude`. Jeśli w repozytorium nie ma jeszcze pliku `CLAUDE.md`, wpisz `/init`.

## 1. Plan i wymagane elementy

Do stworzenia kompletnego środowiska programistycznego w VS Code (dla skryptów uruchamianych na Raspberry Pi/Linux) potrzebne są:

1. **Pakiety systemowe** (programy instalowane w systemie Linux/Raspberry Pi lub Windows), potrzebne do działania niektórych wtyczek w VS Code i/lub do wykorzystania dla AI:
   * `git` – niewymagane, ale bardzo użyteczne do pracy (wersjonowanie)
   * `shfmt` – **`mvdan.shfmt`** wymagany do działania wtyczki formatującej. Korzysta z niego zarówno rozszerzenie w VS Code (instalowane w kolejnym kroku), jak i można podsunąć AI.
   * `nodejs` – **nie jest wymagany**. Wtyczka **`mads-hartmann.bash-ide-vscode`** (Bash IDE) ma wbudowany serwer językowy, który działa w środowisku uruchomieniowym samego VS Code (pod Linux, pod Windows częściowo).
   * `shellcheck` – **`koalaman.shellcheck`** może się przydać dla AI; wtyczka ma własne narzędzie analizujące kod.

   Po instalacji każdego pakietu w Windows restartujemy terminal (okienko PowerShell) i ewentualnie VS Code, jeśli mamy uruchomiony.

2. **Podstawowe ustawienia plikowe**:
   * Ustawienie końców linii w formacie Unix (LF) w Git (`.gitattributes`) i w edytorze (`.editorconfig`, `files.eol`).
   * Zabezpieczenie plików konfiguracyjnych i systemowych w Git (`.gitignore`).

3. **Rozszerzenia VS Code (w kolejności instalacji)**:
   * Formater: `mkhl.shfmt` (autor: mkhl) oraz pomocniczo `EditorConfig.EditorConfig` (autor: EditorConfig).
   * Wykrywanie błędów na żywo: `timonwong.shellcheck` (autor: Timon Wong).
   * Inteligentne podpowiedzi i nawigacja: `mads-hartmann.bash-ide-vscode` (autor: Mads Hartmann). Działa pod Linux i częściowo pod Windows.
   * Transfer i połączenie ze środowiskiem zdalnym: `Natizyskunk.sftp` (autor: Natizyskunk).

## 2. Instalacja GIT

### 2.1 Instalacja
Aby wersjonować kod, potrzebne jest zainstalowane narzędzie np.: git. Do samego pisania skryptów w bashu nie potrzbujemy GITa

#### A. System Linux / Raspberry Pi / WSL
Otwórz terminal w systemie Linux i wykonaj po kolei polecenia:
```bash
sudo apt update
sudo apt install -y git
```
Sprawdzenie wersji i lokalizacji zainstalowanego pliku:
```bash
git --version
which git
```

#### B. System Windows (gdy VS Code działa lokalnie na Windowsie)
Otwórz terminal PowerShell i wykonaj polecenie (zainstaluje się również Git Bash):
* **winget**: `winget install --id Git.Git -e`

Restart terminala

Sprawdzenie lokalizacji zainstalowanego pliku w systemie Windows:
```powershell
where.exe git
git --version
```
### 2.2 Wymagana konfiguracja GIT-a

Po instalacji GIT-a pamiętaj o konfiguracji użytkownika i adresu e-mail. GIT i tak się o to upomni, więc lepiej od razu ustawić.
```bash
git config --global user.name "Imię Nazwisko"
git config --global user.email "twoj@e-mail.pl"
```

### 2.3 Końce linii LF w repozytorium (`.gitattributes`)

Git na Windows domyślnie zamienia przy pobieraniu plików końce linii LF na CRLF (ustawienie `core.autocrlf=true` z instalatora). Skrypt z końcami CRLF nie zadziała na Linuksie: pojawią się błędy typu `$'\r': command not found`. Ustawienia `.editorconfig` i `files.eol` tego nie naprawią, bo działają tylko przy zapisie pliku w edytorze.

Rozwiązaniem jest plik `.gitattributes` w głównym katalogu projektu:

```gitattributes
# Skrypty shell zawsze z końcami linii LF, na każdym systemie
*.sh text eol=lf
```

Reguła jest zapisana w repozytorium, więc działa na każdym komputerze po sklonowaniu i ma pierwszeństwo przed ustawieniem `core.autocrlf`. Globalnej konfiguracji Gita nie trzeba zmieniać, więc pozostałe projekty (w innych językach) działają bez zmian.

Jeśli repozytorium zostało sklonowane wcześniej, po dodaniu pliku popraw istniejące pliki:

```bash
git add --renormalize .
git commit -m "Wymuszenie LF dla skryptow sh"
```

Jeśli pliki `.sh` na dysku nadal mają CRLF (widać to w prawym dolnym rogu VS Code), najprościej usunąć folder i sklonować repozytorium ponownie.

Sprawdzenie, czy reguła działa dla danego pliku:

```bash
git check-attr eol -- skrypt.sh
```

*Oczekiwany wynik:* `skrypt.sh: eol: lf`

## 3. Instalacja wtyczki Shfmt i opcjonalnie wtyczki EditorConfig

### 3.1 Instalacja pakietu shfmt
Aby wtyczka w VS Code mogła formatować kod, w systemie operacyjnym musi znajdować się zainstalowany program wykonywalny `shfmt`.

#### A. System Linux / Raspberry Pi / WSL
Otwórz terminal w systemie Linux i wykonaj po kolei polecenia:
```bash
sudo apt update
sudo apt install -y shfmt
```
Sprawdzenie lokalizacji zainstalowanego pliku:
```bash
which shfmt
```
*Oczekiwany wynik:* `/usr/bin/shfmt`

#### B. System Windows (gdy VS Code działa lokalnie na Windowsie)
Otwórz terminal PowerShell i wykonaj jedno z poniższych poleceń:
* **winget**: `winget install --id mvdan.shfmt -e`
* **Chocolatey**: `choco install shfmt`
* **Scoop**: `scoop install shfmt`

Restart terminala

Sprawdzenie lokalizacji zainstalowanego pliku w systemie Windows:
```powershell
where.exe shfmt
shfmt --version
```

### 3.2 Instalacja wtyczki shfmt i wtyczki EditorConfig
Otwórz panel rozszerzeń w VS Code (`Ctrl + Shift + X`) i zainstaluj wtyczki:
1. **`mkhl.shfmt`** (autor: mkhl) – rozszerzenie integrujące systemowy silnik `shfmt` z VS Code (wymagane).
2. **`EditorConfig.EditorConfig`** (autor: EditorConfig) – odpowiada za odczytywanie uniwersalnych zasad formatowania z pliku `.editorconfig` niezależnie od używanego IDE (opcjonalne).

### 3.3 Konfiguracja wtyczki shfmt i EditorConfig
🔗 **Dokumentacja wtyczki shfmt:** [GitHub - mkhl/vscode-shfmt](https://github.com/mkhl/vscode-shfmt)
🔗 **Strona domowa EditorConfig:** [editorconfig.org](https://editorconfig.org/)

#### A. Wskazanie domyślnego formatera
Najprostszym sposobem konfiguracji jest wymuszenie jej podczas pierwszego użycia:
1. Otwórz plik `.sh` i wciśnij **`Ctrl + Shift + I`** - Linux (lub `Shift + Alt + F` - Windows).
2. Jeśli w VS code pojawi się błąd: `shfmt error: shfmt: command not found`, trzeba ustawić w VS Code ścieżkę do wcześniej zainstalowanego pakietu systemowego shfmt. W Powershell odnajdujemy tę ścieżkę poleceniem: `(Get-Command shfmt).Source`, kopiujemy, klikamy "Configure" na komunikacie błędu (lub Ctrl+, i odnajdujemy ustawienia konfiguracyjne shfmt) i wklejamy tę ścieżkę do pola Executable Path dla rozszerzenia shfmt.
3. Jeśli jest więcej narzędzi do formatowania zainstalowanych VS Code wyświetli komunikat z prośbą o wybór jednego z nich. Z listy wybierz **`mkhl.shfmt`**.
   *(Wybór zapisze się w ustawieniach użytkownika, w tym repo formater jest już ustawiony w `.vscode/settings.json` patrz punkt 5.6)*

#### B. Utworzenie pliku `.editorconfig` (opcjonalnie)
W głównym katalogu projektu utwórz plik `.editorconfig`:
```ini
root = true

[*]
end_of_line = lf
insert_final_newline = true
trim_trailing_whitespace = true
charset = utf-8

[*.sh]
indent_style = space
indent_size = 4
```

### 3.4 Sprawdzenie działania wtyczek i korzyści z ich użycia
1. Wpisz nierówno sformatowaną linię kodu i wciśnij **`Ctrl + Shift + I`** (lub `Shift + Alt + F`).
2. **Wynik:** Kod zostanie natychmiast wyrównany z zachowaniem końców linii `LF` oraz wcięć na 4 spacje.
3. **Korzyści:** Przenośność reguł między edytorami w zespole i automatyczna spójność kodu. Uwaga: `.editorconfig` i `files.eol` działają tylko przy zapisie pliku w edytorze. Git na Windows może przy pobieraniu repozytorium zamienić LF na CRLF, dlatego potrzebny jest też plik `.gitattributes` (punkt 2.3).

## 4. Instalacja wtyczki ShellCheck

### 4.1 Instalacja pakietu shellcheck
Pakiet nie jest potrzebny do działania wtyczki, która ma własny program shellcheck, ale dla AI może się przydać.

#### A. System Linux / Raspberry Pi / WSL
```bash
sudo apt update
sudo apt install -y shellcheck
which shellcheck
```
*Oczekiwany wynik:* `/usr/bin/shellcheck`

#### B. System Windows
* **winget**: `winget install --id koalaman.shellcheck -e`
* **Chocolatey**: `choco install shellcheck`

Restart terminala
Sprawdzenie lokalizacji zainstalowanego pliku w systemie Windows:
```powershell
where.exe shellcheck
shellcheck --version
```

### 4.2 Instalacja wtyczki shellcheck
Otwórz panel rozszerzeń w VS Code (`Ctrl + Shift + X`) i zainstaluj:
* **`timonwong.shellcheck`** (autor: Timon Wong)

### 4.3 Konfiguracja wtyczki shellcheck
🔗 **Strona domowa i opisy błędów:** [shellcheck.net](https://www.shellcheck.net/)
🔗 **Dokumentacja wtyczki:** [GitHub - vscode-shellcheck](https://github.com/vscode-shellcheck/vscode-shellcheck)

Wtyczka zazwyczaj działa od razu. Warto jednak jawnie aktywować analizę w locie (szczegóły w pliku `settings.json` punkt 5.6).

### 4.4 Sprawdzenie działania wtyczki i korzyści
1. Wklej kod z celowym błędem: `PLIK="nazwa.txt"; rm $PLIK`
2. **Wynik:** `$PLIK` zostanie podkreślony. Po najechaniu myszą zobaczysz kod **SC2086**.
3. **Korzyści:** Wyłapywanie błędów składniowych w locie, zapobieganie lukom w bezpieczeństwie i edukacja (podpowiedzi uczą dobrych praktyk w Bashu).

## 5. Instalacja wtyczki Bash IDE
Na Windows opisy poleceń po najechaniu kursorem (np. `echo`, `grep`) mogą nie działać, bo w systemie nie ma stron man. Podpowiedzi, przechodzenie do definicji i opisy własnych funkcji działają normalnie. Opis polecenia sprawdzisz w terminalu Git Bash przez `help echo` albo `grep --help`.

### 5.1 Node.js nie jest potrzebny
Bash IDE ma wbudowany serwer językowy (Bash Language Server), który działa w środowisku uruchomieniowym samego VS Code. Nie trzeba instalować Node.js. Byłby potrzebny tylko przy osobnej instalacji serwera (`npm install -g bash-language-server`) dla innych edytorów, np. Vim lub Neovim.

### 5.2 Instalacja wtyczki Bash IDE
Otwórz panel rozszerzeń w VS Code (`Ctrl + Shift + X`) i zainstaluj:
* **`mads-hartmann.bash-ide-vscode`** (autor: Mads Hartmann)

### 5.3 Konfiguracja wtyczki Bash IDE
🔗 **Dokumentacja serwera językowego:** [GitHub - bash-language-server](https://github.com/bash-lsp/bash-language-server)

Aby zoptymalizować serwer językowy i podpowiedzi (np. limit analizy plików w tle), konfigurujemy odpowiednie zmienne w `settings.json` dla projektu (szczegóły poniżej). Bash IDE też może wywoływać program formatowania (shfmt) i sprawdzania składni (shellcheck), żeby tego nie robił (bo robią to już zainstalowane wcześniej rozszerzenia shfmt i shellcheck w VS code), to warto na końcu pliku settings.json (w projekcie, wywołanie: `Ctrl + Shift + P` -> `Preferences: Open Workspace Settings (JSON)`) dopisać:

```json
"bashIde.shellcheckPath": "",
"bashIde.shfmt.path": ""
```
### 5.4 Dotyczy tylko Windows
Bash IDE oraz inne narzędzia mogą wymagać bash w PATH. Instalator Gita domyślnie dodaje do PATH tylko git. Aby dodać folder Git Bash w PowerShell:
```powershell
$gitBin = "C:\Program Files\Git\bin"
$userPath = [Environment]::GetEnvironmentVariable("Path", "User")
if ($userPath -notlike "*$gitBin*") {
    [Environment]::SetEnvironmentVariable("Path", "$userPath;$gitBin", "User")
}
```
Potem zamknij i uruchom ponownie terminal oraz VS Code. Sprawdzenie: `Get-Command bash`. Nie dodawaj folderu `C:\Program Files\Git\usr\bin`, bo jego polecenia (`find`, `sort`) przesłoniłyby windowsowe.

### 5.5 Sprawdzenie działania wtyczki i korzyści
1. Utwórz funkcję i zacznij ją wywoływać linijkę niżej.
2. **Wynik:** Wyskoczy menu IntelliSense z podpowiedzią dokończenia nazwy.
3. **Korzyści:** Szybsze pisanie, błyskawiczna nawigacja po kodzie (Go to Definition pod `Ctrl + Klik`) i dostęp do dokumentacji (Hover).

### 5.6 Ustawienia w pliku settings.json

Ustawienia Globalne pozostają bez zmian. Zmieniamy ustawienia w pliku settings.json projektu (otworzysz je przez `Ctrl + Shift + P` -> `Preferences: Open Workspace Settings (JSON)`). Te ustawienia lądują w pliku **`.vscode/settings.json`** wewnątrz folderu projektu. Będą współdzielone z każdym, kto pobierze kod. Gwarantują one, że inni członkowie zespołu będą mieli narzucony ten sam formater i znormalizowane końcówki linii.

```json
{
    "[shellscript]": {
        "editor.defaultFormatter": "mkhl.shfmt"
    },

    "shellcheck.enable": true,
    "shellcheck.run": "onType",

    "bashIde.backgroundAnalysisMaxFiles": 500,
    "bashIde.enableSourceErrorDiagnostics": true,

    "files.eol": "\n",

    "bashIde.shellcheckPath": "",
    "bashIde.shfmt.path": ""
}
```

## 6. Instalacja i konfiguracja wtyczki SFTP

### 6.1 Wymagania po stronie serwera
Raspberry Pi (lub serwer Linux) musi mieć działającą usługę SSH.

### 6.2 Instalacja wtyczki SFTP
W panelu rozszerzeń VS Code (`Ctrl + Shift + X`) wyszukaj i zainstaluj:
* **`Natizyskunk.sftp`** (autor: Natizyskunk)

### 6.3 Konfiguracja środowiska (sftp.json)
🔗 **Dokumentacja i Wiki wtyczki SFTP:** [GitHub - vscode-sftp](https://github.com/Natizyskunk/vscode-sftp/wiki)

Wtyczka SFTP wymaga utworzenia własnego pliku konfiguracyjnego.
#### A. Konfiguracja połączenia (.vscode/sftp.json)
Wciśnij **`Ctrl + Shift + P`** -> wpisz `SFTP: Config`. Wygenerowany plik skonfiguruj następująco:

```json
{
    "name": "RaspberryPi",
    "host": "WSTAW_IP_SERWERA",
    "protocol": "sftp",
    "port": 22,
    "username": "USERNAME",
    "remotePath": "/home/USERNAME/scripts",
    "uploadOnSave": false,
    "useTempFile": false,
    "openSsh": false,
    "ignore": [
        "**/*",
        "!**/*.sh"
    ]
}
```
Podczas wysyłania (upload) zostaniemy zapytani o hasło albo możemy dodać ścieżkę do pliku z kluczem:
```json
"privateKeyPath":"/sciezka/do/klucza"
```
Należy zweryfikować działanie negacji `!**/*.sh` czy pliki inne niż z rozszerzeniem `*.sh` nie są upload-owane.

*Uwaga do uprawnień wykonywania skryptów: Wtyczka SFTP nie obsługuje automatycznego przydzielania `chmod +x` w locie. Zaleca się uruchamianie skryptów bezpośrednio przez interpreter (`bash skrypt.sh`) lub jednorazowe nadanie uprawnień `chmod +x` na serwerze przy wyłączonej opcji `useTempFile` (`false`), aby kolejne zapisy nadpisywały istniejący plik bez utraty uprawnień.*

#### B. Zabezpieczenie w Git
Aby dane nie wyciekły do publicznego repozytorium GitHub, koniecznie zignoruj plik SFTP. W głównym folderze projektu utwórz/edytuj plik **`.gitignore`** i dodaj:

```gitignore
.vscode/sftp.json
```

### 6.4 Sprawdzenie działania wtyczki
1. Kliknij na dowolny skrypt `.sh` prawym przyciskiem myszy w drzewie plików i wybierz **`Upload`**.
2. **Wynik:** Plik skryptu trafi bezpiecznie na zdalny serwer do podanej lokalizacji, podczas gdy wszystkie inne pliki z folderu zostaną zignorowane.
