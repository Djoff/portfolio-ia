# Page « Parcours » — conception

Date : 2026-12-04. Statut : à valider par Geoffrey.

## Intention

Présenter le CV de Geoffrey sur forge74.com autrement qu'un PDF : une frise chronologique qu'on fait défiler, illustrée d'un objet par époque. Le recruteur pressé lit le haut de la page (qui il est aujourd'hui, ce qu'il vise) ; le curieux déroule l'histoire de 1998 à aujourd'hui et voit la progression vers la direction et l'IA.

Public : recruteurs et décideurs pour des postes de stratégie et de gouvernance IA, de transformation digitale ou de direction IT.

## Objectifs

- Une page `/fr/parcours/` et `/en/journey/`, liée depuis l'accueil.
- Un en-tête « Aujourd'hui » : objet du chapitre IA (le robot), profil en 3 lignes, lien LinkedIn.
- Une frise chronologique de 7 chapitres, du plus ancien au plus récent. Pour chaque chapitre : période, intitulé, employeur, une phrase de résumé visible, les détails dans un bloc à déplier.
- Sur grand écran, l'illustration du chapitre reste visible à gauche pendant qu'on fait défiler ce chapitre.
- Un bloc « Certifications » : 7 visibles, les autres dans un bloc à déplier, classées par thème.

## Non-objectifs

- Pas de PDF téléchargeable.
- Pas de formulaire de contact, pas d'e-mail, pas de téléphone : seul LinkedIn sert de contact.
- Pas de personnage : il a été essayé puis écarté au profit des objets seuls.

## Anti-objectifs (échec même si « ça marche »)

- Un nom de client sur la page : remplacé par une description (« une banque privée genevoise »).
- Des données personnelles : adresse, téléphone, e-mail, références et leurs profils.
- Ces mots ne sont écrits nulle part dans le dépôt (il est public) : ils vont dans la liste privée des tests (`tests/.liste-privee` en local, secret `DENYLIST` dans GitHub).
- Une page qui fait « gadget » : le ton reste sobre, dans le style éditorial du site.
- Une page qui met l'âge en avant.

## Contraintes

- Site Hugo existant (`Djoff/portfolio-ia`, Hugo 0.168.0), bilingue FR/EN, publié par pull request puis GitHub Actions vers la branche `site`.
- Aucun JavaScript, aucune ressource externe. CSP : `default-src 'none'; style-src 'self'; img-src 'self'` : pas d'attribut `style=` ni de `<style>` dans le HTML ; tout le style va dans `static/css/site.css`.
- Mode clair et mode sombre (variables CSS existantes).
- Accessible : bloc à déplier natif (`<details>`), images décoratives avec `aria-hidden`, ordre de lecture logique, contraste du site.
- `bash tests/run.sh` doit rester vert ; les nouvelles règles ont leur test.

## Approches envisagées

- **A. Page dans le site Hugo existant (retenue par Geoffrey).** Contenu dans un fichier de données bilingue, un gabarit construit la frise, mêmes garde-fous et même chaîne de publication. Un peu plus de travail au départ (gabarit), mais une seule source à tenir à jour.
- B. Deux pages HTML écrites à la main dans `static/`. Plus rapide, mais texte en double, style et traductions du site non réutilisés.
- C. Sous-domaine séparé. Nouveau dépôt et nouvelle publication pour une page : trop lourd.

## Ce que Geoffrey a décidé

- Approche A.
- Illustrations : SVG en trait fin, couleur du texte avec l'accent rouge du site, un objet par chapitre, sans personnage (esquisses validées le 2026-12-04).
- Organisation : en-tête « Aujourd'hui », puis frise chronologique 1998 → aujourd'hui.
- Contact : LinkedIn seulement.
- Aucun nom de client, aucune référence.
- Certifications : retirer ITIL v3 (remplacée par v4), regrouper les 3 ICAgile en une ligne, ne montrer d'emblée que les plus utiles pour l'IA et la gouvernance.

### Les 7 chapitres

| # | Période | Intitulé FR / EN | Employeurs (CV) | Objet |
|---|---|---|---|---|
| 1 | 1998 – 2001 | Développeur / Developer | Hardis, Grenoble | écran et clavier |
| 2 | 2001 – 2006 | Théâtre et restaurant / Theatre and restaurant | auteur-comédien ; restaurant Pakito | masque et toque |
| 3 | 2006 – 2012 | Chef de projet / Project manager | Hardis Paris ; blue infinity | planning en barres |
| 4 | 2012 – 2019 | Program manager | EFG Bank | organigramme |
| 5 | 2019 – 2023 | Coach et leader Agile / Agile coach and leader | TechFirm IS ; Merkle DACH | tableau de post-it, brique |
| 6 | 2023 – 2024 | Gouvernance IT / IT governance | Flowbank | budget en barres, mallette |
| 7 | 2024 – aujourd'hui | Cap sur l'IA / Moving into AI | développement de compétences ; Taleo-consulting | robot |

Les textes viennent des CV de base « CV Geoffrey Etwein FR - IA.docx » et « EN - AI.docx », raccourcis pour le web, sans nom de client.

### Certifications

- Visibles : AI Governance ISO 42001 (BSI, en cours), Executive Certificate in AI and Digital Business Excellence (IMD, en cours), Google AI Essentials (2026), AI For Everyone (2025), TOGAF 10 (2025), ITIL v4 Foundation (2025), PRINCE2 Practitioner (2011).
- À déplier, par thème :
  - Agile et coaching : CSP-ScrumMaster, CSP-Product Owner, ICAgile (3 certifications : systèmes, entreprise, transitions), SAFe 4.0, LEGO® Serious Play®, Management 3.0, Organization and Relationship Systems Coaching, Supportive Leadership.
  - Banque et entreprise : Certificate in Private Banking (ISFB), SAP Professional Fundamentals, Responsabilité numérique des entreprises (HES-SO), Digital Transformation in Practice (IMD 2023).
  - Divers : UX-PM niveau 1.

## Choix laissés au constructeur (et faits par Claude, à vérifier)

- **Fichiers** : `content/fr/parcours/_index.md` et `content/en/journey/_index.md` (titre, profil) ; `data/parcours.yaml` (chapitres et certifications, champs `fr`/`en` côte à côte) ; un gabarit de section propre à la page ; un partial par bloc si utile ; libellés fixes dans `i18n/fr.toml` et `i18n/en.toml`.
- **Illustrations** : 7 fichiers SVG dans `assets/parcours/`, insérés dans la page par le gabarit (lecture du fichier, sortie en ligne), dessinés en `stroke="currentColor"` et avec une classe CSS pour l'accent. Le mode sombre suit ainsi sans double jeu d'images, et la CSP n'est pas touchée (aucune image externe, aucun style en ligne).
- **Défilement** : grille à deux colonnes ; l'illustration est en `position: sticky` dans sa colonne, limitée à la hauteur du chapitre. Sous ~48 rem de large : une seule colonne, l'illustration au-dessus du chapitre, sans effet collant.
- **Lien depuis l'accueil** : un lien « Parcours → » / « Journey → » dans l'en-tête de l'accueil, à côté du lien LinkedIn ; un lien retour vers l'accueil en haut de la page Parcours ; le lien de langue relie `/fr/parcours/` et `/en/journey/` (même `translationKey`).
- **Tests** à ajouter dans `tests/run.sh` : les deux pages existent ; aucune chaîne de la liste privée n'apparaît dans le dépôt ni dans le site (test `test_fuites` existant, liste complétée) ; chaque chapitre a ses textes FR et EN et une illustration existante ; aucun `<script>` ni attribut `style=`.
- **Ton** : français naturel ; anglais de niveau C1 d'un francophone, simple et direct.

## Révision du 2026-12-04 : un seul pictogramme

Après avoir vu la page, Geoffrey a demandé un seul pictogramme, fixé à côté de la frise, qui change selon l'époque à l'écran, au lieu d'un dessin par chapitre.

- Réalisation en CSS seul (animations liées au défilement : `view-timeline`, `timeline-scope`, `animation-timeline`), pour garder la règle « aucun JavaScript ». Option avec script écartée par Geoffrey : elle exigeait d'assouplir la CSP.
- Le pictogramme est collé à 30 % de la hauteur de l'écran sur ordinateur, en haut à gauche de la frise sur mobile. L'époque active est celle qui passe à 40 % de la hauteur de l'écran ; avant la frise, le premier dessin est affiché, après, le dernier reste.
- Repli : navigateurs sans cette fonction (Firefox au moment de l'écriture) et personnes qui demandent moins d'animations (`prefers-reduced-motion`) : le pictogramme est caché et chaque chapitre montre son dessin, comme dans la première version.
- Ajouter un chapitre demande aussi deux lignes dans `static/css/site.css` (son nom dans `timeline-scope` et ses deux règles) ; un test le vérifie.

## Révision du 2026-12-04 : le plus récent en premier

Après la mise en ligne, Geoffrey a choisi l'ordre d'un CV classique : la frise va d'aujourd'hui (« Cap sur l'IA ») à 1998. `data/parcours.yaml` reste écrit dans l'ordre chronologique ; le gabarit l'inverse (`collections.Reverse`). Le robot de l'en-tête « Aujourd'hui » est retiré : le pictogramme de la frise le montre juste en dessous.

## Période juillet 2024 – août 2025

Les CV adaptés la présentent comme « Développement de compétences », sans parler d'IA. Sur cette page, Geoffrey a choisi (2026-12-04) de l'intégrer au chapitre 7 « Cap sur l'IA », avec ses projets IA (n8n, agents, Claude, Mistral) et ses certifications de l'époque.
