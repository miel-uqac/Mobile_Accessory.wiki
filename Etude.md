# Introduction 

L'application Klavier transforme un appareil Android (tablette ou téléphone) en 
clavier et souris pour ordinateur, en utilisant un microcontrôleur comme pont entre 
les deux via USB (Android ↔ microcontrôleur) et Bluetooth (microcontrôleur ↔ PC). 
Cette étude vise à comprendre les usages, les avantages et les limites de Klavier 
pour des tâches de programmation courantes, en situation réelle. L’objectif est 
d’évaluer comment les utilisateurs interagissent avec l’interface tactile comme 
substitut à un clavier physique, en particulier dans un contexte exigeant comme 
l’écriture de code. 

# Appareils
 
Les participants utiliseront le matériel suivant : 
* Un téléphone Android équipée de l’application Klavier.
* Un microcontrôleur Xiao nRF52840 Sense, configuré avec un script Python 
pour recevoir des commandes via USB (depuis la tablette) et transmettre des 
signaux Bluetooth (vers l’ordinateur) en tant que périphérique HID 
(clavier/souris). 
* Un ordinateur personnel (portable ou de bureau) avec prise en charge 
Bluetooth pour recevoir les interactions simulées. 
*Un câble USB-C vers USB-C à angle droit (90°), permettant une connexion 
ergonomique entre la tablette et le microcontrôleur, réduisant 
l’encombrement et facilitant l’usage tactile.
 
# Procédure 

Pendant cinq heures de temps, les participants utiliseront Klavier comme principal 
outil d’entrée (clavier + souris) pour réaliser des tâches de programmation (écriture 
de code, navigation dans l’éditeur, exécution de commandes). L'application sera 
configurée avec : 
* Un clavier virtuel avec autocomplétions, 
* La fonction souris (trackpad virtuel), 
* Des macros prédéfinies (par exemple : "build", "run", "git commit"), 
* Le layout QWERTY ou AZERTY selon la préférence. 
Un journal des actions sera enregistré : 
* Touche pressée, 
* Usage des macros, 
* Mouvements de souris, 
* Sélection de texte (similaires aux raccourcis de type Ctrl+C, Ctrl+V, flèches, 
etc.), 
* Temps d'utilisation. 
Un questionnaire et une entrevue semi-structurée seront administrés à la fin. 
Participants 
Nous prévoyons de recruter 10 à 15 participants (étudiants universitaires ou 
développeurs débutants), ayant des compétences de base en programmation. Tous 
utiliseront leur propre PC, mais le téléphone et le microcontrôleur seront fournis. 
Les participants devront utiliser Klavier exclusivement pendant les sessions 
d’étude. 

# Résultats attendus
 
L’étude vise à : 
*  Quantifier le nombre d’interactions via Klavier (mouvements souris, frappes 
* clavier, macros utilisées), 
* • Identifier les gestes ou fonctions les plus fréquemment utilisés, 
* • Évaluer la charge cognitive liée à l’utilisation d’un clavier tactile distant, 
* • Comparer les performances et la satisfaction utilisateur par rapport à un 
* clavier physique classique, 
* • Relever les limitations perçues (latence, précision, confort), 
* • Obtenir des suggestions d’amélioration via les retours qualitatifs. 