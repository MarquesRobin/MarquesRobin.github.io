---
title: Mémoire vive
author: Robin Marques
date: 2026-12-11
updated: 2026-12-23
type: suivi
status: active
tags:
  - suivi
  - memoire_vive
  - portfolio
---

# Mémoire vive

> Le but de ce document est de retrouver rapidement le contexte de travail d'une session à l'autre. Il contient une entrée par session, la plus récente en haut, avec ce qui a été réalisé et ce qui reste à faire la prochaine fois.

## Session du 2026-12-26 — études, emplois, projets, onglet Associatif

**Réalisé**
- `portfolio.html` : le tableau « Parcours » est remplacé par trois sections tirées du CV : Études (Mastère SILAT, ingénieur UQTR, DUT), Emplois (CD66, assistant de recherche, AGE, tableau des autres expériences), Projets (trois fiches + tableau des concours). Compétences et Contact inchangés.
- Détails ajoutés hors CV, sans donnée sensible : fonctionnement de l'alternance (cours à Montpellier, mission au Département), mission GeoNature décrite en termes généraux.
- Nouvel onglet `associatif.html` (en construction) dans les sept pages ; accueil à six blocs (grille 3 + 3).
- Commité et poussé (`5f90fc7`). Onglet renommé « Associatif » (`associatif.html`). Emplois en tableau, 3 puces chacun (sauf Zone Campus : 2, info manquante).
- V1 de `projets.html` : une section par projet (image, description courte, lien GitHub). Images = schémas SVG faits maison (`img/projet_*.svg`), faute de captures ; à remplacer par de vraies photos ou captures.

**Prochaine fois**
- Relire les textes Études et Emplois avec Robin (formulations de l'alternance).
- Remplir `associatif.html` (contenu à fournir : quelles associations ?).
- Décider si l'onglet Projets (vide) reprend les fiches du Portfolio.

---

## Session du 2026-12-23 (suite, depuis le dépôt) — site à onglets, en ligne

**Réalisé**
- GitHub Pages activé par Robin : `https://marquesrobin.github.io` répond (200). Un cache de téléphone gardait l'ancien CSS (traits noirs) ; vider le cache a réglé le problème.
- Direction artistique changée : site général sur toute la largeur de l'écran (`.site`, marges proportionnelles), barre commune avec six onglets (liens simples, sans JavaScript). Rendu vérifié sur PC, à 412 px (Pixel 7) et 375 px.
  - `index.html` (Main) : accueil provisoire, cinq blocs crème au trait rouille (3 + 2 sur grand écran, 2 colonnes, 1 colonne sur téléphone).
  - `portfolio.html` : l'ancien contenu, présenté comme une feuille posée sur le fond blanc (ombre légère, variable `--ombre`, sans trait noir), texte à 16 px, paragraphes justifiés avec césure (exception à la règle « jamais justifié », notée dans `CLAUDE.md`), technologies centrées.
  - `projets.html`, `livres.html`, `creations.html` (dessins, créations, sculptures), `autre.html` : « en construction », encadré pleine largeur.
- Fiche « Ruche intelligente » réécrite d'après le dépôt du projet : capteurs LoRa, passerelle Python, MQTT, PostgreSQL, page web Flask, Docker. Firmware ESP32/STM32, API REST et application mobile retirés (absents du dépôt).
- Commits poussés sur `main` : `d0ced9f`, `38b791e`, `aeb2b36`, `658d297`. Cette entrée de mémoire vive n'est pas commitée.

**Prochaine fois**
- Décider si le mail est publié dans Contact (conseil : non, LinkedIn suffit).
- Écrire le vrai texte de l'accueil et remplir Projets, Livres, Créations et Autre ; décider si les fiches du Portfolio migrent vers Projets.
- Vérifier la justification du texte sur le vrai téléphone (trous possibles) ; au besoin, ne justifier qu'au-delà de 36 rem.
- Ajouter l'ombre `--ombre` à `outils/references/charte_graphique.md` si elle est gardée (la charte reste la source des valeurs).
- Ne lier aucun dépôt de projet tant qu'il n'est pas confirmé propre (l'historique de `ruche_intelligente` contient une IP et un mot de passe de test).
- Plus tard : captures ou schémas sur les fiches, alléger les polices (1,3 Mo en TTF) après vérification de la licence OFL.

---

## Session du 2026-12-23 (depuis la racine) — audit avant mise en public

**Réalisé**
- Vérification de l'historique et des fichiers : un seul commit, auteur en adresse `noreply` ; aucune adresse mail, IP, chemin local ni numéro de téléphone. Le dépôt est privé et GitHub Pages n'est pas activé : le site n'est pas en ligne.
- Relecture du contenu face au CV et aux dépôts des projets : fiches « Panneau LED » et « Outil de bilan carbone du sol » conformes ; la fiche « Ruche intelligente » décrit un firmware ESP32/STM32, l'acoustique, une API REST et une application mobile que le dépôt ne contient pas (le CV dit « serveur et page web »).

**Prochaine fois**
- Reformuler la fiche « Ruche intelligente » pour ne garder que ce que le dépôt montre.
- Décider si le mail est publié (conseil : non, LinkedIn suffit).
- Commiter `CLAUDE.md` et `MEMOIRE_VIVE.md`, puis passer le dépôt en public et activer Pages (Settings, Pages, branche `main`, racine).
- Ne lier aucun dépôt de projet tant qu'il n'est pas confirmé propre (l'historique de `ruche_intelligente` contient encore une IP et un mot de passe de test).

---

## Session du 2026-12-13 (depuis la racine) — CLAUDE.md allégé

**Réalisé**
- `CLAUDE.md` allégé : bandeau d'introduction, commande d'aperçu local, arborescence et rappels de langue et de nommage retirés ; section « Publication » conservée en une ligne. Modification non commitée.

**Prochaine fois**
- Commit du `CLAUDE.md` à décider par Robin.

---

## Session du 2026-12-11 (depuis travail/documents/cv) — squelette du site

**Réalisé**
- Dépôt GitHub vide `MarquesRobin.github.io` cloné par Robin un niveau trop bas (`portfolio/MarquesRobin.github.io/`) : `.git` remonté dans `portfolio/`, dossier vide supprimé, branche locale renommée `master` → `main`. Aucun commit, rien de poussé.
- Page unique `index.html` : en-tête de document, encadré « Objectif », trois fiches projet (ruche intelligente, panneau LED à boucle de rétroaction, outil de bilan carbone du sol), tableau « Parcours », compétences, contact, séparateur de fin de document. Contenu repris du CV et des README des projets.
- `css/style.css` : charte « noisette & ambre » transposée au web (variables de couleurs, Lato Light et Semibold, titres, étiquette, encadré, puces en feuilles, tableau à filets horizontaux, adaptation aux petits écrans, impression). Polices TTF d'origine dans `fonts/` avec leur licence.
- Rendu vérifié avec Firefox sans interface, à 1100 px et 390 px de large.
- `README.md` et `CLAUDE.md` écrits ; `outils/references/architecture.md` et `charte_graphique.md` mis à jour.

- Premier commit `1c0748a` (auteur : adresse `noreply` GitHub) poussé sur `main` ; GitHub Pages a construit le site tout de suite : `https://marquesrobin.github.io` répond (200) et s'affiche correctement, polices comprises.

**Prochaine fois**
- Décider si le mail est publié (commentaire dans la section Contact).
- Relire et nettoyer les dépôts des projets avant d'ajouter des liens vers eux (détails dans le `TODO.md` de `~/documents/`).
- Régler l'adresse `noreply` de GitHub dans ce dépôt avant le premier commit.
- Ajouter des captures ou schémas aux fiches projet, et d'autres projets (GeoNature, travail QGIS) selon ce qui peut être montré.
- Alléger les polices (WOFF2 ou sous-ensemble : 1,3 Mo en TTF) après vérification du nom réservé dans la licence OFL.

---
