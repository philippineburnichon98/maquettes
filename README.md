# Maquettes Fyce

- `site/` : le dossier publié (Cloudflare : répertoire `site`, aucune commande de build).
- `_generateur/` : générateur privé.
  - `python3 _generateur/build.py _generateur/sites/<prospect>.json` écrit `site/<slug>/index.html`.
  - **Mise en page standard pour TOUS les prospects : la mise en page « classique » (JSON SANS champ `"style"`, fonction build() de build.py).** Choix définitif de Philippine (9 oct. 2026). On ne varie que les couleurs (`theme`), les polices, les photos et les sections utilisées selon le métier.
    - Sections disponibles : story (+ `logos`), quote, features (+ pictos), cards (+ `sheet` fiche technique, bouteilles, médailles, prix), menu (avec ou sans `aside`), booking (widget intégré type TheFork), resaform (module de réservation en 4 étapes : couverts + calendrier des jours d'ouverture `days`, créneaux midi/soir, coordonnées, confirmation ; la demande part par e-mail au restaurant), team (+ grande photo d'équipe `img`), timeline (frise des générations), gallery, banner, visit (+ carte). Popup `announce`, `logo`, vidéo de fond `hero.video`.
    - Exemples : bouchon-des-artistes.json, bouchon-des-cordeliers.json, domaine-de-la-folie.json, domaine-bernard-jomain.json
    - S'il manque un type de bloc pour reprendre un contenu du site d'origine, ajouter une section à build.py (pas un nouveau style).
  - Les styles sur mesure de `_generateur/styles/` (chrono, bouchon, affiche, cellier) sont ABANDONNÉS : Philippine préfère la mise en page classique. Ne plus les utiliser.
- `_generateur/prospects.csv` : suivi des prospects. `_generateur/MODELE_MAIL.md` : modèle de mail validé.

Toutes les maquettes sont non indexées (balise meta, `robots.txt`, `_headers`) et portent le bandeau Fyce.

## Règle photos (demandée par Philippine)
Reprendre TOUTES les images utiles du site d'origine, chacune à l'endroit qui lui correspond : grande image d'en-tête de chaque page (ex. la photo de groupe en tête de la page équipe va en tête de la section équipe), photos de chaque produit, portraits, pictogrammes des rubriques (champ 3e élément des items `features`), logos des labels et certifications (champ `logos` d'une `story`), photos de la salle, de la terrasse, de la façade. Ne jamais laisser une photo du site d'origine de côté sans raison.


- EXCEPTION validée par Philippine (9 oct. 2026) : ARGOS Diagnostic garde le style `releve` (plan coté, mètre ruban), avec les photos du site et le vert du logo. Ne pas le convertir en mise en page classique.
- EXCEPTION validée par Philippine (9 oct. 2026) : Girod-Roux Menuiserie garde le style `etabli` (mètre pliant, avant/après à glisser). Ne pas le convertir en mise en page classique.

## Règle couleurs (demande de Philippine)
- Chaque maquette reprend les couleurs du prospect : la couleur principale de son LOGO (ex. le rouge du logo) devient `theme.accent` (boutons, liens, sélection), `theme.accent2` une version un peu plus foncée ; les autres couleurs (`paper`, `ink`, `gold`, `heroem`) s'accordent avec sa charte (couleurs de son site actuel).
- Relève les codes couleur dans le CSS du site d'origine quand c'est possible (WebFetch sur la page ou ses feuilles de style), sinon d'après le logo.
- En plus, build.py applique automatiquement, dans le navigateur du visiteur, la couleur dominante du logo à `--accent` quand l'hébergeur de l'image l'autorise (CORS). Désactivable avec `"logo_accent": false` dans `theme` ; `"logo_vars"` choisit les variables CSS à colorer (par défaut `--accent,--accent-2`, `--cote` pour le style releve). Fonctionne aussi pour les styles (core.page). Le thème statique reste la valeur de secours : il doit donc déjà être juste.

## Statistiques de visite
- Toutes les maquettes chargent Cloudflare Web Analytics (sans cookie), ajouté automatiquement par build.py et core.page.
- Philippine exclut ses propres visites en ouvrant une fois une maquette avec `?moi` à la fin de l'adresse (mémorisé sur ce navigateur) ; `?pasmoi` annule.

## Règle blog et SEO (demande de Philippine, 9 oct. 2026)
- Un blog ou des actualités tenus à jour, c'est précieux pour le référencement : on les GARDE toujours, et en entier.
- Section `blog` de build.py : cartes d'articles (photo, thème, titre, résumé, lien « Lire l'article »), filtres par thème, bouton « Voir plus d'articles » (par paquets de `step`), lien vers toutes les actualités (`all`). Reprendre au moins tous les articles de la première page du blog d'origine, avec leurs images. Exemple : odin-blondot.json.
- Le reproche « actualités anciennes » ne s'utilise que si le blog est vraiment figé.

## Contrôle photos obligatoire avant chaque push (demande de Philippine, 9 oct. 2026)
- Une maquette sans logo ou sans les photos du site d'origine est inacceptable.
- Avant de pousser : relever, page par page, TOUTES les images du site d'origine (logo, bandeau d'en-tête de chaque page, photos de personnes, de produits/réalisations, des lieux, logos de labels) et vérifier que chacune est dans le JSON (pour Wix, comparer l'identifiant média ; pour Jimdo, l'identifiant `i…`).
- Les sections classiques acceptent une grande photo d'en-tête facultative `img` (cards, menu, gallery, blocks, visit, team) : y mettre le bandeau de la page d'origine correspondante.
- Galerie : `thumb` doit être une image d'au moins 600 px de large. build.py remplace automatiquement les miniatures trop petites (Jimdo Creator `thumb_…`, Wix floutée ou < 600 px) par l'image `full`.
- Pied de page : `footer.legal_url` = page Mentions légales du site d'origine. Carte en PDF : `pdf` dans la section menu. Descriptions des plats : 3e élément de chaque ligne de menu.
- Seules exceptions : logo du concepteur du site, icônes génériques (téléphone, e-mail, réseaux sociaux), images de banque sans rapport.

## Sites multi-pages (demande de Philippine, 11 oct. 2026)
- Si le site d'origine a plusieurs pages, la maquette a les MÊMES pages : champ `pages` du JSON, liste de `{slug, label, title, eyebrow, lead, img, sections}`. Chaque page est générée dans `site/<slug>/<page>/index.html`, avec le même menu (Accueil + les pages, `nav_extra` pour d'éventuelles ancres) et un en-tête de page (photo `img` = bandeau de la page d'origine).
- `sections` (racine) = contenu de la page d'accueil : reprendre l'accueil d'origine, avec des accroches vers les pages.
- Les liens `#ancre` sont réécrits automatiquement vers la bonne page. Slugs de pages courts et lisibles, idéalement les mêmes que sur le site d'origine (référencement).
- Exemple : domaine-de-la-folie.json. Un site d'origine sur une seule page reste en une seule page.
- Styles sur mesure (ARGOS `releve`, Girod-Roux `etabli`) : `pages` = `[{slug, label, title, keep: [ids des sections]}]` et `home_keep` = ids gardés sur l'accueil ; build.py découpe la page du style en plusieurs pages (style_pages).


## Modèle de vrai site avec blog modifiable
- Dossier `modele-site-blog/` : point de départ d'un site client avec blog géré par le client (Pages CMS + Cloudflare). Mode d'emploi : `modele-site-blog/GUIDE.md`, guide client : `GUIDE-CLIENT.md`. Démo (côté visiteur) : site/modele-blog-demo-7e2b1c/.

## Bon de commande de vins (demande de Philippine, 23 oct. 2026)
- Section `order` de build.py : liste des vins par groupes (`groups` : [{title, items: [{name, vintage, sub, price, img, color}]}]), quantités +/−, récapitulatif (nombre de bouteilles, total si `price` renseigné), règles `min` / `step` (ex. 12 minimum puis par 6 = cartons complets), coordonnées (`fields`, sinon nom, prénom, e-mail, téléphone, adresse, CP, ville, pays), `payments` ([["cb"|"cheque"|"virement"|"especes", libellé, texte]]) ; la commande part par e-mail (`email`). Prix jamais inventés : sans prix, pas de total en euros.
- Moyens de paiement : jamais l'image du site d'origine (souvent floue), mais les petites icônes vectorielles de `pay_badges`.
- Exemples : domaine-de-la-ronze.json (page boutique), domaine-hirsch.json (section commander).

## Maquettes déjà envoyées : NE PLUS LES MODIFIER (règle de Philippine, 11 oct. 2026)
- Dès qu'un prospect a le statut « envoye » (ou suivant) dans prospects.csv, sa maquette est figée : le prospect l'a peut-être déjà vue. Ne régénère pas son JSON, ne touche pas à son dossier site/.
- Quand on régénère toutes les maquettes (`build.py sites/*.json`), exclure celles des prospects envoyés.

## Look « vivant » (demande de Philippine, 24 nov. 2026, inspiré de heep.ai)
- `"look": "vivant"` dans `theme` : fond clair avec halos de couleur (accent, gold, heroem) qui dérivent, menu en pilule flottante avec bouton (cta1), pastille qui s'écrit toute seule (hero.eyebrow), grand titre serré dont les mots montent un à un (le mot en `<em>` passe en Instrument Serif italique), photo arrondie avec cartes flottantes tirées des VRAIS chiffres (`figures[0]` compteur, `figures[1]` pastille) et du bouton principal, bandeau défilant des chiffres, cartes arrondies qui apparaissent en fondu.
- Polices DM Sans + Instrument Serif + DM Mono (`"keep_fonts": true` garde celles du JSON).
- Valeur ajoutée : sur un site multi-pages (3 pages ou plus), section « parcours » sur l'accueil : une carte par page (01 / 05, barre qui se remplit, photo de la page, accroche, lien). Titre réglable avec `parcours_eyebrow` / `parcours_title`.
- Validé par Philippine le 24 nov. 2026 (« j'aime beaucoup le design ») : **toutes les NOUVELLES maquettes classiques prennent `"look": "vivant"`**. Jamais sur les maquettes déjà envoyées.
- Retours du 25 nov. 2026 : pas de grille de cartes répétée. Les rubriques `blocks` tournent entre liste numérotée, mosaïque photo et colonne collante (`_vivant_variants`). Sur l'accueil, pas de sommaire « Le site en bref » : une vraie section par page du menu (`vivant_pages`) avec des mises en page qui alternent, et un bouton dont le libellé vient de la page visée (`_vp_cta`), jamais « Découvrir » partout. Le lien du menu identique au bouton d'appel est masqué quand le bouton est visible.

## Domaines : les vins sur l'accueil (règle de Philippine, 24 nov. 2026)
- Si le domaine a des vins disponibles, ils sont OBLIGATOIREMENT dans une section de la page d'accueil. build.py le fait tout seul : si les cuvées (`cards` ou `order`) ne sont que sur une autre page, leur section est recopiée sur l'accueil après la 1re section (id `vins-accueil`). `"home_wines": false` pour désactiver. Un domaine = `agegate` ou type « domaine » dans prospects.csv.

## Variété, animations, logo, âge légal (demande de Philippine, 12 oct. 2026)
- `theme.look` : `classic` (grande bannière plein écran, version préférée de Philippine pour le Bouchon des Artistes), `split` (texte à gauche sur fond clair, photo arrondie à droite), `center` (titre centré, cartes arrondies), `editorial` (grands titres fins, filets, citation à guillemet), `framed` (photo d'accueil encadrée, coins arrondis, boutons ronds). Sans valeur, le look est choisi d'après le slug : les maquettes ne se ressemblent plus. Choisis le look qui va le mieux au métier et à la charte.
- Animations sobres incluses partout : apparition au défilement, chiffres clés qui défilent, zoom léger des photos au survol, bandeaux en parallaxe, en-tête qui se resserre au défilement ; les blocs « story » alternent photo à gauche / à droite.
- Pas de logo sur le site d'origine : le générateur crée un monogramme (initiales dans une pastille à la couleur du site) + le nom. `monogram` pour forcer les initiales.
- Domaines viticoles : `"agegate": true` → pop-up « Avez-vous 18 ans ou plus ? » à l'entrée (mémorisé).
- Formule de menu lisible : `aside.courses` = `[["Entrée", "…"], ["Plat", "…"], ["Dessert", "…"]]`. Carte PDF intégrée à la page : `"pdf_embed": true` avec `pdf`.

## Choix des prospects (règles de Philippine, 12 oct. 2026)
- Dès que « 2026 » apparaît quelque part sur le site (copyright, actualité, mention « mis à jour »), le prospect est écarté : site trop récent.
- Écarter aussi les sites déjà bien faits (responsive, propres, récents) : pas de reproche crédible, mauvaise cible.
- Ne jamais affirmer « pas adapté au téléphone » sans l'avoir vérifié.
- Logo du pied de page : jamais blanc sur blanc ; vérifier qu'il reste visible. Logo blanc (ou très clair) : mettre `"bg"` à une couleur foncée de la charte dans `logo` (ex. `"#1a1b1d"`) ; l’en-tête passe alors sur ce fond avec le texte en blanc, et le pied de page aussi.
- Photos d'en-tête de petite taille (souvent Wix) : ne pas les étirer plein écran, elles deviennent floues. Mettre `"phead": "box"` dans le JSON (ou `"head": "box"` sur une page) : la photo s'affiche dans un cadre net à côté du titre. `img_pos` pour régler le cadrage (ex. "center top").
- Photos d'en-tête laides ou de mauvaise qualité (clipart, bords brûlés, personnage coupé) : ne pas les mettre du tout. `"phead": "plain"` donne un en-tête sobre (titre, filet doré, grand monogramme en filigrane). Ne jamais mettre une photo de banque d'images sans l'avoir vue.
- Photos génériques autorisées quand il en manque (demande de Philippine, 12 oct. 2026) : Pexels, après avoir vérifié la description de la photo sur sa page (titre et texte alternatif). Adresse : https://images.pexels.com/photos/<id>/pexels-photo-<id>.jpeg?auto=compress&cs=tinysrgb&w=1920. Les vraies photos du client restent prioritaires.
- Avis clients (demande de Philippine, 13 oct. 2026) : section `reviews` (score, count, source [libellé, url], items [{name, city, date, work, text}]). Uniquement de VRAIS avis, cités mot pour mot (coupe signalée par […]), avec la source et le lien (Bilik, Google, Pages Jaunes…). Jamais d'avis inventés ni reformulés. Pas pour les notaires et avocats, sauf demande de Philippine (UP Notaires, 23 oct. 2026 : avis Google).
- Bandeau du haut et réseaux (demande de Philippine, 23 oct. 2026) : `"topbar"` (liste de petits HTML, ex. le téléphone en lien `tel:`) affiche une fine barre au-dessus du menu, qui se replie au défilement ; `footer.social` ([["linkedin", url], …], aussi facebook et instagram) affiche les icônes dans le pied de page.
- Équipe (demande de Philippine, 23 oct. 2026) : une personne sans photo (pas d'`img`, ou photo « default » du site d'origine) reçoit un avatar à ses initiales ; `"pos"` (ex. `"50% 0"`) recadre un portrait pour que le visage reste dans le cercle.
- Carte PDF : ne pas l'afficher dans la page (pas de `pdf_embed`), seulement un lien que le visiteur ouvre s'il clique (demande de Philippine, 13 oct. 2026).
- Maquettes de candidature (ex. reperes-cuisine-pro-b28c6e) : une fois le lien envoyé, NE PLUS LES MODIFIER (règle de Philippine, 15 oct. 2026), comme pour les maquettes de prospects envoyées.
- Synetam / Camille Delpino : V1 figée = reperes-cuisine-pro-b28c6e ; V2 (après call du 15 oct. et CDC du 21 oct.) = plateforme-cuisine-pro-db14e0 (ENVOYÉE le 22 oct. 2026, NE PLUS MODIFIER), accueil + parcours seulement en ligne avant signature du devis (les 5 pages sont générées par un script hors repo). Une nouvelle version = un nouveau slug.

- Malt 13 nov. 2026 (sites deep tech / chimie) : deeptech-chimie-f6ad21, entreprise fictive Moléa, IA + polymères, proche du métier de Synboli (accueil + technologie), générée par un script hors repo. ENVOYÉE le 13 nov. 2026, NE PLUS MODIFIER.

## Relance des prospects d'octobre (25 nov. 2026)
- Pour relancer les prospects démarchés en octobre avec l'ancienne accroche, chacun a une NOUVELLE maquette en look vivant à une nouvelle adresse : `_generateur/sites/<prospect>-v2.json`, slug `<nom>-v2-<hex>`. L'ancienne maquette envoyée reste figée.
- ARGOS (style releve) et Girod-Roux (style etabli) n'ont pas de v2 : le look vivant ne s'applique pas aux styles sur mesure.

- Malt 26 nov. 2026 (landing pages Locadeco, Lille) : landing-locadeco-401d1f, 2 landings (mariage, entreprise) générées par un script hors repo. ENVOYÉE le 26 nov. 2026, NE PLUS MODIFIER.
- Locadeco après l'appel du 26 nov. 2026 : landing-locadeco-modeles-33d0a8, 3 modèles de landing « Traiteurs » (1 catalogue, 2 immersif, 3 élégant) orientés produits, page de présentation à onglets. Script hors repo (build_modeles.py).
- Locadeco espace pro (27 nov. 2026) : espace-pro-locadeco-cfd94d, maquette cliquable de l'espace pro (devenir pro, demande reçue, espace connecté, validation admin). Script hors repo (build_pro.py).
- Synboli devis (1 déc. 2026) : synboli-proposition-aeeb51, proposition et devis DEV2026111 en page web, réponse au cahier des charges.
