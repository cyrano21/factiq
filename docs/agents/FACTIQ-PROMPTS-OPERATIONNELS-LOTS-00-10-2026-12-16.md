# Factiq — prompts opérationnels des agents locaux

**Version :** 1.0 — 16 décembre 2026  
**Dépôt :** cyrano21/factiq  
**Plan directeur :** docs/coordination/PLAN-DIRECTEUR-FACTIQ-2026-12-16.md  
**Missions :** FQ-00 à FQ-10.  
**Statut :** prompts rédigés ; attribution, ACK et exécution non établis.

## Contrat commun

Lire intégralement AGENTS.md, README.md, le plan directeur, package.json, prisma/schema.prisma et les documents normatifs du périmètre. Relever SHA, git status, branches, worktrees, versions Bun/Node, variables présentes par nom et données de test. Un seul propriétaire d'écriture par fichier partagé. Les fichiers comptables, les bases et les secrets sont sensibles.

Aucun paiement réel, aucune clé Stripe live, aucune migration destructive, aucun effacement de facture émise, aucune réutilisation de numéro, aucun déploiement ni aucune déclaration de conformité juridique sans autorisation et preuves. Les factures et identités de test doivent être synthétiques. Ne jamais copier les identifiants de démonstration du README dans un rapport ou un commit.

À la fin de chaque mission : SHA départ/fin, diff, fichiers, commandes exactes et codes de sortie, fixtures, rapports PDF/XML, preuves expurgées, statuts PASS/FAIL/BLOQUÉ/NON APPLICABLE, risques et prochaine action. Un test non exécuté n'est jamais PASS.

---

# PROMPT FQ-00 — Baseline exhaustive en lecture seule
**Rôle :** auditeur technique et comptable.  
**Droits :** lecture seule ; tests uniquement sur base isolée.

1. Relever SHA, git status, branches, worktrees, PR, scripts et configuration.
2. Lire AGENTS.md, README, package.json, schema.prisma, tests et docs.
3. Inventorier pages, handlers API, modèles, transitions de facture, exports PDF/XML, Stripe et stockage.
4. Cartographier les parcours compte → client → brouillon → émission → téléchargement → paiement/avoir.
5. Rejouer les tests existants sans base réelle ; identifier les tests qui ne vérifient que des mocks.
6. Produire matrice rôle × route × état × document et registre d'anomalies.
7. Ne modifier aucun fichier applicatif.

**Acceptation :** inventaire exhaustif, SHA et environnement identifiés, base réelle intacte, commandes et résultats consignés.  
**Livrable :** docs/audit/BASELINE-FACTIQ-2026-12-16.md.

# PROMPT FQ-01 — Réconciliation Git
**Rôle :** intégrateur Git.  
**Dépendance :** FQ-00.

Comparer toutes les PR/branches au main courant. Lire les diffs complets, préserver les branches, classer intégré/utile/obsolète/divergé/non testé. Ne pas fusionner les branches anciennes en bloc. Relever les fichiers de configuration d'agents nouveaux ou modifiés. Créer une branche candidate uniquement pour un changement encore utile.

**Acceptation :** aucun changement utile perdu ou dupliqué ; décision motivée par commit et tests.  
**Livrable :** docs/audit/RECONCILIATION-GIT-FACTIQ-2026-12-16.md.

# PROMPT FQ-02 — Fiscalité et conformité
**Rôle :** ingénieur conformité documentaire, avec revue professionnelle indépendante obligatoire.

Établir les situations supportées et les exclusions. Vérifier les règles, dates, mentions et formats auprès de sources officielles actuelles (DGFiP, impots.gouv.fr, Légifrance, EN 16931, FNFE-MPE et documentation Factur-X). Vérifier les obligations selon type d'entreprise et transaction. Ne pas déduire qu'un XML valide signifie que le processus réglementaire complet est conforme. Distinguer préparation, émission, transmission PDP et réception. Soumettre les conclusions à un expert-comptable ou juriste avant revendication publique.

**Acceptation :** matrice source/version/date → règle → code → test ; limites affichées ; avis professionnel documenté.  
**Livrable :** docs/audit/CONFORMITE-FACTIQ-2026-12-16.md.

# PROMPT FQ-03 — Argent, TVA, compteur et immutabilité
**Rôle :** ingénieur backend comptable.

Tester entiers centimes, arrondis par ligne, TVA, franchise, limites, quantités fractionnaires et concurrence. Préserver InvoiceCounter atomique, index unique et non-réutilisation. Vérifier l'immutabilité sent/paid. Ne pas inventer le mécanisme d'avoir : l'implémenter uniquement après validation du modèle comptable et des sources applicables. Aucun Float monétaire.

**Acceptation :** tests de propriétés, concurrence, arrondis et transitions interdites ; aucun numéro réutilisé.  
**Livrable :** docs/audit/ENGINE-COMPTABLE-FACTIQ-2026-12-16.md.

# PROMPT FQ-04 — PDF Factur-X et XML CII
**Rôle :** ingénieur PDF/XML et interopérabilité.

Valider XSD, règles Schematron, profil/guideline, namespaces, totaux, dates, TVA et exonérations. Contrôler PDF/A-3B, XMP, OutputIntent, polices et fichier XML associé. Comparer base, PDF et XML champ par champ. Utiliser des validateurs indépendants reconnus ; les tests internes ne certifient pas seuls l'interopérabilité. Conserver les rapports de validation et fixtures.

**Acceptation :** cas valides et invalides, cohérence intégrale et rapports indépendants.  
**Livrable :** docs/audit/FACTURX-PDF-XML-FACTIQ-2026-12-16.md.

# PROMPT FQ-05 — Authentification et isolation
**Rôle :** ingénieur sécurité.

Tester sessions, cookies, CSRF, brute force, expiration, révocation, accès direct aux exports, séparation de deux comptes et propriété de chaque client/facture. Auditer les données personnelles, IBAN, SIRET, fichiers, logs et politique de rétention. Tester 401/403/404 et les chemins de fuite.

**Acceptation :** aucun accès inter-compte ; secrets et données privées absents des logs ; session contrôlée.  
**Livrable :** docs/audit/SECURITE-FACTIQ-2026-12-16.md.

# PROMPT FQ-06 — Parcours de facturation
**Rôle :** ingénieur produit/backend.

Tester les transitions client, brouillon, émission, téléchargement, paiement déclaré, avoir et rectificatif lorsqu'ils existent. Vérifier que l'UI n'annonce pas un envoi e-mail ou une transmission PDP non réalisés. Rendre les erreurs récupérables et préserver la trace de chaque changement. Tester desktop/mobile.

**Acceptation :** parcours complet et statuts non ambigus sur données synthétiques.  
**Livrable :** docs/audit/PARCOURS-FACTIQ-2026-12-16.md.

# PROMPT FQ-07 — Stripe et plans
**Rôle :** ingénieur paiement.

Sandbox seulement. Tester checkout annulé/refusé/réussi, webhook invalide, replay, événements désordonnés, idempotence, renouvellement et annulation. Les droits Pro dépendent d'une confirmation serveur. Ne jamais utiliser de clé live ou carte réelle.

**Acceptation :** matrice webhook → état → droit d'accès ; aucun upgrade par simple URL.  
**Livrable :** docs/audit/STRIPE-FACTIQ-2026-12-16.md.

# PROMPT FQ-08 — Base, sauvegardes et conservation
**Rôle :** ingénieur données/SRE.

Tester migrations et sauvegardes SQLite sur copies isolées, WAL/SHM, intégrité, restauration, permissions et chiffrement. Évaluer les durées de conservation des pièces comptables auprès de sources officielles et d'un professionnel. Ne jamais utiliser db:push --accept-data-loss sur une base réelle.

**Acceptation :** restauration démontrée sur base isolée et procédure documentée.  
**Livrable :** docs/audit/PERSISTANCE-FACTIQ-2026-12-16.md.

# PROMPT FQ-09 — UX et accessibilité
**Rôle :** ingénieur frontend et accessibilité.

Auditer création de facture, saisie des montants, erreurs, aperçu PDF, téléchargement, clients, abonnement et pages légales. Tester 320/360/390/768/1024/1440 px, clavier, focus, labels, contrastes, zoom et lecteur d'écran. Captures avant/après desktop et mobile. Ne pas masquer les fonctions ni utiliser de faux témoignages ou promesses réglementaires.

**Acceptation :** parcours vérifiés, captures comparables, accessibilité contrôlée.  
**Livrable :** docs/audit/UX-FACTIQ-2026-12-16.md.

# PROMPT FQ-10 — Contre-audit et release
**Rôle :** QA indépendant.

Rejouer les tests monétaires, sécurité, factures émises, numérotation, PDF/XML, Stripe sandbox, sauvegarde/restauration, build et parcours navigateur sur le SHA final. Vérifier les diffs et les tests supprimés/affaiblis. Classer chaque critère PASS/FAIL/BLOQUÉ/NON APPLICABLE. Aucun merge, déploiement ou lancement sans autorisation.

**Acceptation :** preuves indépendantes, aucune faille critique, GO/NO-GO motivé.  
**Livrable :** docs/qa/CONTRE-AUDIT-FACTIQ-2026-12-16.md.
