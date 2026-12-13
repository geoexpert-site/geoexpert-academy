# Plan d'amélioration de la plateforme GeoExpert Academy

> **À lire au début de chaque session.** Ce fichier dit exactement où on en est.
> Légende : `[ ]` à faire · `[~]` en cours · `[x]` fait et testé · **(en ligne)** = visible par les apprenants.

## Règles validées (rappel)

- **Règle n° 1 :** on ajoute, on ne change pas l'existant (page de connexion, barre du haut, colonne de gauche, bandeau de bienvenue, cartes de chiffres, « Vos modules » : identiques).
- On travaille sur l'environnement de test, jamais directement sur la version des apprenants.
- Sauvegarde complète (code + données) avant chaque phase.
- Captures avant / après (téléphone + ordinateur) à la fin de chaque phase.
- Les fiches actuelles restent dans KV (`ACCESS`) sans changement. Les nouvelles données vont dans une base D1.

## Décisions prises (24 octobre 2026)

1. **Annonces :** affichées dans la nouvelle bande sous le bandeau de bienvenue (avec le message du jour), pas au-dessus.
2. **Attestation :** la carte actuelle ne change pas ; une nouvelle carte « Mon attestation » apparaît quand l'attestation est disponible, après validation de l'exercice final par le formateur dans l'admin.
3. **Phrase du bas du tableau de bord :** « enregistrées sur cet appareil » devient « sauvegardées sur votre compte » (seul texte existant modifié), au moment où la synchronisation est en ligne.
4. **Nettoyage :** suppression de l'ancien `worker.js` à la racine et de l'ancienne page `acces-vprhjahnzhi4r961t6y0.html`.

## Phase 1 — Fondations et suivi (≈ 20 h)

- [x] Environnement de test (Worker + KV + D1 de test) et sauvegarde du code et des données
- [x] Captures « avant » de référence (`C:\Users\HP\Documents\GitHub\geoexpert-captures\avant-phase-1\`)
- [x] Progression et notes enregistrées sur le serveur (fusion automatique de ce qui est sur le téléphone, sans perte) — testé (18/18 + compatibilité), **pas encore en ligne**
  - Worker : `/api/login` renvoie `progress`, nouvelle route `/api/sync` · tables D1 dans `worker/schema.sql`
  - Page : file d'attente hors connexion, fusion à la 1re connexion, textes « sur votre compte » (phrase du bas + aide du champ de notes)
  - Compatible dans les deux sens : nouvelle page + ancien Worker = fonctionnement d'avant ; ancienne page + nouveau Worker = OK
  - Tests : `GeoExpert-Outils\test-synchro.mjs`, `test-compat.mjs` · captures + différences : `geoexpert-captures\apres-sauvegarde-progression\`
- [~] Sécurité admin : Cloudflare Access + vérification dans le Worker + limite de tentatives
  - [x] Worker d'administration séparé (`ROLE = "admin"`, config `worker/wrangler-admin-test.toml`) qui sert la page `worker/admin.html`
  - [x] Vérification du jeton Access dans le Worker (signature, audience, émetteur, expiration, e-mail autorisé) — refus testé
  - [x] Limite : 5 mots de passe faux / 15 min → blocage 15 min (table `admin_fails`) — testé
  - [x] Worker apprenant de test en `ROLE = "apprenant"` : plus aucune route admin — testé
  - [x] Access activé sur `geoexpert-admin-test` (équipe `gentle-haze-1336.cloudflareaccess.com`) ; sans connexion : renvoi vers la page de connexion Cloudflare (testé 3/3) ; Worker apprenant non touché
  - [x] Test réel par l'administrateur réussi (e-mail + code + mot de passe) ; son e-mail vérifié apparaît dans le Journal
- [x] Journal d'activité (créations, déblocages, désactivations, prolongations, modules, vidéos, fichiers, mots de passe faux) — onglet « Journal », testé (9/9 + 3/3)
- [x] Tableau de bord admin (actifs, nouveaux, en essai, inactifs > 7 j, jamais connectés, progression moyenne, formations les plus suivies) — premier onglet, testé 13/13 en local + non-régression en ligne, **pas encore en ligne**
  - `/admin/state` renvoie `stats` + pour chaque apprenant `done`, `lessons`, `lastActivity` (servira à la fiche apprenant)
  - index des codes dans D1 (table `codes`) : nouveaux codes visibles tout de suite ; liste KV complète (plus de limite à 500)
- [x] Fiche de chaque apprenant + notes privées de suivi — testé 19/19 en local + non-régression, **pas encore en ligne**
  - bouton « Fiche » dans Apprenants (fenêtre) + champ de recherche · routes `/admin/student`, `/admin/note`, `/admin/note-delete` · table `admin_notes`
  - « Exercices faits » viendra avec la case « J'ai fait l'exercice » (phase 2)
- [x] Actions en un clic avec confirmation (module par liste, prolonger 30 j / 3 / 6 / 12 mois, tout débloquer, désactiver / réactiver, remplacer un code perdu en gardant la progression) — testé 16/16 en local + non-régression, **pas encore en ligne**
  - section « Actions » de la fiche · route `/admin/replace` (déplace progression, notes, suivi ; ancien code désactivé et non réactivable)
  - confirmations ajoutées aux boutons existants de la liste ; « + Module » ouvre la fiche sur la liste (fin du `prompt`)
- [x] Relances WhatsApp (bienvenue J1, code pas utilisé, essai J5, inactif 7 j, fin de formation) + liste « À relancer aujourd'hui » + suivi de l'essai (« Suivi fait ») — testé 25/25 en local, **pas encore en ligne**
  - onglet « 📣 Relances » (2e) avec compteur, bandeau sur le tableau de bord, partie « WhatsApp et relances » dans la fiche
  - numéro WhatsApp facultatif (Nouvel accès + fiche), table `contacts` ; relances faites : table `relances` ; règles : `dueRelances()` dans le Worker
  - les numéros et relances suivent l'apprenant en cas de code remplacé
- [x] Apprenant : message du jour sous le bandeau + carte « Essai et assistance » sous les cartes de chiffres — testé 15/15 (6 situations, téléphone, sombre, ancien Worker), **pas encore en ligne**
  - message unique selon la situation : terminé / essai fini / absent ≥ 5 j / nouveau / jour X d'essai / presque fini / sinon prochaine leçon + astuce du jour
  - `/api/login` renvoie en plus `trialStart`, `assistanceEnd` (3 mois après le début), `prevVisit`
  - **preuve « existant inchangé »** : `GeoExpert-Outils\comparer-elements.mjs` compare la page originale (étiquette git) et la nouvelle,
    bloc par bloc ; nouveautés masquées → 34/34 blocs identiques au pixel (ordinateur + téléphone, clair + sombre).
    Résultats : `geoexpert-captures\preuve-existant-phase-1\`
- [x] Export CSV des apprenants (bouton dans Apprenants ; « ; » + UTF-8 pour Excel ; protection contre les formules ; noté au Journal) — testé 8/8
- [x] Liste admin : plus de limite à 500 apprenants (et plus d'attente de 60 s pour un nouveau code)
- [x] Nettoyage (décision 4) : `worker.js` (racine) et `acces-vprhjahnzhi4r961t6y0.html` supprimés ; `admin-b7x…html` remplacée
  par un renvoi vers https://geoexpert-admin.geographe07.workers.dev ; `.gitignore` pour `.wrangler/`
- [x] Politique de confidentialité mise à jour (§2.3 espace apprenant, §3 relances, §4 conservation, §5 sécurité ; date 25/10/2026)
- [x] Configuration de production prête (`worker/wrangler-prod.toml`, `worker/wrangler-admin-prod.toml`, vérifiées à blanc)
- [x] Livrables : `RAPPORT-PHASE-1.md` (tests, captures), `MISE-EN-LIGNE-PHASE-1.md` (étapes + retour en arrière), `GUIDE-ADMIN.md`
- [~] **Mise en ligne** — suivre `MISE-EN-LIGNE-PHASE-1.md` (accord donné le 25/10/2026)
  - [x] 1. Sauvegarde production : `GeoExpert-Sauvegardes\2026-10-25-avant-mise-en-ligne-phase-1\` (3 clés KV + code de `main` 9bbc348)
  - [x] 2. Base `geoexpert-prod` créée (id 50f98a67-8c17-4936-a4f7-20363bdf981a), 9 tables
  - [x] 3. Worker `geoexpert-admin` en ligne, verrouillé (403 partout tant qu'Access n'est pas configuré)
  - [x] 4. 👤 Access activé sur `geoexpert-admin` (POLICY_AUD dans `worker/wrangler-admin-prod.toml`)
  - [x] 5. 👤 Mot de passe admin installé (présence vérifiée, valeur jamais vue)
  - [x] 6. `geoexpert-admin` configuré avec Access ; sans e-mail → renvoi vers la connexion Cloudflare ; faux jeton refusé
  - [x] 7. 👤 Test de connexion par l'administrateur réussi
  - [x] 8. Worker `espace-apprenant-api` mis à jour (version 6ff55243 ; avant : 17015681) — l'ancienne page fonctionnait avec (5/5)
  - [x] 9. Site publié : commit cab2244 sur `main` (GitHub Pages). `_config.yml` : documents internes et `worker/` plus publiés
  - [x] 10. Vérifications en production avec un code de test : 7/7 (connexion, vidéo signée, verrou d'essai, sauvegarde,
        progression retrouvée sur un 2e appareil) ; code de test ensuite supprimé (données de production revenues à 3 clés)
  - **Phase 1 EN LIGNE le 25/10/2026 — VALIDÉE par l'administrateur le 25/10/2026**

## Phase 2 — Régularité (≈ 14 h)

- [x] Objectif de la semaine + jauge — section « Mes progrès » sous « Vos modules » ; 1, 2, 3, 5 ou 7 leçons ; semaine du lundi au dimanche (UTC) ; table `prefs`
- [x] Série de semaines actives — semaines d'affilée avec au moins une leçon datée ; la semaine en cours compte dès sa 1re leçon
- [x] Badges liés à de vraies étapes : 1re leçon, 1er chapitre, 1er exercice fait, 4 semaines d'affilée, formation terminée (date seulement si elle est sûre)
  - testés ensemble avec « Mes notes » et les exercices : 14/14 apprenant + 3/3 admin, **pas encore en ligne**
- [x] Annonces du formateur (écriture dans l'admin, affichage côté apprenant) — testé 10/10 admin + 6/6 apprenant, **pas encore en ligne**
  - onglet admin « 📢 Annonces » (3e) : texte + cible (toutes / une formation) + durée (7, 14, 30 j, sans fin) + aperçu ; retirer avec confirmation
  - apprenant : 3 annonces max., au-dessus du message du jour (décision 1), « × » pour masquer sur l'appareil · table `annonces`, `/api/login` → `annonces`
- [x] Entrée « Mes notes » dans la colonne de gauche (sous « Tableau de bord », avec le nombre de notes) → page listant toutes les notes
- [x] Case « J'ai fait l'exercice » (visible dans la fiche apprenant) — sous chaque exercice disponible ; table `exercises` ; fiche admin « Exercices faits X / Y » ; colonne dans l'export
- [x] **Preuve pixel phase 2** (`comparer-elements.mjs … cacher phase-2`) : 42/42 blocs identiques à la page en ligne (fin de phase 1) ;
  et 34/34 identiques à la page d'origine des vidéos publicitaires (tous les ajouts masqués) → `geoexpert-captures\preuve-existant-phase-2\`
- [x] Mini-quiz modifiables depuis l'admin (onglet « Quiz » sur la page de leçon) — 9/9 admin + 12/12 apprenant, **pas encore en ligne**
  - onglet admin « ❓ Quiz » (éditeur 1 à 5 questions, statistiques) ; tables `quizzes`, `quiz_results` ; routes `/api/quiz`, `/api/quiz-answer` (correction côté serveur)
- [x] Mode économie de données (à vérifier avec le lecteur Bunny) — case sous la vidéo, `levelCap=true` (Bunny n'a pas de réglage de qualité imposée) ; auto si connexion lente — 7/7
- [x] Fin de phase 2 : tous les tests relancés (voir `RAPPORT-PHASE-2.md`), captures `apres-phase-2-apprenant`, guide (§6 à §8),
  politique de confidentialité, `MISE-EN-LIGNE-PHASE-2.md` (sans étape technique pour l'administrateur)
- [x] **Mise en ligne de la phase 2 — EN LIGNE le 25/10/2026** (accord de l'administrateur donné)
  - sauvegarde : `GeoExpert-Sauvegardes\2026-10-25-avant-mise-en-ligne-phase-2\` ; tables ajoutées dans `geoexpert-prod` (14 tables)
  - `geoexpert-admin` → version 26e1e07e (avant : 02697476) ; `espace-apprenant-api` → version 7a610aab (avant : 6ff55243)
  - site publié : `main` = 62f6315 ; ancienne page + nouveau Worker vérifiée avant publication (connexion, vidéo, verrou d'essai)
  - production vérifiée avec un code de test : 8/8 (Mes progrès, objectif, vidéo signée + économie de données, exercice,
    Mes notes, enregistrement serveur, 2e appareil) ; code de test ensuite supprimé (production revenue à 3 clés)
  - **Phase 2 VALIDÉE par l'administrateur le 25/10/2026**
- [x] Suppression des données d'un apprenant (bouton dans la fiche + liste des accès terminés depuis 12 mois), pour respecter la politique de confidentialité — testé 11/11, **pas encore en ligne**
  - fiche → « Supprimer définitivement ses données » (taper SUPPRIMER) ; efface aussi les anciens codes remplacés ; journal gardé sans le nom · route `/admin/purge`
  - rappel en haut de « Apprenants » + note du tableau de bord quand un accès est fini depuis plus de 12 mois

## Phase 3 — Fin de parcours et contenu (≈ 16 h)

- [x] Attestation PDF avec code unique + page publique « Vérifier un certificat » — 16/16 admin + 16/16 apprenant/vérification, **pas encore en ligne**
  - délivrée par l'admin dans la fiche (décision 2 : après validation de l'exercice final ; nom complet modifiable) ; numéro `ATT-XXXX-XXXX` ; révocable
  - apprenant : carte « 🎓 Mon attestation » APRÈS les 2 cartes existantes ; PDF A4 paysage fait sur l'appareil (jsPDF + QR, chargés à la demande avec SRI), 68 Ko
  - `verifier-certificat.html` (en-tête et pied du site) + route publique `GET /api/certificat?id=` ; lien ajouté dans la FAQ ; tables `certificates`
- [x] Avis de fin de formation + choix des avis publiables dans l'admin — carte « Votre avis » (étoiles, commentaire, accord de publication) ;
  onglet admin « 🎓 Attestations & avis » : publiable seulement avec accord, Copier, Masquer ; table `reviews`
- [x] Gestion du contenu sans coder (ajouter, renommer, réordonner, masquer, fichiers par leçon) — 18/18 admin + 7/7 apprenant, **pas encore en ligne**
  - onglet « 📚 Contenu » ; table `content` (liste de leçons par formation, le code reste la référence ; « Revenir au contenu d'origine »)
  - clés de leçon jamais réutilisées (`maxNum`) ; leçons masquées : progression gardée, exclues des comptes ; essai = 3 premières leçons visibles
  - fichiers par leçon (`<leçon>-fN`), vrai nom/extension gardés ; catalogue mis en cache 30 s dans le Worker
  - **corrigé au passage (bug déjà en ligne)** : les téléchargements arrivaient tous en « Exercice_GeoExpert.pdf » (en-tête non exposé) → vrai nom + extension
- [x] Fin de phase 3 : guide (§7 bis, §7 ter, §8), politique de confidentialité, `MISE-EN-LIGNE-PHASE-3.md`, `RAPPORT-PHASE-3.md`
- [x] **Mise en ligne de la phase 3 — EN LIGNE le 25/10/2026** (accord de l'administrateur donné)
  - sauvegarde : `GeoExpert-Sauvegardes\2026-10-25-avant-mise-en-ligne-phase-3\` ; tables `content`, `certificates`, `reviews` ajoutées en production
  - `geoexpert-admin` → e6713b5d (avant : 26e1e07e) ; `espace-apprenant-api` → 76f93681 (avant : 7a610aab) ; `main` = fd06f46
  - ancienne page + nouveau Worker vérifiée avant publication : 8/8
  - production vérifiée : 6/6 (carte attestation + PDF réel, avis, page « Vérifier un certificat » en ligne) + téléchargement réel
    « Exercice_pratique_1.pdf » avec son vrai nom ; code de test, attestation et avis de test supprimés (production propre)
  - **Phase 3 VALIDÉE par l'administrateur le 25/10/2026 — le plan des 3 phases est terminé.**

## Paiements automatiques DigitalPaye (demande du 25/10/2026)

Objectif : chaque paiement réussi arrive seul dans l'admin ; un bouton crée le code et ouvre WhatsApp avec le message prêt.
Le parcours du client ne change pas. Détails, test Sandbox, mise en ligne et retour en arrière : `MISE-EN-LIGNE-PAIEMENTS.md`.

- [x] Étape 1 : documentation DigitalPaye lue (https://digitalpaye.gitbook.io/docs ; docs.digitalpaye.com répond 403)
  - webhooks signés HMAC-SHA256 (`X-DigitalPaye-Signature: sha256=…`), événements `transaction.successful` / `failed`…, 5 renvois max.
  - API : `POST /v1/auth/token` (Basic clé:secret, jeton 10 min) puis `GET /v1/collect/:reference`
  - **Le lien payé est connu** : métadonnée `payment_link_token` (vu dans le détail d'une vraie transaction, ex. `rxlgDDoMiBCu` = Google Earth)
  - Sandbox : sélecteur SANDBOX/PRODUCTION du tableau de bord ; numéros 0700000000 (réussi), 0700000001 (échoué)
- [x] Sauvegarde `GeoExpert-Sauvegardes\2026-10-25-avant-paiements\` (4 clés KV + D1 prod + D1 test + code) ; étiquette `sauvegarde-avant-paiements` ; branche `paiements`
  - nouvel outil : `GeoExpert-Outils\sauvegarde-prod.mjs <dossier>`
- [x] Worker : route `/webhook/digitalpaye` (Worker apprenant seulement ; en local aussi pour les tests) — `webhookDigitalPaye()`
  - signature vérifiée → confirmation par l'API (seule sa réponse fait foi) → `INSERT OR IGNORE` par référence
  - liens du site → produit : constante `LIENS` ; prix : `PRIX` ; montant plus faible / lien inconnu / devise → « À vérifier » (sans code)
  - Sandbox refusée sauf si `DP_SANDBOX = "oui"` (Worker de test) ; liens Sandbox : `DP_LIENS_TEST` (test seulement)
  - secrets : `DP_WEBHOOK_SECRET`, `DP_API_KEY`, `DP_API_SECRET` (installés par l'administrateur, jamais vus) ; `DP_API_URL` (tests locaux)
  - table `paiements` ; routes `/admin/paiements`, `/admin/paiement-code` (un code par paiement, même en double clic), `/admin/paiement-statut` (Ignorer)
  - création de code partagée avec « Nouvel accès » (`createAccess`, comportement identique) ; suppression des données et remplacement de code suivent le paiement
- [x] Admin : onglet « 💳 Paiements reçus » (2e) + bandeau « X code(s) à envoyer » sur le tableau de bord ; écrans existants inchangés
- [x] Tests locaux `test-paiements.mjs` : 49/49 (faux serveur DigitalPaye sur 127.0.0.1:8798) ; captures `avant-paiements` / `apres-paiements`
- [x] Worker de test déployé (`espace-apprenant-api-test` 49c8a92e, `geoexpert-admin-test` f60b065d) + table dans `geoexpert-test`
- [x] Guide (§2 bis), politique de confidentialité (§2.3, §3, §4 — sur la branche, pas encore publiée), `MISE-EN-LIGNE-PAIEMENTS.md`
- [x] Test Sandbox de bout en bout **réussi** (25/10/2026) : DP4B1DEA47 reçu (prénom, numéro, lien) → code Google Earth + message conforme ; échoué ignoré
  - l'API DigitalPaye a d'abord refusé les appels de Cloudflare (HTTP 520, même avec identifiants factices), puis a répondu ;
    le webhook ne contient que `data: { reference, status, amount, currency… }` → **mode de secours** : signature seule,
    formation par le montant si un seul prix, « Client à compléter » (nom + WhatsApp saisis dans l'admin). Tests : 66/66
  - secrets installés par l'administrateur via le panneau Terminal (Claude lance la commande, l'administrateur colle) : méthode à reprendre en production
  - Worker de test : `DP_LIENS_TEST` = `Ez59IkOJHAO1` → google ; versions `espace-apprenant-api-test` ada0776e, `geoexpert-admin-test` c559f972
  - ⚠️ l'admin de test a son propre mot de passe (`GeoExpert-Outils\mot-de-passe-admin-TEST.txt`) : bien le préciser
- [x] **Mise en ligne — EN SERVICE le 25/10/2026** (accord de l'administrateur donné)
  - sauvegarde : `GeoExpert-Sauvegardes\2026-10-25-avant-mise-en-ligne-paiements\` ; table `paiements` ajoutée dans `geoexpert-prod`
  - `geoexpert-admin` → d9240891 (avant : e6713b5d) ; `espace-apprenant-api` → 0c9d319f (avant : 76f93681)
  - clé DigitalPaye Production « Site GeoExpert » (sans « Retrait »), 3 secrets installés par l'administrateur via le Terminal (vérifiés par nom)
  - vérifié : connexion apprenant et certificats inchangés, admin protégé par Access, faux webhook refusé (401), « Envoyer un test » de DigitalPaye livré (200)
  - site publié (politique de confidentialité) : fusion de `paiements` dans `main`
  - à suivre : premier vrai paiement dans « Paiements reçus » ; réponse du support DigitalPaye (API parfois en 520 depuis Cloudflare)
- Points à suivre : date de déblocage du message = si le client se connecte le jour même ; un nouveau lien de paiement
  doit être ajouté à `LIENS` (sinon « À vérifier ») ; paiements ignorés sans code : pas encore de suppression automatique.

## Titres des leçons corrigés + quiz QGIS chapitre 1 (demande du 25/10/2026)

- [x] Fautes d'orthographe corrigées dans 86 titres de leçons (constante `CATALOG` de `worker/worker.js` ; la table `content`
  était vide en test et dans la dernière sauvegarde de production). Avant / après : `Downloads\titres-lecons-avant-apres.md`. Branche `corrections-titres-quiz`.
- [x] Quiz QGIS chapitre 1 relu et corrigé (ordre des réponses mélangé : 17 / 16 / 17 ; nuances sur les surfaces en degrés) :
  `Downloads\quiz-qgis-chapitre1-corrige.md` et `.json` (hors du dépôt public : les réponses ne doivent pas être publiées)
- [x] Workers de test déployés ; 50 questions chargées dans `geoexpert-test` (18 leçons, `qgis1-v02` à `qgis1-v19`) ; vérifié sur la page apprenant (3 / 3)
  - tests : tout réussi sauf `test-relances` « Code reçu aujourd'hui » (échoue aussi sans ces changements : test lancé en fin de soirée)
- [x] **Mise en ligne — EN LIGNE le 25/10/2026** (accord de l'administrateur donné)
  - sauvegarde : `GeoExpert-Sauvegardes\2026-10-25-avant-titres-quiz\` (KV + D1 + code de `main`) ; étiquette `sauvegarde-avant-titres-quiz`
  - production avant : `content` vide, aucun quiz → rien écrasé
  - `espace-apprenant-api` → a48b0dc5 (avant : fe27980e) ; `geoexpert-admin` → 55fe9c06 (avant : a1f554e9)
  - `geoexpert-prod` : 18 quiz, 50 questions (auteur « import quiz chapitre 1 »)
  - vérifié : faux code refusé (401), « Vérifier un certificat » OK, faux webhook refusé (401), admin renvoyé vers Access, page apprenant 200
  - retour en arrière : `wrangler rollback` vers les versions « avant » ci-dessus ; quiz : `DELETE FROM quizzes WHERE who = 'import quiz chapitre 1'`

## Cours PDF par formation vidéo (demande du 26/10/2026)

- [x] 9 documents rédigés (HTML) et générés en PDF A4 dans `ressources/cours/<clé>/` (qgis1, qgis2, arc1, arc2, tele, web, kobo, google, pack)
  - style commun : `ressources/cours/commun/` (cours.css, logo du site, fond de couverture en image) ; source : `ressources/Formation_Geomaticien_Operationnel_ (1).pdf`
  - générer un PDF : `node GeoExpert-Outils\cours-pdf.mjs <cours.html>` (2 passes, numéros du sommaire) ; aperçu : `apercu-pdf.mjs` ; liste des points : `python -I points-a-verifier.py ressources\cours`
- [x] Corrections du formateur : QGIS 1 et 2, ArcGIS 1 et 2, Télédétection et Google Earth terminés (0 point)
- [ ] En pause (décision du 30/10/2026, campagne centrée sur les modules 1, 2 et Télédétection) : Webmapping (5 points), KoboToolbox (2 points), Projet final du Pack (3 points) — voir `ressources/cours/POINTS-A-VERIFIER.md`
- ⚠️ `ressources/` n'est pas suivi par git et ne doit pas aller sur `main` (dépôt public) ; diffusion prévue par l'onglet Fichiers de l'admin
- « Document réservé à [Prénom Nom] » : texte neutre pour l'instant ; l'ajout du nom au téléchargement est une fonction à développer

## Gros fichiers privés sur Cloudflare R2 (demande du 26/10/2026)

Objectif : les apprenants téléchargent depuis leur espace des fichiers privés et volumineux (ex. vieux plan raster de 200 Mo,
plus tard données d'exercices et de projets finaux). Google Drive écarté (lien public oublié = fuite).
Décision de l'administrateur : R2 seulement pour ses propres données ; pas d'images satellites (gratuites à la source) ; rester sous 10 Go.

- [x] R2 activé par l'administrateur (carte demandée = vérification) + **alerte de budget 1 $** par e-mail (26/10/2026)
- [x] Buckets **privés** `geoexpert-fichiers-test` et `geoexpert-fichiers` (r2.dev désactivé, aucun domaine public — vérifié) ;
  binding `FICHIERS` dans les 4 configurations + `wrangler-local.toml` (R2 simulé)
- [x] Choix technique (limites du plan gratuit vérifiées : 10 ms de calcul, durée et taille de réponse non limitées,
  requêtes entrantes limitées à 100 Mo) : `/api/file` fait les mêmes vérifications qu'avant (code, formation, leçon visible,
  verrou d'essai) puis renvoie `{ url }` = lien signé HMAC (`DL_SECRET`) valable 30 min vers **le Worker** (`GET /dl/<fichier>/<exp>/<signature>`),
  qui lit R2 en streaming (reprise `Range` possible). Ni code d'accès dans l'adresse, ni clé S3. La page apprenant n'a pas changé :
  elle suivait déjà un `{ url }` → téléchargement natif du navigateur (pas de 200 Mo en mémoire sur le téléphone).
  - fichier R2 = entrée de leçon `{ k: <leçon>-fN, title, r2: <nom dans R2>, size }` dans la table `content` ; titre affiché avec la taille
  - secret `DL_SECRET` : valeur aléatoire installée par Claude (personne n'a besoin de la connaître) — **test seulement pour l'instant**
- [x] Admin, onglet 📚 Contenu : « 📦 Rattacher un gros fichier » sous chaque leçon + carte « Gros fichiers » (espace utilisé sur 10 Go,
  orange dès 8 Go, leçon de chaque fichier, « Aucune leçon » si inutilisé). Routes `/admin/r2`, `/admin/r2-attach` ; « Retirer » détache seulement
- [x] Dépôt par le tableau de bord Cloudflare ou wrangler (≤ 315 Mo) — guide §7 quater
- [x] Tests `GeoExpert-Outils\test-gros-fichiers.mjs` : admin local 17/17 ; apprenant en ligne 18/18 (refus sans code / faux code /
  autre formation, verrou d'essai, signature et date falsifiées refusées, **120 Mo téléchargés et identiques (SHA-256)**, reprise Range,
  bucket non public : r2.dev désactivé, aucun domaine, accès S3 sans clé refusé, téléchargement réel dans Edge). Ajoutés à `tous-les-tests.mjs`.
  Non-régression : `test-contenu.mjs admin` 18/18. (Réseau très instable le 26/10 : `local.mjs` réessaie maintenant sans `ping`.)
  Le fichier de test de 120 Mo reste dans `geoexpert-fichiers-test` (compte dans les 10 Go).
- [x] **Preuve pixel** (page apprenant non modifiée ; Worker de test avec R2) : 50/50 blocs identiques à la fin de phase 3
  (`cacher phase-3`) et 34/34 identiques à la page d'origine des vidéos publicitaires (`cacher`) → `geoexpert-captures\preuve-existant-gros-fichiers\` ;
  capture du fichier sous la leçon : `geoexpert-captures\apprenant-gros-fichier.png`, admin : `admin-gros-fichiers-*.png`
- [x] Workers de test déployés : `espace-apprenant-api-test` 7a759cc3, `geoexpert-admin-test` 8d4283b4
- [x] **Mise en ligne — EN LIGNE le 30/10/2026** (accord de l'administrateur donné)
  - sauvegarde : `GeoExpert-Sauvegardes\2026-10-30-avant-gros-fichiers\` (3 clés KV + D1 prod + code de `main` fbdc9b8)
  - `DL_SECRET` installé sur `espace-apprenant-api` (valeur aléatoire, autres secrets inchangés)
  - `geoexpert-admin` → 5730f4aa (avant : 55fe9c06) ; `espace-apprenant-api` → 86229fd8 (avant : a48b0dc5) ; site non republié (page inchangée)
  - production vérifiée : `GeoExpert-Outils\verif-prod-gros-fichiers.mjs` 14/14 (refus sans code / faux code, verrou d'essai, lien signé,
    lien falsifié refusé, fichier identique, bucket privé, téléchargement réel depuis geoexpertacademy.ci, admin derrière Access) ;
    + faux webhook 401, « Vérifier un certificat » OK. Code de test, fichier de test et ligne `content` supprimés (production revenue à 3 clés KV, `content` vide)
  - retour en arrière : `wrangler rollback` vers les versions « avant » ci-dessus (les gros fichiers rattachés disparaîtraient alors de la page)
  - code enregistré dans git sur `main` (commit « Gros fichiers privés sur Cloudflare R2 », 30/10/2026)

## Titres et durées des leçons Google Earth (demande du 30/10/2026)

- [x] Formation Google Earth : les 8 titres « VIDÉO 8. ... partie N » remplacés par les titres des leçons Google Earth des chapitres 1 (contenu identique)
- [x] Vraies durées des leçons Google Earth dans ArcGIS 1 (arc1-v09 à v15) et QGIS 1 (qgis1-v11 à v17)
- [x] Sauvegarde `GeoExpert-Sauvegardes\2026-10-30-avant-titres-google\` ; branche `titres-google`
- [x] Test : titres et durées vérifiés par l'API apprenant (`GeoExpert-Outils\verif-titres.mjs`) ; `test-contenu.mjs` interrompu par des coupures réseau (données de test remises en état à la main)
- [x] **En ligne le 30/10/2026** : `espace-apprenant-api` → a5038974 (avant : 86229fd8) ; `geoexpert-admin` → e724425c (avant : 5730f4aa) ; contrôles : faux code 401, page apprenant 200, admin renvoyé vers Access
- [x] arc2-v04 renommé « Leçon 3 : Comment définir les classes d'altitude du relief et la pente » et qgis1-v10 (leçon 9 en trop) masqué : voir « Finalisation pour la campagne »

## Titres et durées des leçons Télédétection (demande du 30/10/2026)

- [x] Nouveau montage : 23 leçons (introduction + leçons 1 à 22, ArcMap, Landsat 2013 et 2025) à la place des 6 longues vidéos ; meta « 23 leçons, 4 h 37 »
- [x] Clés tele-v01 à tele-v23 : aucune donnée de production n'utilisait les anciennes clés (pas d'identifiant vidéo, pas de progression)
- [x] Sauvegarde `GeoExpert-Sauvegardes\2026-10-30-avant-titres-tele\` ; branche `titres-tele`
- [x] Test : 23 titres et durées vérifiés par l'API apprenant avec un apprenant Télédétection temporaire (supprimé ensuite)
- [x] **En ligne le 30/10/2026** : `espace-apprenant-api` → 7099147e (avant : a5038974) ; `geoexpert-admin` → fb841e4c (avant : e724425c) ; contrôles : faux code 401, page apprenant 200, admin renvoyé vers Access
- [ ] Reste à faire : mettre les 23 vidéos sur Bunny et rattacher leurs identifiants dans l'onglet « Contenu » de l'admin

## Finalisation pour la campagne (30/10/2026)

Priorité du formateur : modules 1 et 2 (QGIS, ArcGIS) et Télédétection. Webmapping, KoboToolbox et Projet final du Pack sont en pause.

- [x] Plateforme : arc2-v04 renommé ; qgis1-v10 masqué (`"hidden": true` dans le CATALOG ; son quiz reste en base mais n'est plus proposé, aucun résultat enregistré) ; QGIS 1 = « 15 leçons »
- [x] Sauvegarde `GeoExpert-Sauvegardes\2026-10-30-avant-finalisation\` ; test vérifié avec un apprenant temporaire (supprimé)
- [x] **En ligne le 30/10/2026** : `espace-apprenant-api` → 7047243d (avant : 7099147e) ; `geoexpert-admin` → 0e7276df (avant : fb841e4c) ; contrôles : faux code 401, page apprenant 200, admin renvoyé vers Access
- [x] ~~Joindre les 6 cours PDF à la leçon « Introduction »~~ : **remplacé** par la rubrique « Mes ressources » (voir plus bas), les cours y sont mis en place à la mise en ligne
- ⚠️ Joindre un fichier enregistre la liste des leçons de la formation dans la table `content`, qui remplace ensuite le CATALOG du code pour cette formation : après cela, les titres de ces formations se changent dans l'onglet Contenu, plus dans `worker.js`
- [ ] Mettre les 23 vidéos Télédétection sur Bunny et coller leurs identifiants dans l'onglet Contenu

## Tableau « Résultats des quiz » dans l'admin (demande du 31/10/2026)

- [x] Onglet « ❓ Quiz » : nouvelle carte « 📊 Résultats des quiz » en haut (quiz faits, apprenants qui ont répondu, moyenne générale ;
  tableau par leçon, les moins réussies en premier ; 20 dernières réponses avec bouton vers la fiche). Sur téléphone, les lignes deviennent des fiches.
  Fiche apprenant : « Quiz : X / Y » à côté de chaque leçon + « Quiz faits : N · moyenne M % » par formation.
  - serveur : `/admin/quizzes` renvoie aussi `results` (500 dernières réponses) ; `/admin/student` ajoute `quiz` à chaque leçon. Espace apprenant non touché.
- [x] **Mis en ligne directement le 31/10/2026, sans passer par la plateforme de test (choix de l'administrateur)**
  - sauvegarde : `GeoExpert-Sauvegardes\2026-10-31-avant-resultats-quiz\` ; étiquette `sauvegarde-avant-resultats-quiz` ; branche `resultats-quiz`
  - tests locaux : `GeoExpert-Outils\test-resultats-quiz.mjs` 11/11 ; non-régression quiz 9/9, tableau de bord 13/13, contenu 18/18, purge 15/15
  - ⚠️ `test-fiche` (« Awa essai jour 5 ») et `test-actions` échouent aussi SANS ce changement : données de test périmées (l'essai d'Awa est fini) → à rafraîchir
  - `geoexpert-admin` → 2b141a29 (avant : 0e7276df) ; Worker apprenant pas redéployé (ses routes ne changent pas)

## Mes ressources, livret et guide adaptés, charte de l'apprenant (demande du 31/10/2026)

Détails : `RAPPORT-RESSOURCES-CHARTE.md` (tests, captures) · `MISE-EN-LIGNE-RESSOURCES-CHARTE.md` (étapes, retour en arrière) · `GUIDE-ADMIN.md` §7 quinquies et §7 sexies.

- [x] Sauvegarde `GeoExpert-Sauvegardes\2026-10-31-avant-ressources-charte\` (KV + D1 prod + code + dossier `ressources`) ; étiquette `sauvegarde-avant-ressources-charte` ; branche `ressources-charte`
- [x] Inventaire `ressources/` validé : 6 cours terminés publiés ; Webmapping, KoboToolbox et Projet final (Pack complet seulement) **retenus** tant qu'ils sont en pause
- [x] Charte comparée aux CGV ; texte corrigé et validé (première connexion, prestataires, « sans remboursement ») → `worker/charte.js`, version **1.0**
- [x] **Partie 1 — Mes ressources** (validée) : entrée sous « Mes notes » + page de cartes ; règles `immediat` / `j8` (fin d'essai, tout de suite pour les anciens codes) ;
  `pour` = formation ou `pack-complet` ; tables D1 `ressources`, `chartes` ; fichiers dans R2 (`ressources/<id>/…`, bucket privé)
  - blocage dans le Worker : `/api/ressource` → lien `/r/<id>/<exp>/<code chiffré AES-GCM>/<signature>` (30 min, `DL_SECRET`), revérifié au téléchargement
  - nom sur les PDF sans pdf-lib dans le Worker (10 ms de calcul) : le PDF est **préparé** à l'envoi (pdf-lib dans le navigateur de l'admin,
    script `prep-pdf` de `admin.html`) avec une zone vide de 900 octets en bas de chaque page ; le Worker y écrit le texte (Helvetica, centré)
  - HTML : `%%RESERVE%%` (texte) et `%%RESERVE_CSS%%` (pied de chaque page imprimée, `@page @bottom-center`)
  - charte : fenêtre à la 1re connexion / nouvelle version ; `/api/charte-accept` ; `/api/play`, `/api/file`, `/api/quiz*`, `/api/ressource` refusés sans acceptation ;
    suit le code remplacé, effacée par la purge ; fiche admin « Charte acceptée le … » ; onglet admin **📂 Ressources** (+ carte « Charte »)
  - outils : `ressources-initiales.mjs local|test|prod`, `ressources-html.mjs`, `test-ressources.mjs api|admin|enligne|documents`, `verif-prod-ressources.mjs`
- [x] **Partie 2 — livret et guide** (validée) : `ressources/livret-accueil-video.html` (réécrit pour la vidéo) et `ressources/guide-cartographie-video.html`
  (7e erreur, noms des formations vidéo, étiquette de couverture, nom de l'apprenant) ; Montserrat + Inter ; couverture en image (dégradés mal rendus en PDF) ;
  **logo du site** (`ressources/logo.png` = logo d'une autre société) ; versions prêtes : `ressources/prets/`
- [x] **Partie 3 — charte** (validée) : page `charte-apprenant.html` (fabriquée par `GeoExpert-Outils\charte-page.mjs` depuis `worker/charte.js`) ;
  ligne « En vous inscrivant, vous acceptez… » sous les 11 boutons « Je m'inscris » ; politique de confidentialité (§2.3, §3, §4, 31/10/2026) ; `sitemap.xml`
- [x] Tests : 61/61 + 12/12 + 8/8 + 20/20 + 14/14 ; non-régression OK (sauf `test-relances` « Code reçu aujourd'hui », déjà connu) ;
  preuve pixel 50/50 (page en ligne) et 34/34 (vidéos publicitaires) → `geoexpert-captures\preuve-existant-ressources-charte\`
- [x] Workers de test déployés (`espace-apprenant-api-test` 4370ea6b) ; ressources installées dans `geoexpert-test` / `geoexpert-fichiers-test`
- [x] **Mise en ligne — EN LIGNE le 31/10/2026** (accord de l'administrateur donné)
  - sauvegarde : `GeoExpert-Sauvegardes\2026-10-31-avant-mise-en-ligne-ressources\` ; tables `ressources`, `chartes` ajoutées dans `geoexpert-prod`
  - 12 ressources installées (`ressources-initiales.mjs prod`) ; Webmapping, KoboToolbox, Projet final retenus
  - site publié d'abord : `main` = 6216699 (fusion de `ressources-charte`) ; puis `geoexpert-admin` → ebbdc3a5 (avant : 2b141a29),
    `espace-apprenant-api` → 239fbeb4 (avant : 7047243d)
  - vérifié : `verif-prod-ressources.mjs` 14/14 (codes temporaires supprimés) ; faux webhook 401 ; « Vérifier un certificat » OK ;
    admin renvoyé vers Access ; production revenue à 3 clés KV, 0 acceptation de charte
  - retour en arrière : `wrangler rollback 7047243d` / `2b141a29` (voir `MISE-EN-LIGNE-RESSOURCES-CHARTE.md`)
- [ ] 👤 Essai de l'administrateur avec son code « test 1 » : accepter la charte, ouvrir « Mes ressources »
- ⚠️ `ressources/` est maintenant dans `.gitignore` (dépôt public)

## Rendez-vous live, Communauté, vitesse de lecture (demande du 31/10/2026, « phase A »)

Mise en ligne et retour en arrière : `MISE-EN-LIGNE-LIVE-COMMUNAUTE.md` · guide : `GUIDE-ADMIN.md` §7 septies.

- [x] Sauvegarde `GeoExpert-Sauvegardes\2026-10-31-avant-live-communaute\` (KV + D1 prod + code) ; étiquette `sauvegarde-avant-live-communaute` ; branche `live-communaute`
- [x] **Rendez-vous live** : table `lives` ; onglet admin « 🎥 Lives & communauté » (programmer, modifier, annuler/rétablir, replay Bunny ou lien) ;
  entrée « Rendez-vous live » + bande « Prochain live » sous le message du jour (live dans les 7 jours) ; fichier .ics fait sur le téléphone (sans lien Meet, rappel 30 min)
  - `/api/login` → `lives` (jamais le lien Meet) ; `/api/live-link` : apprenant concerné (essai compris), charte acceptée, de 30 min avant à la fin ; `/api/live-replay` (Bunny signé + filigrane)
  - replays aussi dans « Mes ressources »
- [x] **Communauté** : table `reglages` (`communaute`) ; entrée visible seulement quand le lien est saisi ; lien donné par `/api/communaute` (connecté + charte) ; règles + avertissement sur le numéro
- [x] **Vitesse de lecture** 0,75x à 2x (`geo:vitesse` sur l'appareil), commandes « player.js » du lecteur Bunny (`setPlaybackRate`, réappliquée à chaque lecture) ; si le lecteur ne répond pas : message vers la roue ⚙ ; bouton « Reprendre » inchangé
  - ⚠️ testé avec un lecteur simulé : à vérifier sur une vraie vidéo Bunny en production (étape 7 de la mise en ligne)
- [x] Tests : `test-live.mjs` 64/64, `test-live-admin.mjs` 26/26 (ajoutés à `tous-les-tests.mjs`) ; preuve pixel `comparer-elements.mjs … cacher live` 54/54 + `cacher` 34/34 → `geoexpert-captures\preuve-existant-live-communaute\`
- [x] Workers de test déployés : `espace-apprenant-api-test` 9f194327, `geoexpert-admin-test` f7683f98 ; tables dans `geoexpert-test`
- [ ] 👤 Ajouter les phrases proposées à la charte (nouvelle version) et à la politique de confidentialité
- [x] **Mise en ligne — EN LIGNE le 31/10/2026** (accord de l'administrateur donné)
  - sauvegarde : `GeoExpert-Sauvegardes\2026-10-31-avant-mise-en-ligne-live\` ; tables `lives`, `reglages` ajoutées dans `geoexpert-prod`
  - site publié : `main` = 7833b8a ; `geoexpert-admin` → b669dc8d (avant : ebbdc3a5) ; `espace-apprenant-api` → 1315f264 (avant : 239fbeb4)
  - vérifié : `GeoExpert-Outils\verif-prod-live.mjs` 10/10 (code et live temporaires supprimés, production revenue à 3 clés KV, 0 live) ;
    faux code 401, faux webhook 401, « Vérifier un certificat » OK, admin renvoyé vers Access
- [ ] 👤 Coller le lien de la Communauté WhatsApp (onglet 🎥) ; essayer la vitesse sur une vraie vidéo Bunny avec « test 1 »

## Phase B : partage d'attestation, portfolio, parrainage, avis publiés (demande du 31/10/2026)

Règles permanentes : `REGLES-PLATEFORME.md`. Mise en ligne et retour en arrière : `MISE-EN-LIGNE-PHASE-B.md` · guide : `GUIDE-ADMIN.md` §7 octies.

- Existant vérifié avant de coder : attestation PDF + lien + page « Vérifier un certificat » (phase 3) **déjà là** ; avis (étoiles, texte,
  accord, tri admin) **déjà là** mais jamais affiché sur le site ; portfolio et parrainage **absents**.
- [x] Sauvegarde `GeoExpert-Sauvegardes\2026-10-31-avant-phase-b\` (KV + D1 prod + code) ; étiquette `sauvegarde-avant-phase-b` ; branche `phase-b`
- [x] **Attestation partageable** : sous chaque attestation, LinkedIn / Facebook / WhatsApp / Copier le lien (ajout sous les boutons existants) ;
  lien partagé = page du Worker `/a/ATT-…` (Open Graph : nom, formation, date ; `noindex` ; renvoi vers « Vérifier un certificat ») ;
  Open Graph général ajouté à `verifier-certificat.html`. Aucune liste publique.
- [x] **Mon portfolio** : entrée « Mon portfolio » ; JPG/PNG/PDF ≤ 5 Mo, type vérifié par le contenu dans le Worker ; grosses photos réduites
  sur le téléphone, miniature 480 px ; 20 cartes max. ; R2 privé `portfolio/<id>/…` ; envoi et lecture par liens signés (`DL_SECRET`) ;
  onglet admin 🗺️ (voir, commenter, valider, à revoir, supprimer) ; publiée si **validée ET autorisée** → `realisations-apprenants.html`
  (lien depuis la page des formations vidéo, `sitemap.xml`) ; retrait à tout moment (accord ou suppression)
- [x] **Parrainage** : code de 6 caractères + lien `?parrain=CODE` + message WhatsApp prérempli ; DigitalPaye ne transmet pas le code
  (webhook minimal) → saisie pendant les **7 premiers jours** (carte en bas du tableau de bord, code déjà rempli si arrivé par le lien) ;
  refus : propre code, ancien code, même nom, même WhatsApp, parrainage croisé, parrain inscrit après ; récompense réglable
  (`reglages.parrainage`, départ : Google Earth, sinon +1 mois d'assistance = `rec.assistMois`) ; « Accorder » seulement après les 7 jours
  d'essai et si l'accès du filleul est actif (désactivé = remboursé → refus) ; onglet admin 🤝 ; page apprenant « Mes parrainages »
- [x] **Avis** : champ profession + nouvelle case d'accord (prénom, initiale, profession ; table `avis_info`) ; admin « Publier sur le site » ;
  affichage sous les témoignages de la page des formations vidéo, **texte jamais modifié** ; retrait par l'apprenant dans « Mon portfolio »
- [x] Suppression des données et remplacement de code : portfolio (+ fichiers R2), parrainage, avis_info suivis
- [x] Politique de confidentialité (§2.3, §3, §4) ; `_config.yml` : documents internes non publiés
- [x] Tests : `GeoExpert-Outils\test-phase-b.mjs api` **116/116** (serveur + pages dans Edge, téléphone et ordinateur) ;
  `test-phase-b.mjs admin` **13/13** (écrans admin) ; non-régression : attestations 16/16 + 16/16, purge 15/15, actions 16/16,
  ressources 61/61, lives 64/64, tableau de bord 13/13 (`test-attestations.mjs` mis à jour : bouton renommé « Publier sur le site ») ; ajoutés à `tous-les-tests.mjs` ; captures `geoexpert-captures\apres-phase-b\`
- [x] Workers de test déployés : `espace-apprenant-api-test` bbb37561, `geoexpert-admin-test` 6cffb48e ; tables dans `geoexpert-test`
- [x] Preuve pixel `comparer-elements.mjs … cacher phase-b` : **58/58** blocs identiques à la page en ligne ; vs page des vidéos publicitaires
  33/34 à chaque passage, le bloc différent étant la photo de fond du diaporama de connexion (ordinateur au 1er passage, téléphone au 2e :
  moment de capture, code de connexion non modifié) → `geoexpert-captures\preuve-existant-phase-b\` ; avant/après téléphone :
  `geoexpert-capturespres-phase-b	ableau-de-bord-telephone-avant-apres.png` (seul ajout visible : carte « Vous avez été parrainé ? » en bas)
- [x] **Mise en ligne — EN LIGNE le 31/10/2026** (accord de l'administrateur donné)
  - sauvegarde : `GeoExpert-Sauvegardes\2026-10-31-avant-mise-en-ligne-phase-b\` ; tables `avis_info`, `portfolio`, `parrains`, `filleuls` ajoutées dans `geoexpert-prod`
  - site publié d'abord : `main` = 3f7aec0 (fusion de `phase-b`) ; puis `geoexpert-admin` → 228e930d (avant : b669dc8d),
    `espace-apprenant-api` → 33abc68e (avant : 1315f264)
  - vérifié : `GeoExpert-Outils\verif-prod-phase-b.mjs` 8/8 (code temporaire, carte envoyée dans R2 puis effacée, production revenue à 3 clés KV) ;
    faux code 401, faux webhook 401, envoi falsifié 403, « Vérifier un certificat » OK, admin renvoyé vers Access, pages du site 200, document interne non publié
  - retour en arrière : `wrangler rollback 1315f264` / `b669dc8d` + `git revert` de la fusion (voir `MISE-EN-LIGNE-PHASE-B.md`)
- [ ] 👤 Essai de l'administrateur avec « test 1 » : déposer une carte, la valider (onglet 🗺️), voir « Réalisations des apprenants », retirer l'accord, supprimer la carte ; ouvrir « Mes parrainages »
- ⚠️ Constaté au passage, non corrigé : les 13 pages du site annoncent `images/og-image.jpg`, qui n'existe pas (aperçus des liens sans image)

## Phase C : Aide (FAQ) et « Et après ? » (demande du 31/10/2026)

- Existant vérifié : aucune page « Aide » dans l'espace apprenant (seule la FAQ publique `faq.html`) ; aucune recommandation → créées.
- [x] **Aide** (colonne de gauche) : questions en accordéon, recherche (sans accents), bouton WhatsApp prérempli (nom, formation, page). 7 questions de départ (QGIS, licence ArcMap donnée par le formateur, vidéo, code perdu, essai 7 jours, attestation, 48 h ouvrables). Route `/api/aide`.
- [x] **« Et après ? »** : carte en fin de formation (toutes les leçons cochées), 1 à 2 propositions calculées par le Worker (`apres` dans `/api/login`), vrai prix, lien d'achat existant, jamais un produit déjà possédé. Départ : QGIS M1 → M2, ArcGIS M1 → M2, M2 → Télédétection / Webmapping, formation seule → packs.
- [x] Admin : onglet **❔ Aide & « Et après ? »** (ajouter, modifier, monter/descendre, supprimer, remettre le contenu de départ ; 2 propositions par formation ; offre spéciale facultative = prix plus bas + nouveau lien DigitalPaye). Réglages `faq` et `apres` dans la table `reglages` (aucune nouvelle table).
- [x] Tests : `test-phase-c.mjs` api 49/49, admin 17/17 ; suite complète OK ; preuve pixel 58/58 (page en ligne) et 34/34 (page d'origine) ; capture `geoexpert-captures/apres-phase-c/avant-apres-telephone.png` (tableau de bord identique).
- [x] Tests réparés au passage : `test-paiements` (17 onglets aujourd'hui, le test en attendait 14) ; `test-relances` (fermeture de fiche trop tôt). Reste 1 échec ancien sans lien : « Code reçu aujourd'hui » (codes de test « Test Journal » trop vieux).
- [x] Publiés avec la phase C (décision de l'administrateur) : lives sur **Microsoft Teams** (Google Meet toujours accepté), **charte 1.1** (chaque apprenant la réaccepte une fois), 1 paragraphe en plus dans la politique de confidentialité (§2.3, WhatsApp et Teams).
- Sauvegardes : `GeoExpert-Sauvegardes\2026-10-31-avant-phase-c\` et `GeoExpert-Sauvegardes\2026-10-31-avant-mise-en-ligne-phase-c\` (production juste avant), étiquette `sauvegarde-avant-phase-c`. Mise en ligne / retour : `MISE-EN-LIGNE-PHASE-C.md`.
- [x] **Mise en ligne le 31/10/2026** (accord de l'administrateur) : `espace-apprenant-api` = **5682afa6** (avant 33abc68e) · `geoexpert-admin` = **475ca8c3** (avant 228e930d) · site : fusion de `phase-c` dans `main`.
- [ ] 👤 Essai de l'administrateur avec « test 1 » : accepter la charte 1.1, ouvrir « Aide », chercher « code », toucher WhatsApp ; dans l'admin, onglet ❔, relire les 7 questions.

## Quiz QGIS chapitre 2 + bouton « Importer des quiz » (demande du 02/11/2026)

- [x] 12 quiz (leçons 2 à 13, 36 questions) importés ; les 12 titres du fichier correspondent au catalogue ; leçon 1 sans quiz ; le fichier `quiz-qgis-chapitre2.json` reste hors du dépôt public (ses réponses ne doivent pas être publiées)
- [x] Admin, onglet ❓ Quiz : carte « Importer des quiz (fichier JSON) » (vérification puis import ; remplacement seulement si la case est cochée) · route `/admin/quiz-import` · tests : `test-import-quiz.mjs` 16/16, non-régression quiz 9/9 et résultats 11/11
- [x] **En ligne le 02/11/2026** (accord de l'administrateur) : sauvegarde `GeoExpert-Sauvegardes\2026-11-02-avant-quiz-chapitre2\`, `geoexpert-admin` → 800eaffc ; production : 12 quiz `qgis2` (auteur « import quiz chapitre 2 »), QGIS 1 inchangé (18) ; code dans `main` (2589c2d)
- retour en arrière : `wrangler rollback` du Worker admin ; quiz : `DELETE FROM quizzes WHERE who = 'import quiz chapitre 2'`
- [x] Réponses du chapitre 2 mélangées (12 / 12 / 12, `GeoExpert-Outils\melanger-quiz.mjs`) et mises à jour en test et en production (seulement les quiz « import quiz chapitre 2 »)
- [x] `quiz/quiz-qgis-chapitre1.json` retiré du dépôt public ; dossier `quiz/` ignoré par git et non publié ; copies des fichiers de quiz : `GeoExpert-Sauvegardes\quiz\` (le fichier reste lisible dans l'historique git public)
- (ancien constat) `quiz/quiz-qgis-chapitre1.json` était dans le dépôt public (réponses lisibles) : à retirer ; réponses du chapitre 2 : 17 / 36 sur la 3e option

## Exercices pratiques : données nécessaires + validation par le formateur (demande du 03/11/2026)

Demande : sous chaque exercice, les consignes (PDF) **et** les données nécessaires ; l'exercice suivant ne s'ouvre
qu'après validation du formateur. Choix de l'administrateur : envoi du travail **par WhatsApp** ; refus = « À reprendre »
**avec un commentaire** visible par l'apprenant.

- [x] Données : `arc1-e1-d` = petit fichier (KV, 10 Mo, `/admin/file`) ou gros fichier R2 (`cfg.exd[exercice] = { r2, size }`, `/admin/ex-donnees`) ; téléchargement par `/api/file` (KV) ou lien signé `/dl/<k>-d/…` (R2)
- [x] Table D1 `ex_suivi` (code, k, statut envoye / valide / a_reprendre, commentaire, t, tv, who) ; `exercises` = exercices **validés** (compteurs, badges, fiche) ; la case « J'ai fait l'exercice » est retirée et `body.ex` de `/api/progress` ignoré
- [x] Déblocage : exercice N fermé tant que N−1 n'est pas « valide » (connexion : `attente`, `/api/file` et `/api/ex-envoi` → 403) ; essai inchangé (exercices fermés jusqu'à la fin de l'essai)
- [x] Reprise : `schema.sql` recopie les exercices déjà cochés en « valide » (`who = 'reprise'`) → personne n'est bloqué
- [x] Page apprenant (onglet Exercices) : « Après validation de l'exercice N » (bouton désactivé), ligne « 📁 Données nécessaires (taille) », bouton vert « Envoyer mon exercice au formateur » (WhatsApp + `/api/ex-envoi`), statuts « Envoyé le … : en attente », « À reprendre : … », « Exercice validé par le formateur le … » ; badge « Premier exercice fait » = 1er exercice validé
- [x] Admin : onglet **✅ Exercices à valider** (compteur, filtres, Valider / À reprendre + commentaire, 💬 WhatsApp préparé, journal) ; onglet 📄 Fichiers : ligne « Données nécessaires » (envoi 10 Mo, choix R2, Retirer) ; nom du fichier de consignes gardé (un ZIP n'est plus téléchargé en « .pdf ») ; fiche : « Exercices validés : X / Y » ; les « dossiers » vides de R2 (`lecons/`) ne sont plus proposés
- [x] Tests : `GeoExpert-Outils\test-exercices.mjs` (`api` : serveur + page dans Edge, ordinateur et téléphone ; `admin` : onglets) · captures : `geoexpert-captures\exercices-validation\`
- [x] Résultats (03/11/2026) : `api` 72/72, `admin` 16/16, preuve pixel 20/20 (`exercices-validation\preuve-pixel\`, page d'avant = git HEAD, même serveur et mêmes données) : notes, aide, onglet Exercices sans exercice pratique (Télédétection) **identiques** ; tableau de bord : seulement la ligne du badge « Premier exercice fait » (nouveau texte, même hauteur) ; onglet Exercices QGIS : le changement demandé
- [x] Worker de TEST : `schema.sql` appliqué à `geoexpert-test`, `espace-apprenant-api-test` → c9254d26, `geoexpert-admin-test` → 8f283ba6 ; `verif-test-exercices.mjs` 6/6 (code temporaire supprimé)
- [x] **En ligne le 03/11/2026** (accord de l'administrateur) : sauvegarde `GeoExpert-Sauvegardes\2026-11-03-avant-exercices-valides\` (KV, D1, page et code d'avant, `versions-avant.txt`) ; `schema.sql` appliqué à `geoexpert-prod` (aucun exercice coché avant : rien à reprendre) ; `espace-apprenant-api` → fb584ba2 (avant df788391), `geoexpert-admin` → 87e331c9 (avant 800eaffc) ; page dans `main` (0585783) ; `verif-test-exercices.mjs prod` 6/6 (code temporaire et lignes supprimés), `/admin/exercices` sans Access → 302
- retour en arrière : `wrangler rollback` des deux Workers (versions ci-dessus) + `espace-apprenant.html` de la sauvegarde ; la table `ex_suivi` peut rester (sans effet sur l'ancien code)

## Données du cours, quiz proposé en fin de leçon, leçons de préparation (demande du 03/11/2026)

- [x] Onglet **« Données du cours »** (entre « Mes notes » et « Exercices », seulement si la leçon a des fichiers) ; « Exercices » = exercices pratiques seulement ; onglets passent à la ligne si besoin (téléphone)
- [x] Quiz proposé à la fin d'une leçon (« Terminer et continuer », « Marquer comme terminée », « Terminer le module ») : fenêtre « Faire le quiz / Plus tard », une fois par leçon (`P.qp`, sur l'appareil), pas si déjà fait (`quizFaits` renvoyé à la connexion)
- [x] Exercices : « Préparez-le avec les leçons : X à Y (n sur N terminées) » + lien vers la prochaine leçon (indication, sans blocage) ; Admin, onglet 📄 Fichiers : « 📚 Leçons à suivre avant » (de / à) → `cfg.exl`, route `/admin/ex-lecons`
- [x] Tests : `test-exercices.mjs` api 96/96, admin 18/18, pixels 20/20 (écrans sans ces nouveautés identiques)
- [x] **En ligne le 03/11/2026** (accord de l'administrateur, « mets en ligne directement ») : sauvegarde `GeoExpert-Sauvegardes\2026-11-03-avant-donnees-cours-quiz\` (23 clés KV, D1, page) ; `espace-apprenant-api` → 76298f9d (avant fb584ba2), `geoexpert-admin` → 3494e2f9 (avant 87e331c9) ; page dans `main` (e2304f1) ; `verif-test-exercices.mjs prod` 7/7
- [x] (04/11/2026) `test-progres.mjs` et `test-prod-phase2.mjs` adaptés : envoi de l'exercice au formateur au lieu de l'ancienne case ; `test-progres.mjs` 14/14 (test en ligne) et admin 3/3 ; `test-prod-phase2.mjs` non relancé (il écrit en production)

## Environnement de test et sauvegardes (où se trouve quoi)

- **Branche de travail :** `phase-1` (le site en ligne = branche `main`, non touchée).
- **Worker de test :** `espace-apprenant-api-test` → https://espace-apprenant-api-test.geographe07.workers.dev
  - configuration : `worker/wrangler-test.toml` · KV de test `ACCESS_GEOEXPERT_TEST` · base D1 `geoexpert-test`
  - accepte seulement les pages servies en local (http://localhost:5501).
- **Worker des apprenants (production) :** `espace-apprenant-api`, KV `ACCESS_GEOEXPERT` — non touché.
- **Outils (hors du site) :** `C:\Users\HP\Documents\GeoExpert-Outils\`
  - `serveur-test.mjs` : sert le site en local en le branchant sur le Worker de test (aucun fichier modifié)
  - `captures.mjs` : captures connexion + tableau de bord (ordinateur / téléphone, clair / sombre)
  - **Worker local** (le Worker admin de test exige maintenant Access, donc les tests automatiques admin tournent en local) :
    `node tests-locaux.mjs test-dashboard.mjs` → copie les données de test, démarre `wrangler dev` (config `worker/wrangler-local.toml`,
    mode admin sans Access, uniquement sur 127.0.0.1), lance le test, arrête tout. Outils : `local.mjs`.
  - Autres tests en ligne : `test-synchro.mjs`, `test-compat.mjs`, `test-admin.mjs acces`
  - `codes-apprenants-TEST.txt`, `mot-de-passe-admin-TEST.txt` : valeurs de test uniquement
- **Sauvegarde avant phase 1 :** `C:\Users\HP\Documents\GeoExpert-Sauvegardes\2026-10-24-avant-phase-1\`
  (code en zip + données KV : `cfg`, `f_arc1-e1`, `s_DM6JMZDCVCBU`) · étiquette git `sauvegarde-avant-phase-1`.

## Points à suivre

- **Charte** : changer son texte = `worker/charte.js` + nouveau numéro de `version` (tous les apprenants la réacceptent) + `node charte-page.mjs`.
- **Le dépôt GitHub est public** : l'adresse « cachée » de l'ancienne page admin y est visible par tous, et la version
  actuelle n'a pas de limite de tentatives. → Mettre en ligne la partie sécurité dès qu'Access est validé.
  Tout ce qui est poussé sur `main` est public (aucun secret dans les fichiers : mots de passe et clés restent dans Cloudflare).
- **Déploiement :** le Worker utilise maintenant `admin.html` (importé) → toujours déployer avec wrangler, plus par copier-coller
  dans le tableau de bord Cloudflare.

- **Exercice 2 ArcGIS (arc1-e2)** : marqué « En ligne » dans l'admin, mais le fichier est absent du stockage. À renvoyer depuis l'onglet Fichiers.
- Clé Bunny de test (`BUNNY_TOKEN_KEY`) à installer par l'administrateur pour lire les vidéos en test.
- **Conservation des données** : la politique annonce une suppression 12 mois après la fin de l'accès. Il n'y a pas encore
  de suppression automatique → ajouter en phase 2 un bouton « Supprimer les données de cet apprenant » (+ liste des accès finis depuis 12 mois).
- La branche `phase-1` est aussi sur GitHub (dépôt public) : aucun secret dedans, seulement du code et des identifiants non secrets.

- Durées du chapitre 2 d'ArcGIS identiques au chapitre 1 (à corriger quand la gestion du contenu existe).
- Politique de confidentialité (à rédiger en fin de phase 1) : sauvegarde de la progression et des notes sur le serveur,
  notes de suivi de l'administrateur, numéro WhatsApp (relances), journal (dont adresse IP en cas de mot de passe faux),
  durées de conservation.

## Journal des sessions

### 24 octobre 2026 — Session 1
- Analyse de l'existant, comparaison avec les grandes plateformes, plan validé.
- Début de la phase 1 : sauvegarde du code et des données, Worker + KV + D1 de test créés, copie des données
  + 3 apprenants de test (essai neuf, accès complet, essai au jour 5), captures « avant » prises.
- Progression et notes sur le serveur : fait et testé sur l'environnement de test.
- **Mise en ligne prévue en fin de phase 1** (ordre : créer la base D1 de production + tables, la relier au Worker
  `espace-apprenant-api` sous le nom `DB`, déployer le Worker, puis publier la page).
- Sécurité admin et journal : faits et testés en test (Worker admin séparé `geoexpert-admin-test`).
  Ancienne page `admin-b7x…html` gardée jusqu'à la mise en ligne, puis remplacée par un renvoi vers la nouvelle adresse.
- Access validé par l'administrateur (connexion réelle). Tableau de bord admin fait et testé.
- Fiche apprenant + notes privées : faites et testées.
- Actions en un clic : faites et testées.
- Relances WhatsApp + suivi de l'essai : faits et testés.
- Côté apprenant (message du jour + carte « Essai et assistance ») : fait, testé, preuve pixel faite.
- Export CSV, nettoyage, politique de confidentialité, config de production, livrables : faits.
- Mise en ligne lancée : étapes 1 à 3 faites ; Worker apprenant de production et site non touchés (vérifié).
  Petite amélioration : l'admin vérifie la connexion e-mail AVANT tout le reste (ne révèle rien sans connexion).
- Mise en ligne terminée (étapes 1 à 10). Production vérifiée : 7/7.
- Phase 1 validée par l'administrateur. Retour en arrière toujours possible : voir `MISE-EN-LIGNE-PHASE-1.md`.

### 25 octobre 2026 — Session 2 (phase 2)
- Sauvegarde avant phase 2 : `GeoExpert-Sauvegardes\2026-10-25-avant-phase-2\` (KV + export D1 + code) ; étiquette
  `sauvegarde-avant-phase-2` ; branche `phase-2`.
- L'administrateur ajoutera les vidéos manquantes, le fichier d'exercice et le numéro WhatsApp **à la fin du codage**.
- Faits et testés : suppression des données d'un apprenant ; annonces ; objectif, série, badges ; « Mes notes » ; « J'ai fait l'exercice » ; mini-quiz ; économie de données.
- **Phase 2 en ligne le 25/10/2026** (production vérifiée 8/8), validée par l'administrateur.

### 25 octobre 2026 — Session 2 (suite) : phase 3
- Sauvegarde avant phase 3 : `GeoExpert-Sauvegardes\2026-10-25-avant-phase-3\` ; étiquette `sauvegarde-avant-phase-3` ; branche `phase-3`.
- Faits et testés : attestations + page « Vérifier un certificat », avis, gestion du contenu, fichiers par leçon.
- Preuve pixel phase 3 : `comparer-elements.mjs … cacher phase-3` (référence = fin de phase 2).
- **Phase 3 en ligne et validée le 25/10/2026. Les 3 phases du plan sont terminées.**
- Reste côté administrateur (après le codage) : vidéos Bunny manquantes, fichier de l'exercice 2 ArcGIS 1, numéros WhatsApp.
- Pour toute nouvelle demande : relire ce fichier, garder la règle n° 1 et la preuve pixel, sauvegarder avant de toucher à la production.
- Après le codage : l'administrateur ajoutera les vidéos manquantes, le fichier de l'exercice 2 ArcGIS 1 et les numéros WhatsApp.
- Preuve pixel de la phase 2 : comparer avec la page de `sauvegarde-avant-phase-2` (phase 1 comprise) en masquant les nouveautés de la phase 2.

### (Rappel) Démarrer une phase
1. Relire ce fichier en entier.
2. Avant de coder : nouvelle sauvegarde (code + données de production), nouvelle étiquette git, nouvelle branche `phase-2`.
3. Travailler sur l'environnement de test, avec la règle n° 1 (on ajoute, on ne change pas l'existant) et la preuve pixel
   (`comparer-elements.mjs … cacher`), puis captures avant / après.
4. Ordre conseillé : suppression des données d'un apprenant (engagement de la politique de confidentialité), annonces,
   objectif de la semaine + série + badges, « Mes notes », case « J'ai fait l'exercice », mini-quiz, économie de données.
5. En attente côté administrateur (non bloquant) : vidéos Bunny de Télédétection / Webmapping / KoboToolbox / Google Earth,
   fichier de l'exercice 2 d'ArcGIS chapitre 1, numéro WhatsApp de l'apprenant actuel.
  Ensuite : validation de la phase 1 par l'administrateur, puis phase 2.

### 25 octobre 2026 — Session 3 : paiements automatiques DigitalPaye
- Étape 1 (documentation) validée par l'administrateur ; le lien payé est transmis (`payment_link_token`).
- Sauvegarde, branche `paiements`, Worker + admin + tests (49/49), Worker de test déployé, documents.
- Test Sandbox réussi de bout en bout ; mode de secours ajouté (API parfois bloquée, webhook minimal).
- **Mise en ligne faite le 25/10/2026** : réception des paiements en service en production (test DigitalPaye livré, HTTP 200).
- Les 2 apprenants de production (« Abenan Joelle Yao » et « AKA JEAN EUDES TEST ») étaient des **tests de l'administrateur** :
  supprimés par lui le 25/10/2026 (bouton « Supprimer définitivement ses données »). Production vide d'apprenants (KV : `cfg`, `f:arc1-e1`).
  Il n'y a donc **pas d'apprenant actuel** dont il faudrait ajouter le numéro WhatsApp.
- **Corrigé et en ligne (25/10/2026)** : juste après une suppression, la liste KV pouvait encore montrer le code ~60 s et
  `listCodes()` le remettait dans l'index `codes`. Désormais la suppression note le code (seul, sans donnée) dans la table
  `codes_supprimes`, que `listCodes()` écarte. Test `test-purge.mjs` 15/15 (liste KV en retard simulée) ; non-régression 203/203.
  Sauvegarde `GeoExpert-Sauvegardes\2026-10-25-avant-correctif-index\` ; `geoexpert-admin` → a1f554e9 (avant : d9240891),
  `espace-apprenant-api` → fe27980e (avant : 0c9d319f).

## Paiement dans les navigateurs intégrés Facebook/Instagram/TikTok (demande du 02/11/2026)
- [x] `paiement-aide.js` (script partagé, ES5) : fenêtre d'aide dans la page si l'agent utilisateur est un navigateur intégré (FBAN/FBAV/FB_IAB/Instagram/musical_ly/TikTok/Bytedance/Snapchat/LinkedInApp/« ; wv) »). Chrome/Safari/Firefox : rien ne change.
- [x] `formations-video-geoexpert.html` : boutons d'achat réécrits en ES5 dans leur propre `<script>` (suivi sans blocage, InitiateCheckout une fois par clic) ; `index.html` : script ajouté (3 liens « Payer »).
- [x] Testé Playwright (FB, Instagram, TikTok avec window.open et pixel bloqués, iPhone, Chrome, Safari simulés). Copies avant : voir sauvegardes du jour.
- [ ] 👤 Essai réel depuis Facebook, Instagram et TikTok ; mise en ligne (3 fichiers : paiement-aide.js, formations-video-geoexpert.html, index.html). Retour arrière : remettre les 2 pages d'origine et supprimer paiement-aide.js.

## Corrections de l'audit du site (demande du 03/11/2026)
- [x] Lot 1 : `guwsyvzssOco` (Google Earth) ajouté à `LIENS` ; les 11 liens de la page de vente sont dans `LIENS`. Les 3 liens « Payer » du présentiel (index.html) n'y sont pas (hors demande).
- [x] Lot 2 : menus de 12 articles de blog, article renommé `formation-geomatique-cote-divoire.html` (ancienne adresse = redirection `noindex`), `<title>` de postgis, `og-image.jpg` + `og-image-formations-video.jpg` + `favicon.png`, sitemap, `noindex` sur pub-video/motion-design, `audit/` exclu de `_config.yml`.
- [x] Lot 3 : textes de la page de vente (code envoyé sur WhatsApp, ligne DigitalPaye avant les 11 boutons, modale morte supprimée), « 7+ ans », « depuis 2016 », CGV §3.2 et FAQ (paiement en ligne), bouton « Découvrir la plateforme ». **Licence ArcGIS laissée telle quelle** (choix du formateur : ne pas la promouvoir, elle se règle en privé avec l'apprenant).
- [x] **En ligne le 03/11/2026** : `espace-apprenant-api` → df788391 (avant : d4c47913) ; site : `main` = dc30a69 (avant : 81230ce) ; sauvegarde `GeoExpert-Sauvegardes\2026-11-03-avant-corrections-audit\`. `audit/` non poussé (dépôt public).
- retour en arrière : `npx wrangler rollback d4c47913` (dans `worker/`, avec `-c wrangler-prod.toml`) ; site : `git revert dc30a69`.
- [ ] 👤 Tester un paiement Google Earth (doit arriver avec code créable) ; aperçus de liens WhatsApp / Facebook.

## Corrections de l'audit, suite (05/11/2026)
- [x] Page de vente : nombre de leçons affiché pour ArcGIS 1 et 2, QGIS 1 et 2, Télédétection (d'après le catalogue du Worker) ; Webmapping, KoboToolbox et Google Earth sans chiffre tant que leurs vidéos ne sont pas en ligne. `ressources.html` : le bouton mène à la page e-learning.
- Laissés tels quels : « Bientôt disponible » de `tarifs.html` (avec « Me prévenir »), licence ArcGIS (choix du formateur), liste d'attente présentiel de l'accueil.
- Branche `corrections-audit`, étiquette `sauvegarde-avant-corrections-audit` ; **pas encore publié** (accord de l'administrateur à demander).

## Progression guidée des leçons (demande du 07/11/2026) — **EN LIGNE le 07/11/2026** (l'administrateur a demandé la mise en ligne immédiate, avant le 09/11)

Détails, règles, étapes et retour en arrière : `MISE-EN-LIGNE-PROGRESSION.md` · guide : `GUIDE-ADMIN.md` §7 decies. Branche `progression-lecons`, étiquette `sauvegarde-avant-progression`.

- [x] Décision de l'administrateur : « terminée » = **vidéo vue à 90 %** (cases de 5 s envoyées par la page à `/api/watch`, plausibilité vérifiée par le Worker) ; les boutons « Terminer » restent mais n'ont d'effet qu'à 90 %
- [x] Verrou dans le Worker (`/api/play`, `/api/quiz*`, `/api/file` de leçon), `/api/sync` n'accepte plus une leçon non regardée ; tables D1 `watch` et `deblocages` (`schema.sql`)
- [x] Page : cadenas + texte grisé, fenêtre « Vous devez terminer … » (Aller à la Leçon X / WhatsApp), « Bravo, la Leçon Y est débloquée. »
- [x] Administration : fiche → « Progression guidée : débloquer à la main » (leçon ou cours) ; 🔒 / 🔓 / « vue à X % »
- [x] Anciens apprenants : fenêtre de reprise de 15 min à la 1re connexion (rien perdu) ; leçon avancée terminée → tout ce qui précède ouvert
- [x] Interrupteur de secours : `PROG_GUIDEE = "non"` dans la configuration du Worker
- [x] Tests : `test-progression.mjs` api 38/38, page 30/30, admin 6/6
- [x] **Mise en ligne 07/11/2026** : sauvegarde `GeoExpert-Sauvegardes6-11-07-avant-progression\` ; tables `watch`, `deblocages` en production ; `main` = c4f41c2 ; `espace-apprenant-api` → 27dfaac1 (avant 76298f9d), `geoexpert-admin` → f7a7a3ce (avant 3494e2f9) ; `verif-prod-progression.mjs` 7/7 (code temporaire supprimé)
- [ ] 👤 ⚠️ vérifier avec « test 1 » sur une **vraie vidéo Bunny** que les événements `timeupdate` arrivent (non testé : lecteur simulé)
- [x] **08/11/2026 — suivi vidéo validé sur la vraie vidéo Bunny** (93 %, leçon terminée) : la page était en `<meta name="referrer" content="no-referrer">`, ce qui coupait player.js ; correctif = `referrerpolicy="origin"` sur les iframes vidéo uniquement. La bibliothèque officielle `player-0.1.0.min.js` (assets.mediadelivery.net, SRI) est chargée avant le lecteur ; le suivi marche par `timeupdate`. Diagnostic : ajouter `?diag=1` à l'adresse de l'espace apprenant. Versions de la page : main = 2f855d9. Solution « notre propre lecteur hls.js » inutile.
- [ ] 👤 À vérifier : la vitesse de lecture (0,75x à 2x) devrait maintenant fonctionner (messages player.js reçus) ; avec 0.1.0, la commande setPlaybackRate part par `send`, comme dans notre code

## Gestion dynamique des formations, paiement automatique & « SIG appliqué à l'agriculture » (13/12/2026) — **prêt pour l'environnement de test**

- [x] **Base D1 (`worker/schema.sql`)** : ajout de la table `courses` et pré-enregistrement du cours « SIG appliqué à l'agriculture » (`sigagri`, 25 000 FCFA, statut `published`).
- [x] **Worker (`worker/worker.js`)** : catalogue fusionné dynamique (`loadCatalog`, `DYN_COURSES`, `DYN_PRODUCTS`, `DYN_PRIX`, `DYN_LIENS`, `DYN_LABELS`), routes admin CRUD (`/admin/courses`, `/admin/course-save`, `/admin/course-delete`, `/admin/course-image`), routes publiques (`/api/catalog-public`, `/api/checkout`, `/media/course/:key`), reconnaissance produit via `metadata.product` dans `/webhook/digitalpaye`.
- [x] **Admin (`worker/admin.html`)** : panneau « Formations et tarifs » (créer, modifier, publier/brouillon, image, supprimer si aucun inscrit) relié à l'éditeur de leçons et aux libellés dynamiques `state.labels`.
- [x] **Site public & espace apprenant** : synchronisation automatique de `formations-video-geoexpert.html` et `tarifs.html` via `/api/catalog-public`, bouton « Je m'inscris » relié à `/api/checkout` (paiement DigitalPaye au prix du cours sans créer de lien fixe), carte de secours pour `sigagri`, support checkout dans `espace-apprenant.html` (« Et après ? »).
- [x] **Interface sans emojis** : suppression des emojis sur l'administration, le site public et l'espace apprenant.
- [x] **Tests locaux** : syntaxe JS (`worker.js` + scripts HTML), migration SQLite + tests de bout en bout sur `schema.sql` et routes Worker (catalogue, checkout DigitalPaye simulé, CRUD cours, leçons `sigagri`, connexion apprenant, protection suppression).
- [x] **Évolutions complètes (13/12/2026)** :
  - **Admin** : suivi financier DigitalPaye (CA mois / 7 j / total + par formation), éditeur de packs dynamique (`packs`, `/admin/pack-save`, `/admin/pack-delete`), filtres statut/mois + export CSV comptable des paiements, modèle de message WhatsApp personnalisable (`/admin/wa-modele`), correction des derniers attributs HTML et vérification 0 emoji.
  - **Espace apprenant** : recherche rapide dans les leçons sur le tableau de bord, reprise vidéo automatique à la seconde près (`localStorage`) + téléchargement groupé « Tout télécharger » dans Données du cours, carte « Mes compétences acquises ».
  - **Site public** : page modèle dynamique `formation.html?cours=<key>`, synchronisation dynamique des packs sur `formations-video-geoexpert.html` et `tarifs.html`, diagnostic d'orientation en 3 questions, tunnel de pré-paiement léger (nom + WhatsApp → `checkout_intents` → pré-remplissage automatique du webhook DigitalPaye).
- [x] Déploiement sur l'environnement de test (`geoexpert-test`, `espace-apprenant-api-test` `6a1e8da0`, `geoexpert-admin-test` `d48a4b4c`) et ajout des tables `courses`, `packs`, `checkout_intents` + `sigagri`.
- [x] **En ligne en production (13/12/2026)** : étiquette de sauvegarde `sauvegarde-avant-catalogue-dynamique` (`911cfd4`), base `geoexpert-prod` mise à jour (45 requêtes, 33 tables), `geoexpert-admin` (`eee63e56`), `espace-apprenant-api` (`d9de2452`), site publié sur `main`.
- [ ] Ajout des leçons définitives de « SIG appliqué à l'agriculture ».

