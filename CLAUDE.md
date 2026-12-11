---
title: CLAUDE.md — portfolio
author: Robin Marques
date: 2026-12-11
updated: 2026-12-11
type: instructions
status: active
tags:
  - claude
  - instructions
  - portfolio
---

# CLAUDE.md — portfolio

> Le but de ce document est de donner à Claude Code les instructions pour travailler dans le portfolio de Robin. Il contient la description du projet, les commandes pour l'aperçu local, la structure, les règles propres au site et les documents de référence.

Workflow de session et conventions générales : voir `~/documents/CLAUDE.md`. Préfixe todo : `[PROJETS]`.

## Description du projet

Site statique d'une page (HTML et CSS, aucun JavaScript, aucune requête externe) publié sur GitHub Pages à `https://marquesrobin.github.io` (dépôt `MarquesRobin.github.io`, dossier local `portfolio`). Il applique la charte graphique de Robin au web. Détails : `README.md`.

## Lancer le projet

```bash
# Aperçu local
python3 -m http.server 8000
```

Puis `http://localhost:8000`. Publication : `git push` sur `main`, GitHub Pages sert la racine (voir « Publier sur GitHub Pages » dans `README.md`).

## Structure

```
portfolio/
├── index.html
├── css/style.css
├── fonts/            # Lato Light et Semibold (TTF d'origine), LICENCE_Lato.txt
├── img/              # avatar (icône), puces, séparateur
├── .nojekyll
├── README.md
├── CLAUDE.md
└── MEMOIRE_VIVE.md
```

## Règles propres à ce projet

- **Source des valeurs de style** : `outils/references/charte_graphique.md`. Une valeur change là-bas d'abord, puis dans `css/style.css` (variables en tête de fichier). Ne jamais écrire une couleur ou une taille en dur ailleurs que dans les variables et la transposition documentée dans le `README.md`.
- **Images de la charte** : `img/` contient des copies de `outils/charte_graphique/logos/`. Ne pas les modifier ici ; régénérer avec `outils/charte_graphique/construire.sh` puis recopier. Pas de monogramme sur le site : l'avatar sert d'icône, comme le prévoit la charte.
- **Sobriété** : pas de JavaScript, pas de framework, pas de CDN, pas de police externe. Texte aligné à gauche, jamais justifié. Seules les graisses Light (300) et Semibold (600) existent : pas de gras ni d'italique.
- **Polices** : fichiers TTF d'origine, non modifiés (la licence SIL OFL et un éventuel nom réservé rendent sous-ensemble et conversion à vérifier avant de s'y risquer).
- **Contenu fidèle au CV** : mêmes faits, mêmes dates que `travail/documents/cv/source/cv_marques_2026-12.tex`. Ne rien inventer ; signaler à Robin toute information qui manque.
- **Le dépôt est public** : `CLAUDE.md`, `MEMOIRE_VIVE.md` et l'historique git le sont aussi. Rien de privé dedans (identifiants, adresses, données du CD66, livrables évalués du Mastère). Ne jamais créer de lien vers un dépôt sans que Robin ait confirmé qu'il est nettoyé et public.
- **Accessibilité** : contraste d'au moins 4,5 (valeurs de la charte déjà mesurées), `lang="fr"`, lien d'évitement, focus visible, liens soulignés.
- **Ne jamais committer ni pousser** sans demande explicite de Robin : publier est une action visible de tous.

## Conventions

- **Langue** : français pour toute la documentation et les commentaires
- **Nommage** : minuscules, underscores, pas d'accents (classes CSS comprises, sans accents)
- **Typographie française** dans les textes du site : espace insécable avant `:` `;` `?` `!`, guillemets « » avec espaces insécables

## Documents de référence

- `README.md` — structure, utilisation, publication, checklist avant publication
- `MEMOIRE_VIVE.md` — journal de session
- `outils/references/charte_graphique.md` — valeurs de la charte
- `travail/documents/cv/` — CV de référence pour le contenu
