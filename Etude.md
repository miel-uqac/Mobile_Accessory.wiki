---

# Introduction

L'application Klavier transforme un appareil Android (téléphone) en  
clavier et souris pour ordinateur, en utilisant un microcontrôleur comme pont entre  
les deux via USB (Android ↔ microcontrôleur) et Bluetooth (microcontrôleur ↔ PC).  
Cette étude vise à comprendre les usages, les avantages et les limites de Klavier  
pour des tâches de programmation courantes, en situation réelle. L’objectif est  
d’évaluer comment les utilisateurs interagissent avec l’interface tactile comme  
substitut à un clavier physique, en particulier dans un contexte exigeant comme  
l’écriture de code.

---

# Appareils

Les participants utiliseront le matériel suivant :  
- Un téléphone Android équipé de l’application Klavier.  
- Un microcontrôleur Xiao nRF52840 Sense, configuré avec un script Python  
  pour recevoir des commandes via USB (depuis le telephone) et transmettre des  
  signaux Bluetooth (vers l’ordinateur) en tant que périphérique HID  
  (clavier/souris).  
- Un ordinateur (portable ou de bureau) avec prise en charge  
  Bluetooth pour recevoir les interactions simulées.  
- Un câble USB-C vers USB-C à angle droit (90°), permettant une connexion  
  ergonomique entre la tablette et le microcontrôleur, réduisant  
  l’encombrement et facilitant l’usage tactile.

---

# Procédure

Pendant 30 minutes, les participants utiliseront Klavier comme principal  
outil d’entrée (saisie de texte + deplacement de texte) pour réaliser des tâches de programmation (écriture  
de code, navigation dans l’éditeur, exécution de commandes).  
L'application sera configurée avec :  
- Un clavier virtuel avec autocomplétions(cllavier virtuel avec aide intelligence, entree gestuelle)  
- La fonction souris (trackpad virtuel)  
- Des macros prédéfinies (par exemple : "build", "run", "git commit")  
- Le layout QWERTY ou AZERTY selon la préférence

Un journal des actions sera enregistré :  
- Touche pressée  
- Usage des macros (copier-coller)
- Mouvements de souris  
- Sélection de texte (similaires aux raccourcis de type Ctrl+C, Ctrl+V, flèches, etc.)  
- Temps d'utilisation

Un questionnaire et une entrevue semi-structurée seront administrés à la fin.

Les participants (10 étudiants ou développeurs débutants) utiliseront le **même ordinateur** fourni par l’équipe de recherche, afin de garantir des conditions de test identiques pour tous.  
Ils n’utiliseront **pas leur propre PC**. Le téléphone Android (équipé de Klavier) et le microcontrôleur seront également fournis par l’équipe.

➡️ **Procédure de rotation** :  
- Les **5 premiers participants** commenceront en utilisant le **téléphone avec Klavier** (en mode clavier/souris) pour suivre le tutoriel, puis referont le même tutoriel directement sur l’ordinateur (sans Klavier).  
- Les **5 autres participants** commenceront par faire le tutoriel directement sur l’ordinateur (sans Klavier), puis referont le tutoriel en utilisant le téléphone et Klavier.

👉 Cette approche permettra de comparer objectivement les performances et le confort d’utilisation entre un clavier/souris physique et l’application Klavier.


---

# Résultats attendus

L’étude vise à :  
- Quantifier le nombre d’interactions via Klavier (mouvements souris, frappes, macros utilisées)  
- Identifier les gestes ou fonctions les plus fréquemment utilisés  
- Évaluer la charge cognitive liée à l’utilisation d’un clavier tactile distant  
- Comparer les performances et la satisfaction utilisateur par rapport à un clavier physique classique  
- Relever les limitations perçues (latence, précision, confort)  
- Obtenir des suggestions d’amélioration via les retours qualitatifs

---

# 📄 Tutoriel – Test d’Évaluation de l’Application Klavier

---

## 📝 Description générale

Bienvenue ! Ce tutoriel consiste à **écrire un script Python complet** en suivant un scénario précis.  
Vous devrez **corriger et réorganiser** une section fournie en désordre, et **ajouter deux lignes manquantes** explicitement.

L’objectif est de :

✅ Évaluer votre **précision et rapidité de frappe**  
✅ Observer votre capacité à **naviguer et utiliser les raccourcis** (copier, coller, couper)  
✅ Tester la saisie des **caractères spéciaux** (`#`, `{}`, `\\n`, etc.)  
✅ Vérifier la **gestion des erreurs de syntaxe** et votre aisance à les corriger  


---

## 🚀 Étapes détaillées du projet final

---

### 🔹 1️⃣ Créez le fichier Python

- 📁 **Nom du fichier** :  
  `projet_klavier.py`

---

### 🔹 2️⃣ Écrivez le script étape par étape

---

#### 🖊️ Étape 2.1 – Message d’accueil

```python
print("🧪 Bienvenue dans l'étude utilisateur de l'application Klavier\\n")
````

---

#### 🖊️ Étape 2.2 – Saisie des informations de base

```python
nom = input("Quel est ton prénom ? ")
age = input("Quel âge as-tu ? ")

if int(age) < 18:
    statut = "mineur"
else:
    statut = "majeur"

print(f"\\nBonjour {nom}, tu es {statut}.\\n")
```

---

#### 🖊️ Étape 2.3 – Exercice de frappe (boucle)

```python
print("🔄 Nous allons maintenant faire un petit exercice de frappe.")
print("Regarde bien ce qui s'affiche :")

for i in range(3):
    print(f"➡️ Itération {i+1}: Ceci est un test de frappe avec Klavier.")

print("\\n📝 Merci ! Passons à l'étape suivante.\\n")
```

---

#### 🖊️ Étape 2.4 – Questions sur l’expérience

```python
avis_frappe = input("✏️ Comment trouves-tu la frappe sur Klavier ? ")
avis_navigation = input("🖱️ Et la navigation (trackpad, macros) ? ")
avis_confort = input("💡 Te sens-tu à l'aise avec l'application ? ")
```

---

### 🔸 3️⃣ Partie Markdown fournie (à corriger et compléter)

Voici la **section fournie en désordre et incomplète** :

```python
with open("resume_klavier.md", "w" as f
f.write("\\nFin de la session Klavier.\\n")
f.write("- Confort : " + avis_confort + "\\n")
f.write("- Frappe : " avis_frappe + "\\n")
f.write("- Navigation : " + avis_navigation + '\\n')
f.write("# Résumé de session Klavier\\n\\n")
```

---

### 🔹 4️⃣ Ce que vous devez faire avec cette section

✅ **Corriger les erreurs de syntaxe** :

* Ajoutez les parenthèses manquantes (`with open(...):`)
* Ajoutez les `:` manquants
* Corrigez les concaténations (`+`, `f"..."`)
* Vérifiez les guillemets

✅ **Réorganiser les lignes** pour obtenir l’ordre final :
1️⃣ Titre principal `# Résumé de session Klavier`
2️⃣ Ligne **Nom** (**à ajouter explicitement**)
3️⃣ Ligne **Âge** (**à ajouter explicitement**)
4️⃣ Avis : frappe, navigation, confort
5️⃣ Ligne de fin de session

✅ **Ajoutez explicitement ces deux lignes manquantes** après le titre :

```python
f.write("**Nom** :" + nom + "\\n")
f.write(f"**Âge** : {age} ans ({statut})\\n\\n")
```

✅ **Indentez correctement** toutes les lignes à l’intérieur du bloc `with open(...) as f:`.

---

### 🔹 5️⃣ Ajout final – Fonction de salutation

```python
def dire_au_revoir(prenom):
    print(f"Merci {prenom} d'avoir participé à ce test. Bonne journée !")

dire_au_revoir(nom)
```

---

### 🖋️ Résultat final attendu (Markdown)

```python
with open("resume_klavier.md", "w") as f:
    f.write("# Résumé de session Klavier\\n\\n")
    f.write("**Nom** :" + nom + "\\n")
    f.write(f"**Âge** : {age} ans ({statut})\\n\\n")
    f.write("- Frappe : " + avis_frappe + "\\n")
    f.write("- Navigation : " + avis_navigation + "\\n")
    f.write("- Confort : " + avis_confort + "\\n")
    f.write("\\nFin de la session Klavier.\\n")
```

---

## 📊 Points testés et données collectées

✅ **Correction et complétion** d’une section en désordre
✅ **Navigation et raccourcis** (couper, coller, déplacer les lignes)
✅ **Précision de la frappe** (caractères spéciaux, accents)
✅ **Fluidité générale et confort** avec Klavier

---

## 🎯 Objectif final pour l’étude

🔍 **Comparer** :

* Vos performances (précision, rapidité) avec Klavier vs. un clavier physique
* Votre confort pour corriger et naviguer
* Les éventuelles limitations (latence, fatigue)

📝 **Analyser** :

* Les logs (frappes, macros, copier/coller)
* Les retours des participants

---

✅ Ce tutoriel complet dure environ **30 minutes** et est conçu pour évaluer tous les aspects essentiels de votre expérience avec l’application **Klavier**.

Bonne correction et bonne saisie ! 

```
 Voici le script complet 
print("🧪 Bienvenue dans l'étude utilisateur de l'application Klavier\n")

# Étape 1 : Saisie des informations de base
nom = input("Quel est ton prénom ? ")
age = input("Quel âge as-tu ? ")

if int(age) < 18:
    statut = "mineur"
else:
    statut = "majeur"

print(f"\nBonjour {nom}, tu es {statut}.\n")

# Étape 2 : Exercice de frappe (boucle)
print("🔄 Nous allons maintenant faire un petit exercice de frappe.")
print("Regarde bien ce qui s'affiche :")

for i in range(3):
    print(f"➡️ Itération {i+1}: Ceci est un test de frappe avec Klavier.")

print("\n📝 Merci ! Passons à l'étape suivante.\n")

# Étape 3 : Questions sur l’expérience
avis_frappe = input("✏️ Comment trouves-tu la frappe sur Klavier ? ")
avis_navigation = input("🖱️ Et la navigation (trackpad, macros) ? ")
avis_confort = input("💡 Te sens-tu à l'aise avec l'application ? ")

# Étape 4 : Création du fichier Markdown (cette partie est donnée en désordre aux participants et à réorganiser)
# Voici la version FINALE attendue :
with open("resume_klavier.md", "w") as f:
    f.write("# Résumé de session Klavier\n\n")
    f.write("**Nom** :" + nom + "\n")
    f.write(f"**Âge** : {age} ans ({statut})\n\n")
    f.write("- Frappe : " + avis_frappe + "\n")
    f.write("- Navigation : " + avis_navigation + "\n")
    f.write("- Confort : " + avis_confort + "\n")
    f.write("\nFin de la session Klavier.\n")

# Étape 5 : Fonction de salutation finale
def dire_au_revoir(prenom):
    print(f"Merci {prenom} d'avoir participé à ce test. Bonne journée !")

dire_au_revoir(nom)

```
