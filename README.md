# Médiathèque Chalucet — Toulon

Page de présentation de la médiathèque Chalucet (Toulon) : un lieu culturel installé dans l'ancien hôpital Chalucet, entre patrimoine hospitalier et architecture contemporaine.

## Contenu

- `index.html` — page unique, autonome (HTML + CSS + JS, aucune dépendance hors Google Fonts)
- `img/` — photographies optimisées
- `Dockerfile` + `nginx.conf` — image nginx servant le site, avec revalidation du cache (no-cache + ETag) et compression
- `dev-environment-guide.md` — guide de mise en place de l'environnement de développement

## Langues

La page existe en **français** (par défaut), **anglais**, **russe**, **chinois**, **japonais**, **finnois** et **thaï**. Les sélecteurs FR / EN / RU / 中文 / 日本語 / FI / ไทย sont présents à deux endroits : dans la barre de navigation et dans le pied de page.

- Choix mémorisé dans `localStorage` (`chalucet-lang`) ;
- langue forçable par l'URL : `?lang=en`, `?lang=ru`, `?lang=zh`, `?lang=ja`, `?lang=fi`, `?lang=th` ;
- balises `hreflang` déclarées dans l'en-tête (dont `x-default` sur le français).

Les traductions vivent dans l'objet `I18N` du script en bas de `index.html` : chaque texte du HTML porte un attribut `data-i18n="clé"` (ou `data-i18n-aria` pour les libellés d'accessibilité). Pour ajouter une langue, ajouter une entrée dans `I18N`, dans `META`, dans `LOCALES` et dans `KEYS`, puis un bouton dans les deux sélecteurs (`data-lang="…"`).

## Voir la page

Ouvrir `index.html` dans un navigateur, ou servir le dossier :

```bash
python3 -m http.server 8000
```

Puis http://localhost:8000

## Déploiement

L'image est un nginx statique :

```bash
docker build -t chalucet .
docker run --rm -p 8080:80 chalucet
```

`nginx.conf` désactive la mise en cache du HTML pour que les changements de contenu soient visibles immédiatement, tout en conservant ETag/Last-Modified pour les réponses conditionnelles. Le `Dockerfile` n'embarque que `index.html` et `img/` — ni README, ni documentation, ni métadonnées git.

## Crédits

Design & direction artistique : **Laurent Pinson**.
Photographies : © Lisa Ricciotti, © D. Huguenin / Vezzoni & Associés, Enssib, Infociments.
Page de présentation non officielle, réalisée à partir d'informations publiques.
