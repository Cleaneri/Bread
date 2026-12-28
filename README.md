![Bread Logo](icon.png)
# 🥖 Bread Programming Language (v2.0)

> 🌐 **Language / Dil:** [English](#-english-documentation) | [Türkçe](#-türkçe-dokümantasyon)

---

## 🇬🇧 English Documentation

**Bread** is a fast, lightweight, strictly-structured programming language powered by a native **C++17** runtime engine (`Bread.exe`). Designed with a custom semicolon-terminated syntax, built-in object storage, and an integrated CLI inspector, Bread operates independently without requiring Python or administrator (UAC) privileges.

### ✨ Key Features
* **Native C++17 Engine:** Compiled directly to machine code for instant startup and high-speed execution.
* **Zero-UAC Installation:** Installs per-user (`HKCU`) with custom file icons and context-menu integration (`Open with Bread`).
* **Built-in Storage & Crash Logs:** Native `.bros` database persistence and automatic `.bruh` runtime error reporting with an integrated terminal editor.
* **Official VS Code Extension:** Full syntax highlighting available directly on the Visual Studio Marketplace under **`Bread Programming Language Extension`** by **TMOEfeTacev**.

### 📁 File Ecosystem

| Extension | Full Name | Purpose |
| :--- | :--- | :--- |
| **`.br`** | **B**read **R**untime Code | Main source code file executed by `Bread.exe`. |
| **`.bros`** | **B**read **R**eadable **O**bject **S**torage | Persistent list/array database. Double-clicking opens the built-in CLI Editor. |
| **`.bruh`** | **B**read **R**untime **U**nexpected **H**alt Log | Automatic exception report generated on runtime errors. |

### 🚀 Installation & Setup
1. Download **`BreadSetup_v2.0.exe`** from the **Releases** section on the right side of this repository and run it (no admin password required).
2. Open **Visual Studio Code**, go to Extensions (`Ctrl + Shift + X`), search for **`Bread Language Support`** by **TMOEfeTacev**, and click **Install**.
3. Double-click any `.br` file to run it immediately.

### 📖 Syntax & Command Reference

#### 1. Environment Loaders
Placed at the top of `.br` files to declare runtime modules:
* `in[CON]` : Console / Terminal execution mode.
* `in[MATH]` : Mathematical functions and RNG engine.
* `in[IO]` : Standard input/output streams.

#### 2. Variables & Operators
Every statement must end with a semicolon (`;`).
```python
balance = 1000;
cost = 250 * 2;
```

#### 3. Core Commands & Built-in Functions
* `show(expr);` : Prints text, variables, or concatenated strings (`+`) to the console.
* `ask();` : Reads user input from the keyboard.
* `clear;` / `exit;` : Clears the console screen / terminates the program.
* `load liste;` / `save liste;` : Loads or saves array data to the `.bros` file.
* `add <val> to liste;` : Appends a new item to the storage list.
* `liste[index] = <val>;` : Updates a specific index in the list.
* `randomNum(min, max)` : Generates a random integer within range.
* `size(liste)` : Returns the total element count of the list.
* `sqrt(num)` : Calculates the square root of a number.

#### 4. Flow Control
```python
label loop_start
if balance < 500 goto low_funds;
goto loop_start;

label low_funds
show("[BRUH!] Insufficient balance!");
exit;
```

---

## 🇹🇷 Türkçe Dokümantasyon

**Bread**, tamamen saf **C++17** ile yazılmış bağımsız çalışma zamanı motoruna (`Bread.exe`) sahip, hızlı, hafif ve katı kurallı bir programlama dilidir. Noktalı virgül (`;`) tabanlı sözdizimi, dahili veri tabanı sistemi ve gömülü terminal düzenleyicisi ile Python'a veya yönetici iznine (UAC) ihtiyaç duymadan çalışır.

### ✨ Öne Çıkan Özellikler
* **Saf C++17 Motoru:** Doğrudan makine diline derlendiği için anında açılır ve yüksek hızda çalışır.
* **UAC İstemeyen Kurulum:** Yönetici şifresi gerektirmeden kullanıcı dizinine (`HKCU`) kurulur, tüm uzantılara özel ikonlarını atar ve sağ tık menüsüne eklenir.
* **Dahili Veri Deposu ve Hata Günlüğü:** `.bros` veri tabanı ve `.bruh` hata raporları doğrudan `Bread.exe` içindeki düzenleyici ile açılıp düzenlenebilir.
* **Resmi VS Code Eklentisi:** Visual Studio Marketplace üzerinden **TMOEfeTacev** yayıncısına ait **`Bread Language Support`** eklentisi tek tıkla kurulabilir.

### 📁 Dosya Ekosistemi

| Uzantı | Açılımı | Görevi |
| :--- | :--- | :--- |
| **`.br`** | **B**read **R**untime Code | `Bread.exe` tarafından çalıştırılan ana kaynak kod dosyası. |
| **`.bros`** | **B**read **R**eadable **O**bject **S**torage | Kalıcı veri deposu. Çift tıklandığında dahili CLI Düzenleyici ile açılır. |
| **`.bruh`** | **B**read **R**untime **U**nexpected **H**alt Log | Çalışma zamanı hatalarında otomatik oluşturulan resmi hata günlüğü. |

### 🚀 Kurulum
1. Bu deponun sağ tarafındaki **Releases (Sürümler)** bölümünden **`BreadSetup_v2.0.exe`** dosyasını indirin ve kurun (yönetici izni istemez).
2. **VS Code** Eklentiler (`Ctrl + Shift + X`) bölümünden **TMOEfeTacev** yayıncısına ait **`Bread Programming Language Extension`** eklentisini kurun.
3. Herhangi bir `.br` dosyasına çift tıklayarak çalıştırın.

---

### 👨‍💻 Author / Geliştirici
**TMO EfeTacev** — *Creator & Lead Architect of Bread Programming Language*
