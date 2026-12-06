# Audit du site geoexpertacademy.ci : 2 novembre 2026

Lecture seule, à partir des fichiers du dépôt (23 pages + 15 articles de blog, `worker/`, `PLAN-PLATEFORME.md`). Aucune navigation sur le site en ligne. `index.html`, `formations-video-geoexpert.html` et `paiement-aide.js` sont modifiés dans le dépôt le 02/11 mais **pas encore en ligne** (essai réel en attente) : l'audit décrit la version du dépôt.

## 1. Inventaire des pages

| Page | Rôle | État |
|---|---|---|
| `index.html` | Accueil, présentiel en vedette, bloc e-learning « Nouveau » en dessous | À jour (session novembre 2026, promo jusqu'au 30/12/2026). Le haut de page ne parle pas d'e-learning. Bouton « Découvrir l'espace apprenant » trompeur |
| `formations-video-geoexpert.html` | **Page de vente e-learning** (8 formations, 3 packs, 11 liens DigitalPaye) | À jour pour les prix. Textes périmés ou contradictoires (voir §3). Modale WhatsApp « instructions de paiement » = code mort |
| `tarifs.html` | Prix e-learning + présentiel | Prix cohérents. 5 lignes « Bientôt disponible » (formations spécialisées) |
| `services.html`, `contact.html`, `a-propos.html` | Services (devis par WhatsApp), contact (formulaire → WhatsApp), histoire | À jour. Chiffres incohérents (§4) |
| `realisations.html` | Portfolio de projets | À jour |
| `realisations-apprenants.html` | Cartes d'apprenants publiées | **Vide** (« seront bientôt présentées »), pourtant liée depuis la page de vente |
| `ressources.html` | Kit gratuit (formulaire systeme.io) | À jour. **Absente du sitemap**. Son bouton mène à l'accueil présentiel, pas à l'e-learning |
| `videos.html` | 3 vidéos de démonstration | À jour, mince |
| `blog.html` + 15 articles | SEO | **12 articles : 4 liens du menu cassés** ; 1 fichier mal nommé ; 1 sans `<title>` (§5) |
| `faq.html` | FAQ e-learning + présentiel | Partie e-learning à jour ; partie présentiel parle de paiement manuel |
| `cgv.html` | CGV (art. 12 = e-learning, à jour) | **§3.2 présentiel : Wave/Orange manuel + « capture d'écran »**, périmé |
| `mentions-legales.html`, `politique-confidentialite.html`, `charte-apprenant.html` | Légal | À jour. Pas de RCCM/NIF |
| `verifier-certificat.html` | Vérification d'attestation | À jour, `noindex` |
| `merci-presentiel.html` | Retour paiement présentiel | À jour, `noindex` |
| `espace-apprenant.html` | Connexion + plateforme | `noindex`, **aucun lien depuis le menu du site** |
| `pub-video.html`, `motion-design.html` | Pages de publicité (maquettes de l'espace apprenant) | Non liées, **indexables** ; `motion-design` sans description ni canonical |
| `admin-b7x….html`, `google513….html` | Renvoi admin ; validation Google | OK |

## 2. Les 6 piliers

| Pilier | Ce qui existe | Ce qui manque | État |
|---|---|---|---|
| Apprendre | E-learning (8 formations, 3 packs), présentiel, espace apprenant complet (quiz, notes, lives, attestation) | Leçon gratuite ; nombre de leçons et durée par formation (la page dit « à votre rythme » alors que la plateforme connaît 15 leçons, 4 h 37…) ; parcours conseillé | **Existe** |
| Expérimenter | Sélecteur « Quel est votre profil » et carte des projets sur l'accueil | Aucun outil interactif, aucun test de niveau | **À créer** |
| Découvrir | `realisations.html`, `videos.html`, blog (15 articles), `realisations-apprenants.html` (vide) | Études de cas détaillées (problème, données, méthode, résultat) ; premières cartes d'apprenants | **En partie** |
| Utiliser | Kit gratuit (e-mail) ; « Mes ressources » (apprenants) | Bibliothèque publique (modèles, données, liens) | **En partie** |
| Partager | Communauté WhatsApp, lives Teams, parrainage, portfolio, avis (tout dans l'espace apprenant) | Rien de visible sur le site public tant qu'il n'y a pas de contenu | **En partie** |
| Se faire accompagner | `services.html` (4 services), formulaire de contact → WhatsApp | Formulaire de devis structuré ; fourchettes de prix ; 5 « Bientôt disponible » | **En partie** |

## 3. Parcours d'achat (Facebook, TikTok ou Google → code reçu)

| Étape | Constat | Friction / incohérence |
|---|---|---|
| 1. Arrivée Facebook / TikTok | Navigateur intégré : corrigé dans le dépôt (`paiement-aide.js`) | **Pas encore en ligne, essai réel non fait** |
| 1. Arrivée Google (blog) | 12 articles sur 15 : liens « Formations », « Plateforme e-learning », « Tarifs », « Ressources » du menu **mènent à une page 404** | Le visiteur qui voulait acheter s'arrête là |
| 1. Arrivée sur l'accueil | Hero = « formations intensives », présentiel ; e-learning plus bas ; « Télédétection » en « liste d'attente » alors qu'elle se vend 25 000 FCFA en e-learning | Mélange présentiel / e-learning |
| 2. Page de vente | Prix cohérents partout (page, tarifs, accueil, Worker : 15/20/15/20/25/20/15/10 k ; packs 25/25/100 k) | « Le contenu exact, les modalités de remise des vidéos… sont **confirmés lors de la commande** » (2 fois) : périmé, donne l'impression d'un flou. Licence ArcGIS « payante, souvent fournie par l'employeur », alors que l'Aide interne dit que le formateur la donne. Témoignages issus du présentiel. Chiffres 100 h / 70+ / 50+ non vérifiables |
| 3. Clic « Je m'inscris » | Lien direct DigitalPaye, attente max 1,5 s pour le pixel | Le nom « DigitalPaye » n'apparaît pas avant le clic : domaine inconnu pour le client. **Bouton Google Earth : lien `guwsyvzssOco`, absent de `LIENS` du Worker (seul `rxlgDDoMiBCu` y est)** : un paiement tomberait en « À vérifier » sans code automatique |
| 4. Paiement | Wave, Orange, MTN, Moov, carte | Aucun e-mail ni SMS de reçu connu (à vérifier) |
| 5. Retour | Redirection vers `espace-apprenant.html` (réglage DigitalPaye, **non visible dans les fichiers**) : « C'est normal ! » + bouton WhatsApp | Le client doit écrire lui-même ; code créé à la main par l'admin ; **aucun délai annoncé** |
| 6. Code et essai | Connexion, charte, 3 leçons pendant 7 jours | OK ; l'espace apprenant n'est pas lié depuis le site (le client doit garder le lien) |

**Informations périmées** : CGV §3.2 (compte Wave/Orange + capture d'écran), FAQ présentiel et son JSON-LD (« Wave ou Orange Money »), modale WhatsApp « instructions de paiement », « Bientôt disponible » ×5 dans `tarifs.html`, « bientôt présentées » dans `realisations-apprenants.html`. Aucune date de session passée trouvée dans les pages principales.
**Liens cassés** : menu de 12 articles de blog (4 liens chacun) ; `images/favicon.png` (25 pages) ; `images/og-image.jpg` (voir §5).

## 4. Confiance

| Ce qui rassure | Ce qui manque ou paraît douteux |
|---|---|
| Témoignages nominatifs avec profession (6 accueil, 4 page de vente) | Aucun avis ni carte d'apprenant e-learning publié (normal : règle d'accord) |
| Garantie 7 jours, remboursement intégral, expliquée (page, FAQ, CGV art. 12) | Pas de leçon gratuite ni d'extrait : seule la vidéo de présentation |
| CGV, charte, mentions légales, politique de confidentialité, attestation vérifiable en ligne | Pas de RCCM / NIF / forme juridique ; adresse = « Abidjan » seulement ; compte de paiement présentiel « au nom de JEAN EUDES AKA » |
| Fondateur présenté (parcours, photo), photos de sessions, réalisations | Chiffres contradictoires : « 10+ ans » (accueil, à propos), « 8+ ans » (réalisations), « plus de 7 ans » (fondateur) ; « 1500+ » non justifié |
| Paiement par DigitalPaye (Wave, Orange, MTN, Moov, carte) ; WhatsApp ; réseaux sociaux ; domaine .ci | 2 témoignages sans rapport avec la formation (« j'ai aimé votre travail merci ») ; pas de bannière cookies malgré pixel Meta et GA4 (à vérifier) |

## 5. Technique (corrections faciles, sans refonte)

| Point | Détail | Effort |
|---|---|---|
| Aperçu des liens (Facebook, WhatsApp) | `images/og-image.jpg` **n'existe pas** et est annoncé par ~30 pages : liens partagés sans image. La page de vente devrait avoir sa propre image | Petit |
| Blog | 12 articles : liens de menu relatifs sans `../` → 404 (menu copié d'une page racine) | Petit |
| Blog | `blog/blogformation-geomatique-cote-divoire.html` : nom fautif et canonical vers une page inexistante ; `postgis-introduction.html` : **aucune balise `<title>`** | Petit |
| Sitemap | `ressources.html` absente ; dates `lastmod` du 07/10 pour des pages modifiées début novembre | Petit |
| Pages de pub | `pub-video.html`, `motion-design.html` : indexables, sans description (ajouter `noindex` ne change pas l'affichage) | Petit |
| Images | `hero-terrain-1.webp` 369 Ko (hero accueil), `logo-full.png` 318 Ko de repli, `formation-terrain-1.jpg` 534 Ko ; `logo.png` 3,7 Mo inutilisé (poids du dépôt seulement) | Petit |
| Textes alternatifs | 1 `<img>` sans alt par page (probablement le pixel Meta, négligeable) ; 5 alt vides sur accueil et page de vente (à confirmer décoratifs) | Petit |
| Doublons de code | En-tête, menu, pied de page et CSS copiés dans chaque fichier : cause directe des menus cassés | Grand (ne pas refondre) |
| Dépôt public | Les documents internes sont exclus par `_config.yml` mais lisibles sur GitHub. **Ce dossier `audit/` n'est pas exclu : ne pas le pousser tel quel** | Petit |

## 6. Les 5 actions les plus rentables (30 jours)

| # | Action | Impact | Effort | Risque existant |
|---|---|---|---|---|
| 1 | **Fiabiliser le paiement** : ajouter `guwsyvzssOco` à `LIENS` du Worker (bug confirmé) ; essai réel depuis Facebook, Instagram et TikTok puis mise en ligne des 3 fichiers | Très fort (trafic pub = navigateurs intégrés) | Petit | Faible : Chrome/Safari inchangés, retour arrière documenté |
| 2 | **Lever les doutes sur la page de vente** : nombre de leçons et durée par formation, licence ArcGIS (ce que fait le formateur), « paiement par DigitalPaye » avant le clic, délai du code, suppression de « confirmés lors de la commande », extrait ou leçon gratuite | Fort | Moyen | Faible (page marketing, pas l'espace apprenant) |
| 3 | **Ramener Google vers l'e-learning** : réparer les menus de 12 articles, image `og-image`, titre manquant, canonical, sitemap ; bandeau e-learning en haut de l'accueil | Fort | Petit | Faible |
| 4 | **Réduire l'attente du code** : annoncer un délai, routine quotidienne sur « Paiements reçus », lien « J'ai mon code » dans le menu ; relances J1 déjà en place | Moyen à fort | Petit | Faible (ajouts) |
| 5 | **Nettoyer les textes périmés et les chiffres** : CGV §3.2, FAQ présentiel et JSON-LD, tarifs « Bientôt », 10+/8+/7+ ans, RCCM si existant | Moyen (confiance) | Petit | Faible |

## 7. Idées de la vision à long terme

| Idée | Effort | Maintenance | Moment conseillé |
|---|---|---|---|
| Formulaire de devis structuré (type de projet, délai, fichiers → message WhatsApp prérempli, comme le contact) | Petit | Faible | **Maintenant** (mois 2) |
| Test de niveau en 10 questions → formation conseillée (prolonge « Quel est votre profil ») | Petit à moyen | Faible | **Maintenant** (mois 2) |
| 2 ou 3 études de cas à partir de `realisations.html` | Moyen (rédaction) | Faible | **Maintenant**, une par semaine |
| Page ressources publique enrichie (modèles, jeux de données, liens) | Petit | Moyenne (liens morts) | Mois 3 |
| Premier outil interactif (par exemple convertisseur de coordonnées) | Moyen | Moyenne | **Attendre** les ventes régulières |
| Galerie d'apprenants | Fait | Faible | Dès le premier accord de publication |
| Forum ou communauté publique | Grand | Élevée (modération) | **Attendre** ; garder WhatsApp |

## Réponses reçues (02/11/2026) et conséquences

| Question | Réponse | Conséquence |
|---|---|---|
| Lien Google Earth actif | `guwsyvzssOco` (celui de la page) | **Bug confirmé** : `LIENS` du Worker ne contient que `rxlgDDoMiBCu`. Ajouter `guwsyvzssOco` → `google` (garder l'ancien). Tant que ce n'est pas fait, chaque paiement Google Earth arrive en « À vérifier » sans code automatique |
| Redirection après paiement | Oui, vers `espace-apprenant.html` | Étape 5 du parcours confirmée |
| Délai du code | Immédiat | Argument de vente à afficher (« code envoyé tout de suite sur WhatsApp ») ; action 4 : annoncer, plus besoin de corriger |
| Présentiel : mode de paiement | Les deux (DigitalPaye et Wave/Orange avec capture) | CGV §3.2 et FAQ ne sont pas fausses mais incomplètes : ajouter la mention du paiement en ligne |
| Licence ArcGIS | Fournie par le formateur (ArcMap) | **La page de vente la sous-présente** (« payante, souvent fournie par l'employeur ») : à corriger, c'est un argument fort |
| Kit gratuit | Envoyé par systeme.io | Point clos |
| `pub-video` / `motion-design` | Plus utilisées | Pas de risque pour les pubs : ajouter `noindex` ou supprimer |
| Chiffres (100 h, 70+, 50+, 200+, 1500+) | Non confirmés (réponse collée sans valeur) | Toujours **à vérifier** ; années d'expérience (10+/8+/7+) à harmoniser |
| RCCM / NIF, cookies | « Je ne sais pas » | À demander à un comptable ou juriste ; non urgent pour les ventes |

## Suite des réponses (02/11/2026)

- Chiffres (100 h, 70+ vidéos, 50+ exercices, 200+ apprenants, 1500+ cartes depuis 2016) : confirmés par le formateur. Pas de recomptage possible, des vidéos ne sont pas encore en ligne. Conseil : ajouter « depuis 2016 » à côté de « 1500+ cartes ».
- Années d'expérience : retenir « plus de 7 ans » partout (remplacer « 10+ » et « 8+ »).
- `contact@geoexpertacademy.ci` et lien Facebook : testés, fonctionnent.

## Reste à vérifier

1. RCCM / NIF / forme juridique et bannière cookies (pixel Meta, GA4) : à demander à un comptable ou juriste, non urgent.
