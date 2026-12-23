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

## Session du 2026-12-23 (suite, depuis le dépôt) — site à onglets

**Réalisé**
- Le dépôt est public et le commit `1c0748a` est poussé, mais GitHub Pages n'est pas activé (l'API répond 404, l'adresse aussi) : à faire par Robin dans Settings, Pages, branche `main`, racine.
- Site à trois pages avec un menu en onglets (liens simples, sans JavaScript) : `index.html` (Portfolio, contenu existant), `projets.html` et `autre.html` (« en construction »). Style des onglets ajouté dans `css/style.css`. Rendu vérifié en local. Menu et README mis à jour ; l'ancien menu d'ancres de `index.html` est remplacé par les onglets.
- Changement de direction artistique : le site devient général et occupe toute la largeur de l'écran (`.site`, marges proportionnelles). Cinq onglets dans une barre commune : `index.html` (Main, accueil provisoire), `portfolio.html` (l'ancien contenu, présenté comme une feuille posée sur le fond blanc : ombre légère via la variable `--ombre`, le trait noir a ensuite été retiré), `projets.html`, `livres.html`, `autre.html` (en construction). Rendu vérifié sur PC et à 375 px.
- Accueil : les quatre rubriques sont des blocs crème au trait rouille (comme l'encadré « Objectif »), en grille 4 / 2 x 2 / 1 colonne selon la largeur. Sur Projets, Livres et Autre, l'encadré « En construction » occupe toute la largeur.
- Commité et poussé (`d0ced9f`), avec l'ancienne fiche « Ruche intelligente ».
- Fiche « Ruche intelligente » réécrite d'après le dépôt du projet : capteurs LoRa, passerelle Python, MQTT, PostgreSQL, page web Flask, Docker ; firmware, API REST et application mobile retirés (absents du dépôt). Non commité.

- Réglages du portfolio à la demande de Robin : texte de la feuille à 16 px (au lieu de 17), paragraphes justifiés avec césure (exception à l'ancienne règle « jamais justifié », notée dans `CLAUDE.md`), technologies centrées (sans points médians sur téléphone). Vérifié à 1280 px et 412 px (Pixel 7). Non commité.

- Nouvel onglet **Créations** (`creations.html`, pour dessins, créations, sculptures), en construction, ajouté au menu des six pages et à l'accueil (5 blocs : 3 + 2 sur grand écran, 2 colonnes avec le dernier pleine largeur, 1 colonne sur téléphone). Les six onglets tiennent sur une ligne à 412 px. Non commité.

**Prochaine fois**
- Activer GitHub Pages, puis vérifier que `https://marquesrobin.github.io` répond.
- Décider du mail ; commiter la fiche « Ruche intelligente » corrigée.
- Écrire le vrai texte de l'accueil, décider du contenu des onglets Projets, Livres et Autre (et si les fiches du Portfolio migrent vers Projets).
- Si l'ombre `--ombre` est gardée, l'ajouter à `outils/references/charte_graphique.md` (la charte reste la source des valeurs).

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
