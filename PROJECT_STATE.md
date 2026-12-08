# État du projet — Fromago

Dernière vérification : **2026-12-08** (revue d'alignement ; `./test-all.sh` du 2026-12-07 15:44, 46 verts / 4 rouges ; faits Git relevés le 2026-12-08). Décisions : `../lowtech-dev-method/DECISIONS.md` (D13 : registre unique). Cap : `../lowtech-dev-method/plans/drafts/P-cap-decembre-2026.md`.

Rôle : couche 5 : module de formulaires et enquêtes.

## Faits vérifiés

- Branche `master`, dernier commit `a0eab58` (2026-12-07 15:00, `form-etats` sur `--lowdit-color-error`), 1 commit non poussé, arbre propre.
- Tags : `pre-nettoyage`, `v0.1` à `v0.2.x`. `data/lowdit/modules/fromago.yaml` présent. Workflows : `gh-pages.yml` (kit, `@main`) et `interviews.yml` (création de PR).

## Contrôles exécutés (2026-12-07, `./test-all.sh`)

- Budget CSS du build production : 71 Ko le 2026-12-07 (plafond 65, rouge) ; **65 Ko le 2026-12-08** après R2 (kit non commité), plafond 71 Ko maintenu (D21 : fromago hors cible de R2), vert.
- Banc de cascade : 22 écarts sur 16 pages. Frontières : 18 (F2 18).
- Vert : build `exampleSite` en développement.

## Non exécuté ou non vérifié

- `./test-all.sh --render` (ui-check, rendu servi) ; lecteur d'écran et utilisateurs ; CI distante (GitHub Actions).

## Écarts connus

- Aucun écart propre : `.doc-body` est dans la feuille `doc-body` du kit ; la page installation (`layout: product`) reçoit `product-doc` par le kit.

## Prochaine étape (cap)

R2 (D21) : scinder `product-doc`, déclarer les feuilles de page ; ne pas relever le plafond.
