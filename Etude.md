# Introduction

L'application **Klavier** transforme un appareil Android (téléphone) en  
clavier et souris pour ordinateur, en utilisant un microcontrôleur comme pont entre  
les deux via USB (Android ↔ microcontrôleur) et Bluetooth (microcontrôleur ↔ PC).  
Cette étude vise à comprendre les usages, les avantages et les limites de Klavier  
pour des tâches de programmation courantes, en situation réelle. L’objectif est  
d’évaluer comment les utilisateurs interagissent avec l’interface tactile comme  
substitut à un clavier physique, en particulier dans un contexte exigeant comme  
l’écriture de code.

---

# Appareils

Les participants utiliseront le matériel suivant :  
- Un téléphone Android équipé de l’application Klavier.  
- Un microcontrôleur Xiao nRF52840 Sense, configuré avec un script Python  
  pour recevoir des commandes via USB (depuis le téléphone) et transmettre des  
  signaux Bluetooth (vers l’ordinateur) en tant que périphérique HID  
  (clavier/souris).  
- Un ordinateur (portable ou de bureau) avec prise en charge  
  Bluetooth pour recevoir les interactions simulées.  
- Un câble USB-C vers USB-C à angle droit (90°), permettant une connexion  
  ergonomique entre la tablette et le microcontrôleur, réduisant  
  l’encombrement et facilitant l’usage tactile.

---

# Procédure

Pendant 30 minutes, les participants utiliseront tour à tour :  
- L’**ordinateur** (avec clavier et souris physique) pour faire la saisie et la navigation.  
- L’**application Klavier** (téléphone + microcontrôleur) comme clavier et souris virtuels.  

L'objectif est de comparer les performances et l'expérience utilisateur entre ces deux modes de saisie pour des tâches de programmation (écriture de code, navigation dans l’éditeur, exécution de commandes).  

L'application sera configurée avec :  
- Un clavier virtuel avec autocomplétions (clavier virtuel avec aide intelligente, entrée gestuelle).  
- La fonction souris (trackpad virtuel).  
- Des macros prédéfinies (par exemple : `build`, `run`, `git commit`).  
- Le layout QWERTY ou AZERTY selon la préférence.

Un journal des actions sera enregistré :  
- Touche pressée.  
- Usage des macros (copier-coller).  
- Mouvements de souris.  
- Sélection de texte (similaires aux raccourcis de type Ctrl+C, Ctrl+V, flèches, etc.).  
- Temps d’utilisation.

Un questionnaire et une entrevue semi-structurée seront administrés à la fin.

Les participants (10 étudiants ou développeurs débutants) utiliseront le **même ordinateur** fourni par l’équipe de recherche, afin de garantir des conditions de test identiques pour tous.  
Ils n’utiliseront **pas leur propre PC**. Le téléphone Android (équipé de Klavier) et le microcontrôleur seront également fournis par l’équipe.

➡️ **Procédure de rotation** :  
- Les **5 premiers participants** commenceront par utiliser l’**application Klavier** (clavier/souris virtuels) pour suivre le tutoriel, puis referont le même tutoriel directement sur l’**ordinateur** (clavier/souris physique).  
- Les **5 autres participants** commenceront par utiliser l’**ordinateur** pour suivre le tutoriel, puis referont le même tutoriel en utilisant **Klavier**.  

👉 Cette approche permettra de comparer objectivement les performances et le confort d’utilisation entre un clavier/souris physique et l’application Klavier.

## Variables indépendantes

- Le dispositif utilisé (Klavier ou ordinateur classique).  
- L’ordre de passage (premier ou deuxième outil utilisé).  

## Variables dépendantes

- La vitesse de frappe (mots/minute, caractères/minute).  
- Le taux d’erreurs (nombre de fautes de frappe).  
- Le nombre de mouvements de souris et de clics.  
- Le temps global pour réaliser chaque étape du tutoriel.  
- Les mesures qualitatives recueillies dans les retours finaux.

---

# Résultats attendus

L’étude vise à :  
- Quantifier le nombre d’interactions via Klavier (mouvements souris, frappes, macros utilisées).  
- Identifier les gestes ou fonctions les plus fréquemment utilisés.  
- Évaluer la charge cognitive liée à l’utilisation d’un clavier tactile distant.  
- Comparer les performances et la satisfaction utilisateur par rapport à un clavier physique classique.  
- Relever les limitations perçues (latence, précision, confort).  
- Obtenir des suggestions d’amélioration via les retours qualitatifs.

---

## 🟣 Avant de commencer le tutoriel

👉 Chaque participant va écrire **10 phrases** sur un site de test de frappe en ligne, comme :  
- [10FastFingers](https://10fastfingers.com/typing-test/french)  
- [TypingTest.com](https://www.typingtest.com/)

✅ Les logiciels enregistrent automatiquement :  
- La vitesse de frappe (mots ou caractères/minute).  
- Le taux d’erreurs.  
- Le temps total.
---
