# DESIGN.md — Factiq

**Version :** 1.0 — 16 décembre 2026  
**Portée :** application de facturation et documents comptables Factiq.

## Principes
- La clarté comptable prime sur l'animation et la décoration.
- Le design actuel encre/lime et la typographie éditoriale décrits dans le README sont à préserver et auditer ; ne pas créer un thème parallèle.
- Une facture est un document professionnel : hiérarchie, alignement, montants, dates, TVA, identité et références doivent être lisibles et stables.
- Le PDF exporté et l'aperçu à l'écran doivent présenter les mêmes données et totaux.
- Ne jamais utiliser des données comptables réelles dans des captures de test.

## Responsive
Tester 320, 360, 390, 768, 1024 et 1440 px, zoom 200 %, orientation et reflow. Les tableaux de lignes doivent rester éditables sur mobile sans perte de données. Les actions d'émission, téléchargement et suppression de brouillon doivent être distinguées visuellement.

## Accessibilité
Objectif WCAG 2.2 AA : clavier, focus visible/non masqué, labels, erreurs explicites, contrastes (4,5:1 texte normal, 3:1 grand texte/composants), modales et reduced motion. Le statut d'une facture ne doit pas dépendre uniquement d'une couleur.

## États et vérité
Chaque action doit refléter l'état réel du serveur. Distinguer brouillon, émise, payée, avoir, transmission et statut PDP. Aucun faux succès lors d'un échec PDF, XML, Stripe ou e-mail. Afficher les erreurs et une voie de récupération.

## Captures
Toute correction UI exige captures avant/après desktop 1440 et mobile 390, mêmes données synthétiques, rôle, navigateur et état ; ajouter les viewports pertinents. Conserver SHA et environnement. Si l'application ne démarre pas, documenter l'échec plutôt que fabriquer une capture.

## Autorisations
Aucun déploiement, paiement réel, migration destructive, modification de données comptables ou suppression de pièce émise sans autorisation explicite.
