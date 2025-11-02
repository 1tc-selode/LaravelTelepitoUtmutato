# Laravel Telepítési Útmutató (Windows + Composer)

Ez a dokumentum bemutatja a két leggyakoribb módszert a Laravel telepítésére Windows alatt:
1. Composerrel (egyszerű, közvetlen módszer)
2. Laravel Installerrel (globális telepítés, gyorsabb projektindítás)

---

## 1. Telepítés Composerrel (egyszerűbb módszer)

Ez a legegyszerűbb és leggyakrabban használt megoldás, ha új Laravel projektet szeretnél létrehozni.

### Előfeltételek
Győződj meg róla, hogy ezek telepítve vannak a gépeden:

- PHP 8.1+
- Composer – https://getcomposer.org/
- MySQL vagy SQLite (adatbázis)
- (Opcionális) Node.js + npm – ha frontendet is használsz

---

### 1. Új projekt létrehozása Composerrel

```bash
composer create-project laravel/laravel project-nev
```

Ez letölti és telepíti a Laravel legfrissebb verzióját a `project-nev` mappába.

---

### 2. Belépés a projekt könyvtárba

```bash
cd project-nev
```

---

### 3. Alkalmazáskulcs generálása

Ha a telepítés nem tette meg automatikusan:

```bash
php artisan key:generate
```

---

### 4. Lokális szerver indítása

```bash
php artisan serve
```

Ez elindítja a beépített fejlesztői szervert.  
Nyisd meg a böngészőben:  
http://localhost:8000

---

### 5. (Opcionális) Adatbázis beállítás

A `.env` fájlban módosítsd például így:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=adatbazis_nev
DB_USERNAME=root
DB_PASSWORD=
```

Ezután futtasd a migrációkat:

```bash
php artisan migrate
```

---

## 2. Laravel telepítése Windows alatt (Laravel Installerrel)

Ez a módszer akkor hasznos, ha globálisan szeretnéd telepíteni a Laravel-t, és gyorsan szeretnél új projekteket létrehozni a `laravel new` paranccsal.

---

### 1. Telepítsd a PHP-t

Ha még nincs PHP-d:

Egyszerű megoldás:
- https://laragon.org/ (ajánlott Laravelhez)
- vagy https://www.apachefriends.org/hu/index.html

Ellenőrzés:

```bash
php -v
```

Ha látod a verziót (pl. PHP 8.2), akkor készen állsz.

---

### 2. Telepítsd a Composer-t

https://getcomposer.org/download/

A telepítő automatikusan beállítja, hogy a `composer` parancs elérhető legyen a parancssorban.

Ellenőrzés:

```bash
composer -V
```

---

### 3. Laravel Installer telepítése

Futtasd:

```bash
composer global require laravel/installer
```

Ez letölti a Laravel parancssori eszközt.

---

### 4. Composer “vendor/bin” elérési út hozzáadása a PATH-hoz

Ahhoz, hogy a `laravel` parancs működjön, a Windows-nak tudnia kell, hol találja.

Általában itt található:

```
C:\Users\<felhasználónév>\AppData\Roaming\Composer\vendor\bin
```

Add hozzá a PATH-hoz:

1. Win + R → sysdm.cpl → Enter  
2. Menj a Speciális fülre → Környezeti változók  
3. A Felhasználói PATH résznél kattints Szerkesztés  
4. Kattints Új → és írd be:
   ```
   C:\Users\<felhasználónév>\AppData\Roaming\Composer\vendor\bin
   ```
5. OK → OK → OK
6. Indítsd újra a parancssort (CMD / PowerShell)

---

### 5. Ellenőrizd a telepítést

```bash
laravel
```

Ha ezt látod:

```
Laravel Installer 5.x
Usage:
  command [options] [arguments]
```

akkor sikerült.

---

### 6. Új projekt létrehozása

Most már egyszerűen létrehozhatsz új projektet:

```bash
laravel new myproject
```

vagy konkrét mappába:

```bash
laravel new C:\web\myproject
```

Majd:

```bash
cd myproject
php artisan serve
```

A böngészőben nyisd meg:  
http://localhost:8000

---

## Összefoglalás

| Módszer | Parancs | Használat |
|----------|----------|-----------|
| Composerrel | `composer create-project laravel/laravel project-nev` | Egyszerű, közvetlen telepítés |
| Laravel Installerrel | `laravel new project-nev` | Gyors új projektekhez, globális telepítés után |

---

Készítette: Laravel Pro  
Ajánlott környezet: PHP 8.2+, Composer, Laragon
