# Arbre généalogique

Sauvegarde des recherches sur les familles Karydes, Lagana, Pla et Rua.

- `arbre.json` : 314 personnes, avec dates, lieux, parents, sources et niveau de certitude
- `documents/` : 42 actes et extraits d'archives

Ce dépôt est public : les personnes vivantes n'y figurent pas.

## Le site

Adresse : https://gregoirekarydes.github.io/genaology/

- `index.html` : ouvre le site avec le code famille
- `donnees.bin` : le site complet, chiffré (AES-256), car il contient des personnes vivantes
- `version.json` : numéro de version

Le site relit `version.json` et `arbre.json` à l'ouverture, toutes les 5 minutes et à chaque retour sur la page.

## Modifier une fiche

Changez `arbre.json` directement sur GitHub, puis validez. Champs pris en compte : `pr` (nom), `s`, `nais`, `nl`, `dec`, `dl`, `age`, `note`, `sources`, `fi`, `pere`, `mere`.

Pour ajouter un ancêtre, créez une fiche dans `personnes`, puis mettez son identifiant dans `pere` ou `mere` de son enfant. N'ajoutez ici aucune personne vivante : ce fichier est public.

## Certitude

Niveaux de certitude (`fi`) : `prouve` (acte vu), `declare` (dit par la famille), `arbre` (vu dans un arbre en ligne), `hyp` (hypothèse), `averifier` (lien non établi).
