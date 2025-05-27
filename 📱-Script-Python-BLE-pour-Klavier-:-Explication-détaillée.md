# 📱 Script Python BLE pour Klavier : Explication détaillée

Ce script Python est destiné à un **microcontrôleur (CircuitPython)** qui agit comme un **clavier et une souris Bluetooth** (HID) en recevant des commandes via **USB** (depuis l’application Android) et en les transmettant à l’ordinateur via **Bluetooth**.

---

## 🗂️ Importations principales

```python
import adafruit_ble
from adafruit_ble.advertising import Advertisement
from adafruit_ble.advertising.standard import ProvideServicesAdvertisement
from adafruit_ble.services.standard.hid import HIDService
from adafruit_ble.services.standard.device_info import DeviceInfoService
from adafruit_hid.keyboard import Keyboard
from adafruit_hid.keyboard_layout_us import KeyboardLayoutUS
from adafruit_hid.keyboard_layout_fr import KeyboardLayoutFR
from adafruit_hid.keycode import Keycode
from adafruit_hid.mouse import Mouse
import board
import digitalio
````

* 📡 `adafruit_ble` : Gestion du Bluetooth Low Energy.
* 🖱️ `adafruit_hid` : Fournit les classes pour simuler un clavier/souris HID.
* 💡 `board` et `digitalio` : Contrôle des LED pour le débogage.

---

## 🧩 Configuration Bluetooth et HID

```python
hid = HIDService()
device_info = DeviceInfoService(software_revision=adafruit_ble.__version__, manufacturer="Adafruit Industries")
advertisement = ProvideServicesAdvertisement(hid)
advertisement.appearance = 961
scan_response = Advertisement()
scan_response.complete_name = "CircuitPython HID"

ble = adafruit_ble.BLERadio()
if not ble.connected:
    print("advertising")
    ble.start_advertising(advertisement, scan_response)
else:
    print("already connected")
    print(ble.connections)
```

* 📡 **BLE et HID** : Initialisent les services Bluetooth (HID pour clavier/souris).
* 📢 **Annonce BLE** : `advertisement` contient les informations du périphérique BLE.
* 🔄 **Démarre la publicité BLE** si aucun appareil n’est connecté (`ble.start_advertising(...)`).

---

## ⌨️ Clavier et souris

```python
k = Keyboard(hid.devices)
kl = KeyboardLayoutFR(k)
m = Mouse(hid.devices)
layout = "FR"
```

* Crée un **clavier** (`k`), un **layout de clavier** (`kl`) et une **souris** (`m`).
* Par défaut, le **layout est français (FR)**.

---

## 🌈 LED de débogage

```python
led_red = digitalio.DigitalInOut(board.LED_RED)
led_green = digitalio.DigitalInOut(board.LED_GREEN)
led_blue = digitalio.DigitalInOut(board.LED_BLUE)

led_red.direction = digitalio.Direction.OUTPUT
led_green.direction = digitalio.Direction.OUTPUT
led_blue.direction = digitalio.Direction.OUTPUT
```

* Contrôle des LEDs pour indiquer l’état du script (optionnel pour débogage).

---

## 🪄 Identifiants de commandes (macros et souris)

Le script utilise des **identifiants spécifiques** (ex. : `#$001` pour `Ctrl+C`, `#$M01` pour clic souris) pour reconnaître les actions à exécuter.

---

## ⚙️ Fonctions de traitement des actions

### 1️⃣ Macros clavier

```python
def macroAction(_str):
    if _str == idControlC:
        k.press(Keycode.CONTROL, Keycode.C)
        k.release_all()
    ...
```

* Selon l’identifiant (`_str`), envoie la combinaison de touches correspondante (ex. `Ctrl+C`, `Ctrl+V`, `Ctrl+A`, etc.).

---

### 2️⃣ Actions souris

```python
def mouseAction(_str):
    if _str == idMouseLeftClick:
        m.click(Mouse.LEFT_BUTTON)
    ...
```

* Gère les clics gauche/droit, les mouvements (`m.move`), et les appuis longs (drag).

---

### 3️⃣ Changement de layout clavier

```python
def layoutAction(_str):
    global kl, layout
    if _str == idUsLayout:
        kl = KeyboardLayoutUS(k)
        layout = "US"
    ...
```

* Permet de changer le **layout de clavier** (US ou FR) en temps réel.

---

## 🔁 Boucle principale

```python
while True:
    while not ble.connected:
        pass

    while ble.connected:
        _str = input()  # reçoit la commande via USB
        ...
```

* ⏳ **Attente de la connexion Bluetooth**.
* 🎧 **Lecture des commandes** : `input()` reçoit les instructions envoyées depuis l’application Android (via USB).
* 🔧 Appelle la fonction appropriée selon la commande :

  * Préfixe `#$0` → `macroAction()`
  * Préfixe `#$M` → `mouseAction()`
  * Commande layout → `layoutAction()`
  * Touche `Backspace` ou `Enter`
* 🖋️ **Si aucune commande spéciale**, écrit directement le texte via `kl.write()`.

---

## ✏️ Résumé des fonctionnalités

✅ Publicité Bluetooth pour se connecter comme périphérique HID
✅ Exécution des macros clavier (copier-coller, etc.)
✅ Contrôle de la souris (clics, mouvements)
✅ Changement de layout dynamique (FR ↔️ US)
✅ Saisie de texte libre envoyée via Bluetooth

---

## 🔎 Exemple de cycle complet

1️⃣ L’utilisateur effectue une action sur l’app Klavier (ex. : appui sur `Ctrl+C`).
2️⃣ Le microcontrôleur reçoit la commande par l’USB (`input()`).
3️⃣ Il identifie l’action et l’exécute en Bluetooth :

* **Si c’est une macro** (ex. `#$001`), il la joue.
* **Si c’est un mouvement souris** (ex. `#$M01`), il le joue.
* **Sinon**, il écrit directement le texte sur l’ordinateur.
  4️⃣ L’ordinateur reçoit la saisie comme si un clavier/souris physique était branché.

---

