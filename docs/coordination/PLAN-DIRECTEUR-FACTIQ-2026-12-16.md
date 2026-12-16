# Factiq — plan directeur de fiabilisation comptable, Factur-X et SaaS

**Version :** 1.0 — 16 décembre 2026  
**Dépôt canonique :** cyrano21/factiq (public)  
**Branche de référence :** main  
**SHA observé :** bfb69c84de29750f3da752eccff96e2e09af47c5  
**Stack observée :** Next.js 16.1.1, React 19, Prisma 6.11.1, SQLite, Bun pour l'exécution déclarée, Stripe Checkout en mode test ; dépendances exactes dans package.json.  
**Statut :** plan documentaire. Aucun test, build, contrôle réglementaire externe, export de facture ou déploiement n'est déclaré exécuté dans cette livraison.

## 0. Mission et périmètre

Factiq est un SaaS de facturation pour indépendants et micro-entrepreneurs français. Le README déclare : clients, factures multi-lignes, numérotation FAC-AAAA-NNNN, statuts brouillon/envoyée/payée, montants en centimes entiers, PDF Factur-X/PDF-A-3B, XML CII EN 16931, franchise en base, plans Gratuit/Pro et pont Stripe en mode test.

Le périmètre couvre la totalité du produit : identité et comptes, clients, devis éventuels s'ils existent réellement, factures, lignes, TVA, mentions, numérotation, documents émis, avoirs/rectificatifs, PDF/XML, validation indépendante, archivage, exports, abonnement, Stripe, sécurité, confidentialité, base SQLite, sauvegarde, UX, accessibilité, exploitation et préparation à la mise en service.

**Le README décrit une préparation de documents Factur-X et une intégration de paiement test. Il ne prouve ni l'homologation d'une plateforme agréée (PDP), ni la transmission réglementaire effective, ni la conformité juridique complète de toutes les situations.** Ne jamais revendiquer ces capacités sans preuves distinctes.

## 1. Invariants comptables et techniques à préserver

Les règles existantes dans AGENTS.md sont prioritaires et ne doivent pas être affaiblies :

- Une facture émise (sent/paid) n'est jamais supprimée ni ramenée au statut brouillon ; une correction doit passer par un document rectificatif ou un avoir conforme au modèle validé.
- Un numéro de facture déjà attribué n'est jamais réutilisé. Le compteur InvoiceCounter doit rester atomique, persistant et unique par utilisateur/année.
- Les montants monétaires sont des entiers en centimes. Aucun Float monétaire en base, API ou calcul. Les quantités peuvent rester fractionnaires selon le modèle.
- Les calculs passent par src/lib/money.ts ; l'arrondi des lignes et de la TVA est couvert par les règles BR-CO-10/17 et les fixtures existantes.
- Une facture ne doit pas mélanger plusieurs taux si le schéma et les totaux ne savent pas les représenter correctement.
- Les routes métier vérifient l'authentification et la propriété userId. Le webhook Stripe est vérifié cryptographiquement et traité de manière idempotente.
- L'accès au plan payant dépend d'un paiement réellement confirmé (payment_status=paid ou webhook signé), jamais du seul paramètre de retour navigateur.
- PDF et XML doivent rester cohérents : même émetteur, client, lignes, dates, totaux, taux, exonérations et identifiants.
- Les pièces émises et les données de démonstration ne doivent jamais être confondues avec des données comptables réelles.

Toute règle légale, fiscale ou de calendrier doit être vérifiée sur des sources officielles à jour (DGFiP, impots.gouv.fr, Légifrance, Commission européenne/EN 16931, FNFE-MPE, documentation technique officielle). Les textes et échéances inscrits dans le README sont des assertions à vérifier, pas une validation juridique.

## 2. Lots opérationnels

### FQ-00 — Baseline et audit intégral en lecture seule
Inventorier pages, routes API, schéma Prisma, scripts, PDF/XML, dépendances, tests, variables d'environnement par nom, tâches planifiées et déploiement. Relever git status, branches, worktrees, PR, SHA et historique récent. Rejouer les tests sur une base SQLite isolée, sans toucher à db/custom.db. Produire une matrice rôle × parcours × état et un registre d'anomalies avec preuves. Vérifier les exports réels sur fixtures synthétiques. Aucun changement applicatif.

**GO :** dénominateurs établis, SHA et environnement identifiés, données réelles protégées, limites d'accès et tests non exécutés déclarés.

### FQ-01 — Réconciliation Git et des travaux existants
Comparer chaque PR/branche au main courant, lire les diffs complets, classer les changements déjà intégrés, utiles, obsolètes, divergents ou non testés. Préserver les branches et travaux locaux. Ne pas fusionner automatiquement les branches anciennes. Vérifier les scripts, lockfiles et versions Bun/Node réellement utilisés.

**GO :** aucun changement utile perdu ou dupliqué, aucune branche divergée fusionnée en bloc, tableau de décision et SHA.

### FQ-02 — Règles fiscales, légales et modèle comptable
Établir la matrice des cas réellement supportés : entreprise individuelle, micro-entreprise, franchise en base, assujettissement TVA, clients professionnels/particuliers, prestations/biens, acomptes, remises, escomptes, pénalités, avoirs et rectificatifs. Comparer les règles du code aux textes officiels et aux règles EN 16931/Factur-X applicables. Identifier les cas non pris en charge et les interdire clairement plutôt que produire un document trompeur. Vérifier les échéances de réforme et le périmètre des obligations selon catégorie d'entreprise. Faire relire les conclusions juridiques/fiscales par un professionnel compétent avant toute revendication de conformité.

**GO :** matrice règles → source officielle/version/date → code → test ; aucune promesse réglementaire non démontrée.

### FQ-03 — Moteur de facturation, argent et numérotation
Tester calculs HT/TVA/TTC, arrondis, quantités, remises, taux, franchise, lignes vides, montants limites, devises non prises en charge et entrées adversariales. Vérifier transaction atomique du compteur en concurrence, retry P2002 borné, unicité et non-réutilisation après suppression de brouillon. Vérifier l'immuabilité des factures émises et la création contrôlée d'avoirs/rectificatifs si implémentée. Aucune modification du schéma sans migration versionnée et test de reprise.

**GO :** tests unitaires, propriété/invariants, concurrence et fixtures comptables indépendantes.

### FQ-04 — PDF Factur-X, XML CII et interopérabilité
Valider XML contre XSD et règles Schematron/validation officielle appropriées, namespaces, guideline, codes de catégorie, montants, arrondis, exonérations, identifiants et dates. Valider PDF/A-3B, XMP, profil Factur-X, pièce XML associée, AFRelationship, OutputIntent, polices, métadonnées et lisibilité. Vérifier la parité PDF ↔ XML ↔ base sur un corpus de fixtures. Tester les lecteurs/validateurs indépendants disponibles. Les tests structurels maison ne suffisent pas à certifier l'interopérabilité.

**GO :** fixtures couvrant les cas supportés, rapports de validateurs indépendants, parité complète et erreurs bloquantes explicites.

### FQ-05 — Comptes, authentification, autorisation et confidentialité
Tester inscription, connexion, expiration/révocation de session, cookies, CSRF, brute force, énumération d'e-mails, réinitialisation de mot de passe si disponible, isolation multi-utilisateur et accès aux documents. Toute route client/facture/export vérifie userId côté serveur. Auditer les données personnelles, IBAN, SIRET, adresse, logs et fichiers exportés. Vérifier les droits d'accès aux pièces et l'effacement des données dans les limites légales de conservation.

**GO :** tests A/B d'isolation, 401/403/404, sessions révocables, logs expurgés et politique de conservation validée.

### FQ-06 — Parcours métier et documents
Tester création/édition de client, brouillon, lignes, prévisualisation, validation, émission, téléchargement, envoi si réellement disponible, paiement déclaré, avoir, export et archivage. Les transitions d'état doivent être explicites, autorisées et traçables. Un bouton « envoyé » ne doit pas affirmer qu'un e-mail a été délivré sans preuve du service d'envoi. Le produit doit distinguer facture créée, émise, transmise, payée et rapprochée.

**GO :** parcours complet sur données synthétiques, états cohérents et journal d'événements vérifiable.

### FQ-07 — Stripe, plans et droits d'accès
Tester uniquement en sandbox : checkout réussi/annulé/refusé, webhook signé, signature invalide, replay, idempotence, événement désordonné, changement d'abonnement, renouvellement, annulation et remboursement de test. L'accès Pro dépend du statut serveur et d'une source de paiement vérifiée. Aucune clé live, carte réelle, facturation ou remboursement réel. Vérifier les quotas Gratuit/Pro et la cohérence de l'interface avec les droits serveur.

**GO :** matrice événements Stripe → état interne → droit d'accès, aucun upgrade sur simple retour client, aucun effet financier réel.

### FQ-08 — SQLite, sauvegarde, restauration et conservation
Vérifier DATABASE_URL, migrations, WAL/SHM, transactions, intégrité, sauvegardes chiffrées, restauration, rétention, export utilisateur et reprise après crash. Vérifier que les fichiers générés et la base ne sont pas inclus par erreur dans l'image publique ou les artefacts. Aucune commande db:push --accept-data-loss sur une base réelle. La durée légale de conservation doit être validée par source officielle et conseil compétent.

**GO :** sauvegarde restaurée sur base isolée, intégrité vérifiée, procédure de reprise et conservation documentées.

### FQ-09 — UX, accessibilité et informations commerciales
Auditer onboarding, tableau de bord, clients, création facture, validation, téléchargement, erreurs, offres, mentions légales et aide. Tester mobile, clavier, focus, contrastes, lecteur d'écran, zoom et états vides/erreurs. Les textes doivent distinguer préparation de fichier, conformité technique testée et transmission via PDP. Aucun faux avis, chiffre, promesse de conformité totale ou preuve client.

**GO :** captures avant/après, parcours réels, accessibilité contrôlée et textes juridiquement prudents.

### FQ-10 — Exploitation et contre-audit indépendant
Vérifier SHA réellement servi, build, configuration, HTTPS, cookies, logs, alertes, sauvegardes, rollback, secrets, dépendances, vulnérabilités et procédures de support. Exécuter lint, typecheck, tests E2E, build et contrôles PDF/XML sur le SHA final. Faire rejouer les cas comptables et de sécurité par un relecteur indépendant. Aucun déploiement ni lancement commercial sans autorisation.

**GO :** preuves attachées au SHA final, aucune faille critique, validation comptable indépendante et décision distincte de release.

## 3. Procédure de vérification

Commandes déclarées dans package.json : `bun run lint`, `bun run build`, `bun run test:e2e`, `bun run db:generate`. Le script E2E nécessite l'environnement prévu par scripts/test-factiq-e2e.sh. Le dépôt ne déclare pas de script typecheck distinct dans le package.json observé ; le vérifier dans la configuration réelle avant d'en inventer un.

- Exécuter les tests sur une copie de base temporaire.
- Ne pas lancer `bun run db:push` sur des données réelles : le script inclut `--accept-data-loss`.
- Ne jamais publier les identifiants de démonstration présents dans le README ; les faire tourner si leur exposition est confirmée et autorisée.
- Aucun secret dans logs, captures, commits ou rapports.
- Tests non exécutés = BLOQUÉ, jamais PASS.

## 4. Définition de terminé

- Les calculs monétaires et numéros sont exacts, atomiques et non réutilisables.
- Les factures émises sont immuables et rectifiées par le mécanisme approprié.
- PDF et XML sont cohérents et validés indépendamment pour les cas annoncés.
- Les règles fiscales et dates de réforme sont sourcées et revues par un professionnel.
- Les comptes et documents sont strictement isolés.
- Stripe reste sandbox jusqu'à autorisation.
- Sauvegarde/restauration vérifiée, données protégées.
- Tests, build et contre-audit réussis sur le SHA final.
- GO technique, GO fusion, GO production et GO commercial sont quatre décisions séparées.

## 5. Journal
- v1.0 — 16/12/2026 : plan établi à partir de main, README, AGENTS.md, package.json et schéma Prisma ; aucun correctif applicatif exécuté.
