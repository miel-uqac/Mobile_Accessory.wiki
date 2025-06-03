Cette page présente les méthodes utilisées pour **journaliser les interactions** (frappes clavier et mouvements de la souris) pendant les exercices de comparaison entre l'ordinateur et l’application *Klavier*.

# 📝 Méthodes de journalisation pour l’application Klavier

Dans le cadre de notre projet, il est essentiel de mettre en place une stratégie efficace de journalisation des interactions utilisateur afin d’analyser l’usage de l’application Klavier. Voici un aperçu des différentes méthodes étudiées, accompagnées de leurs avantages et inconvénients, puis une appréciation personnelle justifiée sur la solution la plus adaptée à notre contexte.

---

## 📌 Méthodes concrètes de journalisation

### 📱 Journalisation côté Android (dans l’application Klavier)

Puisque l’application Klavier contrôle directement l’interface utilisateur (clavier virtuel, trackpad, macros), il est logique d’y intégrer un module de journalisation.

**Approche technique proposée :**
- Utiliser un ViewModel avec une variable `MutableList<String>` ou une base de données locale (comme Room ou Realm) pour stocker les événements en temps réel.
- À chaque interaction utilisateur (touche pressée, macro activée, geste sur le trackpad), appeler une fonction du type :
  - `logEvent("type", "contenu", timestamp)`
- En fin de session, exporter les journaux au format :
  - Fichier texte ou CSV (`FileOutputStream`)
  - Envoi vers un serveur via une API REST, si disponible

---

### 🎛️ Journalisation côté microcontrôleur (Python / CircuitPython)

Pour tracer ce que le microcontrôleur envoie effectivement à l’ordinateur :
- Ajouter une fonction de logging dans le script Python qui enregistre chaque rapport HID transmis.
- Sauvegarder les événements dans un fichier local (stocké en mémoire interne ou sur carte SD).

Cela permet de vérifier les commandes réellement envoyées, indépendamment de l’interface Android.

---

### 🖥️ Observation côté PC

Pour obtenir une validation complète, on peut envisager d’observer l'effet réel sur l'ordinateur :
- Installer un keylogger logiciel (par exemple un script AutoHotKey ou un outil open source), strictement à des fins d’expérimentation contrôlée et éthique.
- Permet de vérifier la correspondance entre les événements envoyés par Klavier et ce qui est reçu sur le PC.

---

## ⏱️ Synchronisation et traçabilité

Pour que les données soient exploitables :
- Associer chaque session à un identifiant participant.
- Inclure des timestamps précis (à la milliseconde si possible).
- Utiliser un script Python, R ou Excel pour fusionner les données collectées à différents niveaux.

---

## 📝 Tableau récapitulatif

| Niveau           | Outil                         | Données collectées                                                  |
|------------------|------------------------------|----------------------------------------------------------------------|
| **Android**      | ViewModel + export CSV       | Interactions utilisateur : touches, macros, gestes trackpad          |
| **Microcontrôleur** | Script Python (logging interne) | Commandes HID envoyées au PC via Bluetooth                            |
| **PC**           | Keylogger logiciel           | Résultat final de la frappe sur l’ordinateur                          |
| **Fusion**       | Script Python/R/Excel        | Regroupement et analyse multi-source des logs                         |

---

## 🔍 Choix final : journalisation côté PC

Après analyse des différentes méthodes, nous avons choisi de nous concentrer sur la **journalisation côté ordinateur** pour les raisons suivantes :

✅ **Fiabilité et simplicité** : tout ce qui arrive au PC (frappes clavier, mouvements de la souris) est capturé **de la même façon**, que ça vienne directement du clavier/souris ou de l’application Klavier.

✅ **Pas besoin de modifier Klavier** : la journalisation se fait **indépendamment** de l’application, donc pas de mise à jour ou de risque de bug dans l’app.

✅ **Centralisation des données** : un seul fichier CSV avec toutes les interactions (pas de fusion complexe entre plusieurs sources).

✅ **Facilité d’implémentation** : un script Python unique utilisant la bibliothèque `pynput` suffit.

---

## 🚀 Mise en place technique

👉 Nous allons développé un **script Python** utilisant les bibliothèques `pynput.keyboard` et `pynput.mouse` qui :
- Surveille en temps réel les frappes clavier (`on_press`).
- Surveille les mouvements et clics de la souris (`on_move`, `on_click`).
- Écrit chaque interaction dans un fichier CSV unique.

### 💡 Fonctionnement du script

1️⃣ Au début de l’exercice, le participant précise le **mode** :
   - `ordi` pour l’utilisation classique (clavier/souris physique),
   - `klavier` pour l’utilisation de l’application Klavier comme clavier/souris.

2️⃣ Le script enregistre chaque action (timestamp, type, contenu, position de la souris, mode).

3️⃣ En fin de session, les fichiers CSV peuvent être comparés pour analyser :
   - la vitesse de frappe,
   - la précision des mouvements,
   - les éventuelles différences entre les deux modes.

---

## 🎯 Conclusion

La journalisation côté PC a été choisie pour sa robustesse, sa simplicité de mise en œuvre et sa capacité à centraliser toutes les données de l’étude. Cela nous permet de comparer objectivement les performances des utilisateurs lorsqu’ils utilisent leur PC normalement et lorsqu’ils utilisent l’application Klavier comme clavier/souris.

