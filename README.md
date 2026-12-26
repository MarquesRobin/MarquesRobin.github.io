# Portfolio

Mon portfolio : un site statique (HTML et CSS, sans JavaScript ni service externe) qui présente mes projets en systèmes embarqués, traitement de données, géomatique et télédétection, aux couleurs de ma charte graphique « noisette & ambre ». Il est prévu pour GitHub Pages à l'adresse `https://marquesrobin.github.io`.

## Sommaire

- [Présentation](#présentation)
- [Structure du projet](#structure-du-projet)
- [Utilisation](#utilisation)
- [Publier sur GitHub Pages](#publier-sur-github-pages)
- [Avant de publier](#avant-de-publier)
- [Charte graphique](#charte-graphique)
- [Licence](#licence)
- [Auteur](#auteur)

## Présentation

Un site général de sept pages, qui occupe toute la largeur de l'écran, sur fond blanc, reliées par un menu en onglets en haut (de simples liens, sans JavaScript) :

- `index.html`, onglet **Main** : accueil avec six blocs crème (même style que l'encadré « Objectif ») qui renvoient vers chaque rubrique (texte provisoire).
- `portfolio.html`, onglet **Portfolio** : objectif, études, emplois, compétences, contact. Le contenu est présenté comme une feuille posée sur le fond blanc (fond blanc et ombre légère, sans trait, classe `.feuille`).
- `projets.html` : une section par projet (schéma, description courte, lien GitHub, technologies).
- `associatif.html`, `livres.html`, `creations.html` (dessins, créations, sculptures), `autre.html` : pages « en construction ».

Le menu est recopié dans chaque page : pour ajouter un onglet, ajouter un `<li>` dans les sept fichiers (et `aria-current="page"` sur le lien de la page courante). Dans le portfolio, chaque projet est une fiche sobre (domaine, titre, contexte, description, technologies), sans cadres ni images pour l'instant. Les polices sont hébergées dans le dépôt : le site ne fait aucune requête vers un service tiers.

## Structure du projet

```
portfolio/
├── index.html        # onglet Main (accueil)
├── portfolio.html    # onglet Portfolio (la « feuille »)
├── projets.html      # onglet Projets (une section par projet)
├── associatif.html  # onglet Associatif (en construction)
├── livres.html       # onglet Livres (en construction)
├── creations.html    # onglet Créations : dessins, sculptures… (en construction)
├── autre.html        # onglet Autre (en construction)
├── css/style.css     # charte graphique (couleurs, polices, titres, encadré, tableau, puces)
├── fonts/            # Lato Light et Semibold (TTF d'origine) et leur licence
├── img/              # icône (avatar), puces en feuilles, séparateur : copies de outils/charte_graphique/logos/
├── .nojekyll         # GitHub Pages sert les fichiers tels quels, sans Jekyll
├── CLAUDE.md
└── MEMOIRE_VIVE.md
```

## Utilisation

Ouvrir `index.html` dans un navigateur suffit. Pour un rendu identique à celui de GitHub Pages :

```bash
python3 -m http.server 8000
```

Puis aller sur `http://localhost:8000`.

**Ajouter un projet** : copier un bloc `<section class="fiche">` dans `projets.html`, remplacer les textes et l'image (`img/projet_*.svg`), ajouter un lien vers le dépôt seulement s'il est public et relu.

## Publier sur GitHub Pages

Le dépôt GitHub s'appelle `MarquesRobin.github.io`, le dossier local `portfolio`. Premier envoi :

```bash
git add .
git commit -m "Premier jet du portfolio"
git push -u origin main
```

Sur GitHub : *Settings → Pages → Build and deployment*, source « Deploy from a branch », branche `main`, dossier `/ (root)`. Le site apparaît après une à deux minutes.

## Avant de publier

Tout le dépôt devient public, y compris `CLAUDE.md` et `MEMOIRE_VIVE.md`, et l'historique git reste lisible.

- Ne mettre dans les textes que ce qui figure déjà dans le CV (`travail/documents/cv/`) : mêmes faits, mêmes dates.
- Aucune donnée du CD66, aucun livrable évalué du Mastère, aucun nom de tiers sans leur accord.
- Décider si le mail apparaît (une adresse publiée est exposée au spam) : voir le commentaire de la section Contact.
- Ne lier que des dépôts relus : ni mot de passe ou clé, ni adresse réseau, ni coordonnées de tiers, ni dans les fichiers ni dans l'historique git.
- Les commits portent l'adresse de `git config user.email`, visible de tous : utiliser l'adresse `noreply` de GitHub (*Settings → Emails*) avec `git config user.email "…"` dans ce dépôt, avant le premier commit.

## Charte graphique

Les valeurs (couleurs, polices, hiérarchie des titres, encadré, tableau, puces) viennent de `outils/references/charte_graphique.md`. Quand une valeur change là-bas, la reporter dans `css/style.css`. Transposition web : texte à 17 px sur 150 % d'interligne, titre 1 à 1,5 rem, titre 2 à 1,125 rem, étiquette à 0,75 rem en capitales espacées.

## Licence

Les polices Lato sont sous licence SIL Open Font License (voir `fonts/LICENCE_Lato.txt`). Aucune licence n'est encore choisie pour le reste du dépôt : tous droits réservés tant qu'aucun fichier `LICENSE` n'est ajouté.

## Auteur

**Robin Marques** — [github.com/MarquesRobin](https://github.com/MarquesRobin)

Projet personnel, suite du CV refait selon la même charte graphique en décembre 2026.
