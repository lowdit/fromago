# État du projet — Fromago

Dernière vérification : **2026-12-08** (revue d'alignement ; `./test-all.sh` du 2026-12-07 15:44, 46 verts / 4 rouges ; faits Git relevés le 2026-12-08). Décisions : `../lowtech-dev-method/DECISIONS.md` (D13 : registre unique). Cap : `../lowtech-dev-method/plans/drafts/P-cap-decembre-2026.md`.

Rôle : couche 5 : module de formulaires et enquêtes.

## Faits vérifiés

- Branche `master`, dernier commit `a0eab58` (2026-12-07 15:00, `form-etats` sur `--lowdit-color-error`), 1 commit non poussé, arbre propre.
- Tags : `pre-nettoyage`, `v0.1` à `v0.2.x`. `data/lowdit/modules/fromago.yaml` présent. Workflows : `gh-pages.yml` (kit, `@main`) et `interviews.yml` (création de PR).

## Contrôles exécutés (2026-12-07, `./test-all.sh`)

- **Rouge** : budget CSS du build production : 71 Ko (`/en/digitala11y/index.html`) pour un plafond de 65 ; 4 feuilles.
- Banc de cascade : 22 écarts sur 16 pages. Frontières : 18 (F2 18).
- Vert : build `exampleSite` en développement.

## Non exécuté ou non vérifié

- `./test-all.sh --render` (ui-check, rendu servi) ; lecteur d'écran et utilisateurs ; CI distante (GitHub Actions).

## Écarts connus

- **2026-12-08, voulu par l'humain** : `lowdit-kit/scripts/css-budget.json` (non commité) relève le plafond fromago de 65 à 71 Ko, exception temporaire datée. Inscrit dans D21 : exception maintenue, fromago sort des cibles de R2 (fonctionne seul, hors site). `./test-all.sh --sans-banc` du 2026-12-08 est vert sur ce pas à cause de ce relèvement, pas parce que le CSS a diminué (toujours 71 Ko).
- Budget : 64 Ko projetés si `product-doc` et `zones` sortent ; `.doc-body` (~1,5 Ko) revient dans le commun (D21) : ~65,5 Ko, à mesurer.

## Prochaine étape (cap)

R2 (D21) : scinder `product-doc`, déclarer les feuilles de page ; ne pas relever le plafond.
