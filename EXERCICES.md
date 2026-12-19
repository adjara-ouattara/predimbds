# Chapitre 2 : réponses aux exercices

## Exercice 2.1 : Choisir une stratégie de branches

### (a) Application Android publiée sur le Play Store toutes les six semaines
**Stratégie recommandée : GitFlow.**
- Les versions sont **planifiées** (cycle fixe de six semaines) : c'est exactement le cas d'usage
  de GitFlow (cf. tableau 2.3 : « applications mobiles en magasin »).
- Une branche `release/x.y` permet de **stabiliser** la version (tests, recette, validation
  par Google Play) pendant que l'équipe continue à développer sur `develop`.
- Les utilisateurs ne mettent pas tous à jour en même temps : une branche `hotfix/*` partant
  de `main` permet de corriger en urgence la version publiée sans embarquer les
  fonctionnalités non terminées.
- La lourdeur de GitFlow est acceptable ici, car on ne livre pas en continu.

### (b) Tableau de bord web interne livré plusieurs fois par jour
**Stratégie recommandée : développement sur tronc (trunk-based)**, à défaut GitHub Flow avec
des branches de quelques heures.
- Livrer plusieurs fois par jour impose une **intégration réellement continue** : chacun
  intègre sur `main` au moins une fois par jour.
- Les fonctionnalités inachevées sont masquées par des **drapeaux de fonctionnalités**
  (*feature flags*), ce qui sépare le déploiement de la mise à disposition.
- Application web interne : une seule version en production, pas de version ancienne à
  maintenir, donc les branches `release`/`hotfix` de GitFlow sont inutiles.
- Condition : tests automatisés solides et pipeline CI rapide. Cette stratégie est corrélée
  aux meilleurs indicateurs DORA.

### (c) Bibliothèque Python open source utilisée par d'autres projets
**Stratégie recommandée : GitHub Flow + étiquettes SemVer** (avec, si besoin, une branche de
maintenance par version majeure, par exemple `1.x`).
- Les contributeurs externes proposent leurs changements par **fork et pull request** :
  la PR est le point de contrôle (revue par les mainteneurs, CI au vert) avant fusion
  dans `main`, qui reste stable.
- Les publications sur PyPI sont marquées par des **étiquettes** (`git tag -a v2.3.0`)
  suivant le **versionnement sémantique**, indispensable puisque d'autres projets
  dépendent de l'API de la bibliothèque.
- Si des utilisateurs restent sur une ancienne version majeure, une branche de
  maintenance (`1.x`) reçoit uniquement les correctifs de sécurité.
- GitFlow serait trop lourd pour des contributeurs bénévoles ; le trunk-based pur est
  difficile avec des contributeurs externes peu coordonnés.

## Exercice 2.2 : Versionnement sémantique (version actuelle : 1.4.2)

Chaque cas part de la version **1.4.2**.

| Changement | Nature | Commit conventionnel | Nouvelle version |
|---|---|---|---|
| (a) Ajout du point d'accès `/batch` | Nouvelle fonctionnalité **compatible** (les clients existants ne sont pas affectés) | `feat(api): ajoute le point d'accès /batch` | **1.5.0** (MINEUR +1, CORRECTIF remis à 0) |
| (b) Correction d'une erreur d'arrondi | Correction **compatible** | `fix(api): corrige l'erreur d'arrondi` | **1.4.3** (CORRECTIF +1) |
| (c) Renommage du champ `classe` en `label` dans `/predict` | **Rupture de compatibilité** : les clients qui lisent `classe` ne fonctionnent plus | `feat(api)!: renomme classe en label` + pied `BREAKING CHANGE: ...` | **2.0.0** (MAJEUR +1, MINEUR et CORRECTIF remis à 0) |

Remarque pour (c) : on aurait pu éviter la version majeure en renvoyant **les deux champs**
(`classe` marqué obsolète et `label`) pendant une période de transition. Ce serait alors un
ajout compatible, donc 1.5.0, et `classe` serait retiré plus tard en 2.0.0.
