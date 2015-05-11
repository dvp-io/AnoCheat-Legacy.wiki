Search
======
Ce script permet d'ajouter un nombre non définit de moteurs de recherche. Ces moteurs sont fournis par une API I/O qui reçoit la requête et retourne le meilleur résultat.

### Installation
Pour télécharger et installer le script référez-vous au fichier [README](https://github.com/Antoine-Pous/AnoCheat#pr%C3%A9-requis) du repo

### Liste des moteurs
Les premiers moteurs ajoutés ont été Bing, Lmgtfy, PHP, jQuery et Google.

Pour l'heure le seul moyen de lister les moteurs actifs est d'installer le script et d'utiliser la commande `!search engines`

### Les commandes
- !search engines *Affiche la liste des commandes disponibles*
- !search man [engine] *Affiche le manuel d'utilisation du moteur spécifié. Exemple: !search man php*
- !search update *met à jour la liste des moteurs disponibles*
- !search download *affiche le lien du repo et de téléchargement, utile pour forcer la mise à jour*
- !search topengine *affiche les 3 moteurs les plus utilisés*

Pour effectuer une recherche il suffit d'invoquer le moteur souhaité. Il existe plusieurs combinaisons d'utilisation permettant d'agrémenter les recherches.
- !engine mots-clefs *effectue une recherche et l'affiche sur le canal courant*
- !engine cible mots-clefs *effectue une recherche et affiche le résultat en ciblant un utilisateur*
- !engine cible1 cible2 mots-clefs *effectue une recherche et affiche le résultat en ciblant deux utilisateurs*
- !engine pseudo mots-clefs *effectue une recherche et me retourne le résultat en privé*

Exemples avec le moteur PHP en utilisant le pseudo Gecko:
- !php is_object *effectue une recherche et l'affiche sur le canal courant*
- !php Anomaly is_object *effectue une recherche et affiche le résultat en ciblant Anomaly*
- !php Anomaly Spacefrog is_object *effectue une recherche et affiche le résultat en ciblant Anomaly et Spacefrog*
- !php Gecko is_object *effectue une recherche et me retourne le résultat en privé*

Si vous rencontrez un problème, souhaitez soumettre une idée ou proposer un patch pour un bug référez-vous au fichier [README](https://github.com/Antoine-Pous/AnoCheat#pr%C3%A9-requis) du repo