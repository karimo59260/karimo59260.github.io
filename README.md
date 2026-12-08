# Portfolio BTS SIO SISR — Karim Touati

Portfolio professionnel réalisé pour l'épreuve E5 du BTS SIO, option SISR (solutions d'infrastructure, systèmes et réseaux).

**Voir le site : https://karimo59260.github.io**

## Qui suis-je

Après 22 ans comme chauffeur porteur, je me reconvertis dans l'informatique. Je prépare le BTS SIO option SISR à MyDigitalSchool Lille (2026–2028) et je cherche une alternance de 18 mois dans la métropole lilloise, avec pour objectif le métier d'administrateur systèmes et réseaux.

## Contenu du site

Le site est une seule page d'accueil (`index.html`) organisée en cinq rubriques : Parcours, Compétences, Réalisations, Veille technologique et Contact.

## Situations professionnelles

| Fichier | Sujet | Domaine |
| --- | --- | --- |
| `situation-01.html` | Monter une maquette de virtualisation sous Hyper-V | Virtualisation, systèmes |
| `situation-02.html` | Préparer un poste pour une nouvelle utilisatrice | Systèmes, support |
| `situation-03.html` | Diagnostiquer des redémarrages répétés | Diagnostic, matériel |
| `situation-04.html` | Passer à Windows Éducation pour utiliser Hyper-V | Systèmes, licences |

Le dossier `tp/` rassemble d’anciens comptes rendus en Markdown (`tp-camille.md`, `tp-situation-a.md`, `tp-situation-b.md`). `tp-camille.md` vient du modèle de départ : c’est un exemple, pas un travail personnel.

## Organisation du dépôt

```
karimo59260.github.io/
├── index.html          page d'accueil du portfolio
├── situation-XX.html   une page par situation professionnelle
├── tp/                 anciens comptes rendus de TP en Markdown
└── README.md           ce fichier
```

## Technologies

- HTML et CSS, sans framework
- GitHub Pages pour l'hébergement : chaque modification sur la branche `main` est publiée en 1 à 3 minutes

## Ajouter une situation

1. Copier une situation existante, par exemple `situation-01.html`, sous le nom `situation-05.html`.
2. Remplacer le texte entre les balises : contexte, problématique, démarche, outils, précautions, résultats, bilan, compétences.
3. Dans `index.html`, copier une carte de la rubrique Réalisations (un bloc `<article class="project-card">`) et changer son titre, son texte, ses étiquettes et son lien.
4. Valider avec **Commit changes**, puis vérifier le site après une ou deux minutes.

## Contact

Mes coordonnées sont dans la rubrique Contact du site.
