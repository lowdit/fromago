# Changelog — fromago

Format : [Keep a Changelog](https://keepachangelog.com/fr/1.1.0/), versions
SemVer. Chaque entrée dit **quoi · où · migrer**. « Non publié » = ce que
reçoivent les sites qui suivent `main`. Politique :
`lowtech-dev-method/docs/TAGS-MODULES-HUGO.md`.

## Non publié

### Cassé

- **fromago importe lui-même le kit** (`hugo.toml`, `module.imports`) : un
  site ne déclare que fromago.
  Où : `theme = ["github.com/lowdit/fromago", "github.com/lowdit/lowdit-kit"]`.
  Migrer : `theme = "github.com/lowdit/fromago"` (l'ancienne liste marche
  encore, redondante).
- **Feuilles des formulaires déclarées** (`data/lowdit/modules/fromago.yaml`,
  `feuilles`) : `object/form` (types `form`, `contact`), `object/buttons` et
  `object/form-etats` (type `form`, ex-`<style>` de `form/main.html`),
  chargées par le kit ; `@media screen` garde l'ancien `media="screen"`.
  Partial `utils/css.html` supprimé.
  Où : un gabarit de site qui appelait `partial "utils/css.html"`.
  Migrer : déclarer la feuille dans `data/lowdit/modules/<site>.yaml`.
- **Sélecteurs sous la vue inquiry** : les règles des trois feuilles
  (`form`, `fieldset`, `input`, `.btn`, `.primary`…) ne valent plus que
  sous `.lowdit--model-inquiry` (`:where`, spécificité inchangée).
  Où : un site qui sert un formulaire fromago avec un autre modèle.
  Migrer : `model = "inquiry"` sur ces pages, ou une feuille du site.
- **Variables préfixées** : `--btn-*` → `--fromago-btn-*`, `--base-*` →
  `--fromago-base-*`, `--form-control-color` → `--fromago-form-control`,
  `--background-effect`, `--enable-shadows` → `--fromago-…`.
  Où : un site qui posait ces variables. Migrer : renommer.
- **`_default/single.html` retiré** (gabarit Overgo qui appelait
  `lowdit/image-background` et `lowdit/image`, absents) : les pages simples
  prennent le gabarit du kit (régions).
- **Accent de marque** : `views/inquiry.css` lit le rôle
  `--lowdit-color-highlight` au lieu de `--lowdit-accent-marque` (même
  turquoise avec la marque par défaut).

### Retiré

- `elements/content.html` : appels de feuilles absentes du module et du kit
  (`overgo/config/*`, `base/*`, `object/counter`…, inertes) ; la typographie
  française reste.
- Règle `form, .form-completed` de `object/form.css`, précédée d'un texte
  parasite (`rgba(…)`) qui la rendait invalide : jamais appliquée.
- `exampleSite/go.sum` suivi, `require` figés de `exampleSite/go.mod` : la
  CI résout la dernière version.

- **Classe de modèle renommée** : la feuille `assets/css/views/*.css` cible
  `.lowdit--model-<feuille>` (posée par le kit) au lieu de `.lowdit--view-<feuille>`.
  Où : CSS d'un site qui ciblait `.lowdit--view-*`. Migrer : renommer à l'identique.
- **Retiré : `content/`** (`_index.md`, `404.md`, `offline.md`, `_redirects`). Hugo monte le contenu d'un
  thème chez chaque site qui l'importe : ces pages arrivaient chez tous les
  consommateurs (dont un `_redirects` « tout vers 404 »).
  Où : un site qui comptait sur l'accueil ou la page d'erreur du module.
  Migrer : écrire `content/_index.md` dans le site ; la page introuvable vient
  désormais du kit (`404.html`).
- **Retiré : restes de Higo jamais appelés** : `form/main copy`,
  `form/form-script`, `navigations/{tags,nav-translated,breadcrumb,paginator}`,
  `utils/isURL`, `_default/{list,single}.json`, `404.html`, et 37 feuilles CSS
  (`overgo/`, `base/`, `element/`, `object/` sauf `buttons` et `form`,
  `styles.css`, `fonts.css`, lightbox, night-owl).
  Où : un site qui les appelait par leur nom.
  Migrer : les copier dans le site ; la base CSS vient du kit (Overgo).
- **Retiré : `assets/js/`** (Frappe Charts, highlight, van11y, lightbox) : aucun gabarit ne les charge. 
  Où : un site qui faisait `resources.Get "js/…"` sur ces fichiers.
  Migrer : les copier dans `assets/js/` du site.
- **Retiré : shortcodes `gallery` et `section`** (restes de Higo, utilisés
  nulle part) et `simple-lightbox.min.js`.
  Où : un contenu qui écrit `{{< gallery >}}` ou `{{< section >}}`.
  Migrer : copier le shortcode dans le site (`layouts/_shortcodes/`).
- **Plus de copies de la marque dans fromago** (jetons, base, composants, vues,
  partials de coque) : elles sont servies par `lowdit-kit`.
  Où : un site qui charge fromago **sans** `lowdit-kit` ni minigo.
  Migrer : ajouter le kit en dernier dans la liste des thèmes,
  `theme = ["github.com/lowdit/fromago", "github.com/lowdit/lowdit-kit"]`
  (ou garder minigo, qui l'apporte).
- **Retiré** : `layouts/_default/baseof.html`, gabarit Overgo déjà masqué partout
  (minigo ou higo passent devant). La coque vient du gabarit de base de `lowdit-kit`.

- **Retiré** : `assets/js/mermaid.min.js`, copie : servi par `lowdit-kit`.

### Ajouté

- **Inscription par données** : `data/lowdit/modules/fromago.yaml` (régions
  remplies, modèle servi et sa feuille), lu par le kit (`lowdit/modules`) ;
  remplace la table `[params.lowdit.models.*]` de la config du module
  (`home`, `sheet`). Un site garde la main par `[params.lowdit.models.<m>]`.
  Rien à migrer côté site.

- Modèle `inquiry` déclaré (`[params.lowdit.models.inquiry]`).
- Feuille du modèle `assets/css/views/inquiry.css`, venue de `lowdit-kit` (même
  chemin : transparent).
- `exampleSite` fonctionne sans minigo : `theme = ["github.com/lowdit/fromago", "github.com/lowdit/lowdit-kit"]`.

### Corrigé

- `inquiry.css` lit les rôles du kit (`--lowdit-color-*`) au lieu de la palette
  Lowdit : une marque déclinée s'y applique. Même rendu pour Lowdit.

## v0.3.1

Dernière version distribuée avec des copies de la marque Brand. Historique antérieur : `git log`.
