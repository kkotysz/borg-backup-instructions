# Backup Debiana za pomocą BorgBackup

Dokument opisuje konfigurację backupu na Debianie przy użyciu **BorgBackup**.  
Instrukcja jest dopasowana do konfiguracji:

- użytkownik: `krzkot`,
- katalog domowy: `/home/krzkot`,
- ważny katalog: `/home/krzkot/STUDIA`,
- repozytorium Borg: `/home/DATA2/borg/debian-home`,
- paczka awaryjna klucza i hasła: `/home/DATA1/borg-recovery-debian-home.tar.gz`,
- automatyczny backup: codziennie o 03:00 przez cron.

---

## 1. Dlaczego Borg zamiast zwykłego `tar.gz`

Poprzedni backup wyglądał mniej więcej tak:

```cron
0 3 * * * tar -zcf /home/DATA1/STUDIA.tgz /home/krzkot/STUDIA/
0 3 * * 1 tar -zcf /home/DATA1/home_krzkot.tgz /home/krzkot/
0 3 * * * rcopy /home/krzkot/STUDIA /home/DATA1/
```

Problemy z takim podejściem:

1. Archiwa `.tgz` są nadpisywane.
2. Brakuje historii wersji.
3. Jeśli plik zostanie skasowany i backup się nadpisze, można stracić poprzednią wersję.
4. Pełne archiwa zajmują dużo miejsca.
5. Brakuje wygodnego testu odtwarzania.
6. Brakuje deduplikacji.

Borg rozwiązuje te problemy, ponieważ:

- robi snapshoty,
- zapisuje głównie zmiany,
- kompresuje dane,
- deduplikuje pliki i fragmenty plików,
- może szyfrować repozytorium,
- pozwala łatwo odtwarzać pojedyncze pliki, katalogi albo całe archiwa.

---

## 2. Instalacja

Na Debianie najlepiej zainstalować Borga z pakietów systemowych:

```bash
sudo apt update
sudo apt install borgbackup
borg --version
```

Do backupu hosta nie warto uruchamiać Borga w Dockerze, bo program powinien bezpośrednio widzieć system plików, właścicieli, grupy, uprawnienia i linki symboliczne.

---

## 3. Przygotowanie katalogu repozytorium

Repozytorium backupu będzie w:

```text
/home/DATA2/borg/debian-home
```

Tworzymy katalog nadrzędny:

```bash
sudo mkdir -p /home/DATA2/borg
sudo chown root:root /home/DATA2/borg
sudo chmod 700 /home/DATA2/borg
```

---

## 4. Przygotowanie passphrase

Tworzymy plik z hasłem do repozytorium:

```bash
sudo mkdir -p /root/.config/borg

sudo openssl rand -base64 32 | sudo tee /root/.config/borg/debian-home.passphrase >/dev/null

sudo chmod 600 /root/.config/borg/debian-home.passphrase
```

Sprawdzenie:

```bash
sudo ls -l /root/.config/borg/debian-home.passphrase
```

Powinno być coś w stylu:

```text
-rw------- 1 root root ...
```

---

## 5. Inicjalizacja szyfrowanego repozytorium

Tworzymy repozytorium Borg:

```bash
sudo BORG_PASSCOMMAND='cat /root/.config/borg/debian-home.passphrase' \
borg init --encryption=repokey-blake2 /home/DATA2/borg/debian-home
```

Tryb:

```text
repokey-blake2
```

oznacza, że:

- dane są szyfrowane,
- klucz jest przechowywany w repozytorium,
- klucz jest zabezpieczony passphrase,
- do odzyskania danych potrzebne są repozytorium i passphrase.

---

## 6. Eksport klucza awaryjnego

Po inicjalizacji repozytorium eksportujemy klucz:

```bash
sudo BORG_PASSCOMMAND='cat /root/.config/borg/debian-home.passphrase' \
borg key export /home/DATA2/borg/debian-home /root/borg-key-debian-home.txt

sudo chmod 600 /root/borg-key-debian-home.txt
```

Sprawdzenie:

```bash
sudo ls -lh /root/borg-key-debian-home.txt
```

---

## 7. Paczka awaryjna z kluczem i hasłem

Tworzymy katalog recovery:

```bash
sudo mkdir -p /root/borg-recovery-debian-home
```

Kopiujemy klucz i passphrase:

```bash
sudo cp /root/borg-key-debian-home.txt /root/borg-recovery-debian-home/
sudo cp /root/.config/borg/debian-home.passphrase /root/borg-recovery-debian-home/
```

Dodajemy README:

```bash
sudo sh -c 'cat > /root/borg-recovery-debian-home/README.txt' <<'EOF'
Borg backup recovery info

Repository:
    /home/DATA2/borg/debian-home

Example list command:
    BORG_PASSCOMMAND="cat debian-home.passphrase" borg list /path/to/debian-home

Example extract command:
    BORG_PASSCOMMAND="cat debian-home.passphrase" borg extract /path/to/debian-home::ARCHIVE_NAME home/krzkot/some_file

Important:
    Keep this passphrase and exported key outside the original system.
EOF
```

Pakujemy katalog recovery:

```bash
sudo tar -czf /root/borg-recovery-debian-home.tar.gz -C /root borg-recovery-debian-home
sudo chmod 600 /root/borg-recovery-debian-home.tar.gz
```

Kopiujemy paczkę na drugi dysk:

```bash
sudo cp /root/borg-recovery-debian-home.tar.gz /home/DATA1/
sudo chmod 600 /home/DATA1/borg-recovery-debian-home.tar.gz
sudo ls -lh /home/DATA1/borg-recovery-debian-home.tar.gz
```

Ten plik warto dodatkowo skopiować poza komputer, np. na pendrive, NAS albo inny komputer.

---

## 8. Pierwszy backup testowy katalogu `STUDIA`

```bash
sudo BORG_PASSCOMMAND='cat /root/.config/borg/debian-home.passphrase' \
borg create \
    --stats \
    --progress \
    --compression zstd,6 \
    /home/DATA2/borg/debian-home::studia-test-{now:%Y-%m-%d_%H-%M} \
    /home/krzkot/STUDIA
```

Lista archiwów:

```bash
sudo BORG_PASSCOMMAND='cat /root/.config/borg/debian-home.passphrase' \
borg list /home/DATA2/borg/debian-home
```

Drugi backup tego samego katalogu powinien dopisać bardzo mało danych dzięki deduplikacji.

---

## 9. Pełny backup przed dużą aktualizacją systemu

Przed aktualizacją systemu warto zrobić ręczny snapshot:

```bash
sudo BORG_PASSCOMMAND='cat /root/.config/borg/debian-home.passphrase' \
borg create \
    --stats \
    --progress \
    --compression zstd,6 \
    --exclude-caches \
    --exclude '/home/krzkot/.cache' \
    --exclude '/home/krzkot/.local/share/Trash' \
    --exclude '/home/krzkot/Downloads' \
    --exclude '/home/krzkot/.thumbnails' \
    --exclude '/home/krzkot/.npm' \
    --exclude '/home/krzkot/.cache/pip' \
    /home/DATA2/borg/debian-home::before-trixie-final-{now:%Y-%m-%d_%H-%M} \
    /home/krzkot \
    /etc \
    /root/borg-recovery-debian-home.tar.gz
```

Sprawdzenie:

```bash
sudo BORG_PASSCOMMAND='cat /root/.config/borg/debian-home.passphrase' \
borg list /home/DATA2/borg/debian-home
```

Przykładowy stan repozytorium:

```text
studia-test-2026-04-28_10-58
auto-debian-2026-04-28_16-13
before-trixie-final-2026-04-28_16-26
auto-debian-2026-04-28_16-33
```

---

## 10. Test odtwarzania pliku

Sam fakt, że backup się zrobił, nie wystarcza. Trzeba sprawdzić restore.

Ustawiamy zmienne:

```bash
export BORG_REPO="/home/DATA2/borg/debian-home"
export ARCHIVE="before-trixie-final-2026-04-28_16-26"
```

Wybieramy mały plik z archiwum:

```bash
TEST_PATH=$(sudo BORG_PASSCOMMAND='cat /root/.config/borg/debian-home.passphrase' \
borg list --format '{size} {path}{NL}' "$BORG_REPO::$ARCHIVE" \
| awk '$1 > 0 && $1 < 10485760 { $1=""; sub(/^ /,""); print; exit }')

echo "Wybrany plik:"
echo "$TEST_PATH"
```

Odtwarzamy do `/tmp`:

```bash
rm -rf /tmp/borg-restore-full-test
mkdir -p /tmp/borg-restore-full-test
cd /tmp/borg-restore-full-test

sudo BORG_PASSCOMMAND='cat /root/.config/borg/debian-home.passphrase' \
borg extract "$BORG_REPO::$ARCHIVE" "$TEST_PATH"

find /tmp/borg-restore-full-test -type f -ls | head
```

Po teście:

```bash
cd ~
rm -rf /tmp/borg-restore-full-test
```

---

## 11. Skrypt automatycznego backupu

Tworzymy plik:

```bash
sudo nano /usr/local/sbin/backup-krzkot-borg.sh
```

Treść:

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

export BORG_REPO="/home/DATA2/borg/debian-home"
export BORG_PASSCOMMAND="cat /root/.config/borg/debian-home.passphrase"

LOG="/var/log/backup-krzkot-borg.log"

exec >> "$LOG" 2>&1

echo
echo "===== BACKUP START: $(date -Is) ====="

borg create \
    --stats \
    --compression zstd,6 \
    --exclude-caches \
    --exclude '/home/krzkot/.cache' \
    --exclude '/home/krzkot/.local/share/Trash' \
    --exclude '/home/krzkot/Downloads' \
    --exclude '/home/krzkot/.thumbnails' \
    --exclude '/home/krzkot/.npm' \
    --exclude '/home/krzkot/.cache/pip' \
    ::'auto-{hostname}-{now:%Y-%m-%d_%H-%M}' \
    /home/krzkot \
    /etc \
    /root/borg-recovery-debian-home.tar.gz

echo "===== PRUNE START: $(date -Is) ====="

borg prune \
    --list \
    --glob-archives 'auto-*' \
    --keep-daily 14 \
    --keep-weekly 8 \
    --keep-monthly 12

echo "===== COMPACT START: $(date -Is) ====="
borg compact

echo "===== CHECK START: $(date -Is) ====="
borg check --archives-only --last 3

echo "===== BACKUP END: $(date -Is) ====="
```

Nadanie praw:

```bash
sudo chmod 700 /usr/local/sbin/backup-krzkot-borg.sh
```

Test ręczny:

```bash
sudo /usr/local/sbin/backup-krzkot-borg.sh
```

Log:

```bash
sudo tail -100 /var/log/backup-krzkot-borg.log
```

---

## 12. Dlaczego `prune` ma `--glob-archives 'auto-*'`

W skrypcie używamy:

```bash
borg prune \
    --list \
    --glob-archives 'auto-*' \
    --keep-daily 14 \
    --keep-weekly 8 \
    --keep-monthly 12
```

To jest ważne, bo bez tego Borg może usuwać również ręczne snapshoty, np.:

```text
before-trixie-final-...
```

Dzięki `--glob-archives 'auto-*'` retencja działa tylko na backupy automatyczne:

```text
auto-debian-YYYY-MM-DD_HH-MM
```

Ręczne snapshoty zostają nietknięte.

---

## 13. Test `prune` na sucho

Przed zaufaniem retencji warto wykonać:

```bash
sudo BORG_PASSCOMMAND='cat /root/.config/borg/debian-home.passphrase' \
borg prune \
    --dry-run \
    --list \
    --glob-archives 'auto-*' \
    --keep-daily 14 \
    --keep-weekly 8 \
    --keep-monthly 12 \
    /home/DATA2/borg/debian-home
```

Wynik powinien dotyczyć tylko archiwów zaczynających się od `auto-*`.

---

## 14. Cron

Edytujemy crona użytkownika:

```bash
crontab -e
```

Stare wpisy należy zakomentować:

```cron
#0 3 * * * tar -zcf /home/DATA1/STUDIA.tgz /home/krzkot/STUDIA/
#0 3 * * 1 tar -zcf /home/DATA1/home_krzkot.tgz /home/krzkot/
#0 3 * * * rcopy /home/krzkot/STUDIA /home/DATA1/
```

Dodajemy nowy wpis:

```cron
0 3 * * * /usr/bin/flock -n /tmp/backup-krzkot-borg.lock /usr/local/sbin/backup-krzkot-borg.sh
```

Sprawdzenie:

```bash
crontab -l
```

`flock` zapobiega uruchomieniu kolejnego backupu, jeśli poprzedni jeszcze trwa.

---

## 15. Codzienne używanie

### Lista archiwów

```bash
sudo BORG_PASSCOMMAND='cat /root/.config/borg/debian-home.passphrase' \
borg list /home/DATA2/borg/debian-home
```

### Informacje o repozytorium

```bash
sudo BORG_PASSCOMMAND='cat /root/.config/borg/debian-home.passphrase' \
borg info /home/DATA2/borg/debian-home
```

### Sprawdzenie ostatnich archiwów

```bash
sudo BORG_PASSCOMMAND='cat /root/.config/borg/debian-home.passphrase' \
borg check --archives-only --last 3 /home/DATA2/borg/debian-home
```

### Podgląd logu

```bash
sudo tail -100 /var/log/backup-krzkot-borg.log
```

### Ostatnie archiwa

```bash
sudo BORG_PASSCOMMAND='cat /root/.config/borg/debian-home.passphrase' \
borg list --last 10 /home/DATA2/borg/debian-home
```

---

## 16. Odtwarzanie pojedynczego pliku

Najpierw lista archiwów:

```bash
sudo BORG_PASSCOMMAND='cat /root/.config/borg/debian-home.passphrase' \
borg list /home/DATA2/borg/debian-home
```

Podgląd zawartości konkretnego archiwum:

```bash
sudo BORG_PASSCOMMAND='cat /root/.config/borg/debian-home.passphrase' \
borg list /home/DATA2/borg/debian-home::NAZWA_ARCHIWUM | less
```

Odtworzenie pojedynczego pliku do `/tmp/restore`:

```bash
mkdir -p /tmp/restore
cd /tmp/restore

sudo BORG_PASSCOMMAND='cat /root/.config/borg/debian-home.passphrase' \
borg extract /home/DATA2/borg/debian-home::NAZWA_ARCHIWUM home/krzkot/sciezka/do/pliku
```

Uwaga: ścieżki w archiwum nie zaczynają się od `/`.

Przykład:

```text
home/krzkot/STUDIA/plik.txt
```

---

## 17. Odtwarzanie całego katalogu

Przykład: odtworzenie katalogu `STUDIA` do `/tmp/restore`:

```bash
mkdir -p /tmp/restore
cd /tmp/restore

sudo BORG_PASSCOMMAND='cat /root/.config/borg/debian-home.passphrase' \
borg extract /home/DATA2/borg/debian-home::NAZWA_ARCHIWUM home/krzkot/STUDIA
```

Dane zostaną odtworzone pod:

```text
/tmp/restore/home/krzkot/STUDIA
```

---

## 18. Przywracanie po awarii systemu

Minimalnie potrzebne są:

```text
1. repozytorium Borg:
   /home/DATA2/borg/debian-home

2. passphrase:
   debian-home.passphrase

3. najlepiej także eksport klucza:
   borg-key-debian-home.txt
```

Przykład na nowym systemie:

```bash
sudo apt update
sudo apt install borgbackup

mkdir -p /tmp/restore
cd /tmp/restore

BORG_PASSCOMMAND="cat /ścieżka/do/debian-home.passphrase" \
borg list /ścieżka/do/debian-home

BORG_PASSCOMMAND="cat /ścieżka/do/debian-home.passphrase" \
borg extract /ścieżka/do/debian-home::NAZWA_ARCHIWUM home/krzkot/STUDIA
```

---

## 19. Sprawdzenie stanu repozytorium

Szybki check ostatnich archiwów:

```bash
sudo BORG_PASSCOMMAND='cat /root/.config/borg/debian-home.passphrase' \
borg check --archives-only --last 3 /home/DATA2/borg/debian-home
```

Pełniejsze sprawdzenie może trwać długo:

```bash
sudo BORG_PASSCOMMAND='cat /root/.config/borg/debian-home.passphrase' \
borg check /home/DATA2/borg/debian-home
```

---

## 20. Czyszczenie starych archiwów testowych

Po upewnieniu się, że backup automatyczny i snapshot `before-trixie-final-*` działają, można usunąć stare archiwa testowe, np.:

```bash
sudo BORG_PASSCOMMAND='cat /root/.config/borg/debian-home.passphrase' \
borg delete /home/DATA2/borg/debian-home::studia-test-2026-04-28_10-58

sudo BORG_PASSCOMMAND='cat /root/.config/borg/debian-home.passphrase' \
borg compact /home/DATA2/borg/debian-home
```

Nie trzeba tego robić od razu.

---

## 21. Najważniejsze zasady

1. Nie kasować repozytorium Borg bez upewnienia się, że istnieje inna kopia danych.
2. Trzymać passphrase i wyeksportowany klucz poza głównym systemem.
3. Regularnie sprawdzać log:
   ```bash
   sudo tail -100 /var/log/backup-krzkot-borg.log
   ```
4. Raz na jakiś czas wykonać test restore.
5. Przed dużymi operacjami, np. upgrade Debiana, robić ręczny snapshot:
   ```text
   before-trixie-final-...
   ```
6. W `prune` używać `--glob-archives 'auto-*'`, żeby nie usunąć ręcznych snapshotów.

---

## 22. Szybka checklista

### Czy backup działa?

```bash
sudo tail -100 /var/log/backup-krzkot-borg.log
```

### Jakie są archiwa?

```bash
sudo BORG_PASSCOMMAND='cat /root/.config/borg/debian-home.passphrase' \
borg list /home/DATA2/borg/debian-home
```

### Czy repo jest OK?

```bash
sudo BORG_PASSCOMMAND='cat /root/.config/borg/debian-home.passphrase' \
borg check --archives-only --last 3 /home/DATA2/borg/debian-home
```

### Gdzie jest repo?

```text
/home/DATA2/borg/debian-home
```

### Gdzie jest hasło?

```text
/root/.config/borg/debian-home.passphrase
```

### Gdzie jest klucz?

```text
/root/borg-key-debian-home.txt
```

### Gdzie jest paczka recovery?

```text
/root/borg-recovery-debian-home.tar.gz
/home/DATA1/borg-recovery-debian-home.tar.gz
```

### Gdzie jest skrypt?

```text
/usr/local/sbin/backup-krzkot-borg.sh
```

### Gdzie jest log?

```text
/var/log/backup-krzkot-borg.log
```
