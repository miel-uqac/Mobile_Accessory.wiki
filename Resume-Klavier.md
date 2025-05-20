# 📱 Résumé d’application mobile

## 🆔 Nom de l’application  
**Klavier**

---

## 📝 Description générale  
Klavier est une application Android conçue pour transformer une **tablette ou un téléphone** en **clavier et souris pour ordinateur**. Elle fonctionne avec l’aide d’un **microcontrôleur**, qui sert d’intermédiaire entre l’appareil Android et le PC. Le microcontrôleur est connecté :  
- en **USB** à l’appareil Android  
- en **Bluetooth** à l’ordinateur  

Grâce à cette configuration, l’utilisateur peut taper du texte, contrôler la souris, ou encore exécuter des **macros personnalisées** à partir de l’écran tactile.

---

## 🚀 Fonctionnalités principales  
- **Clavier virtuel** avec autocomplétion et correction, pour une frappe rapide et précise  
- **Color picker** intégré, utile notamment pour modifier la couleur de LED RGB connectées  
- **Création de macros**, c’est-à-dire d’actions automatisées (ex. : écrire un message, lancer une commande)  
- **Choix du layout de clavier** : AZERTY, QWERTY, etc., selon les préférences de l’utilisateur  
- **Contrôle de la souris** via un mode trackpad tactile

---

## 🛠️ Fonctionnement technique  
Lors du lancement de l’application :  
1. Elle **détecte la connexion USB** avec un microcontrôleur compatible.  
2. Le microcontrôleur, équipé d’un **code Python**, reçoit des instructions via USB.  
3. Ces instructions (touches, macros, couleurs) sont ensuite **transmises par Bluetooth** à l’ordinateur, en simulant un clavier ou une souris.

### 📐 Architecture côté Android  
- L’application demande les **permissions USB** nécessaires.  
- Elle utilise **Jetpack Compose** pour l’interface.  
- L’architecture est basée sur des **ViewModels** :  
  - `USBViewModel` gère la communication USB  
  - `SettingViewModel` gère les préférences utilisateur (thème, clavier, etc.)  

La classe `MainActivity` est le point d’entrée principal :  
- Elle gère les permissions  
- Elle surveille les événements USB  
- Elle initialise l’interface

---

## 🏁 Conclusion  
Klavier est une application fonctionnelle et innovante qui combine **matériel (microcontrôleur)** et **logiciel (Android + Python)** pour offrir une alternative aux périphériques traditionnels. Elle peut servir dans de nombreux contextes : saisie de texte, navigation, automatisation de tâches.

Ce projet m’a permis de mieux comprendre :  
- La **communication entre Android et un périphérique externe**  
- L’**architecture logicielle d’une application Android moderne**  
- L’intégration de **Jetpack Compose** et des **ViewModels** dans une application connectée

Il s’agit d’un bon exemple de projet mêlant ingénierie logicielle, électronique et expérience utilisateur.
