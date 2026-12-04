# Page « Parcours » — plan de réalisation

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal :** ajouter à forge74.com une page `/fr/parcours/` et `/en/journey/` : CV en frise chronologique illustrée d'un objet SVG par époque.

**Architecture :** une page Hugo par langue (`type: parcours`) rendue par un gabarit unique qui lit `data/parcours.yaml` (textes FR/EN côte à côte) et insère les SVG de `assets/parcours/` dans le HTML. Mise en page en CSS pur (grille, `position: sticky`, `<details>`), dans `static/css/site.css`.

**Tech Stack :** Hugo 0.168.0 (nouveau système de gabarits), HTML, CSS, SVG, tests bash (`tests/run.sh`).

**Spec :** `docs/superpowers/specs/2026-12-04-page-parcours-design.md` ; dessins de référence : `docs/superpowers/specs/2026-12-04-parcours-esquisses.svg`.

## Global Constraints

- Aucun JavaScript, aucune ressource externe, aucun attribut `style=` ni élément `<style>` (CSP `style-src 'self'`), y compris dans les SVG.
- Le dépôt est public : aucun nom de client, aucune donnée personnelle (adresse, téléphone, e-mail, références) dans un fichier suivi, ni dans le site. Ces mots vont seulement dans `tests/.liste-privee` (non versionné) et le secret GitHub `DENYLIST`.
- Pas de `http://` ni `https://` dans `content/`, `data/`, `i18n/` (test existant) : le lien LinkedIn vient de `site.Params.linkedin`.
- Contact : LinkedIn seulement. Pas de PDF.
- Le client de la mission actuelle s'écrit « une banque privée genevoise » / « a Geneva private bank ».
- Textes tirés de « CV Geoffrey Etwein FR - IA.docx » et « CV Geoffrey Etwein EN - AI.docx » (dossier `Recherche emploi`), raccourcis. Extraction : `unzip -p "<fichier>.docx" word/document.xml | sed -e 's#</w:p>#\n#g' -e 's/<[^>]*>//g'`.
- Anglais : niveau C1 d'un francophone, simple et direct.
- Couleurs uniquement par variables CSS existantes (`--texte`, `--accent`, `--fond`…), modes clair et sombre.
- `bash tests/run.sh` vert à la fin de chaque tâche.

## Review Focus

1. Ordre : la frise va de 1998 (en haut) à aujourd'hui (en bas), l'en-tête « Aujourd'hui » au-dessus — test d'ordre dans la tâche 1.
2. Mode sombre : les dessins suivent la couleur du texte ; aucun code couleur en dur dans les SVG — test dans la tâche 2.
3. Petit écran (375 px) : une colonne, dessin au-dessus du chapitre, rien de collant ni de coupé — vérification manuelle, tâche 4.
4. Changement de langue : depuis `/fr/parcours/`, le lien mène à `/en/journey/` et inversement — test dans la tâche 1.
5. Apostrophes et esperluettes dans les textes (« l'IA », « R&D ») échappées correctement — test dans la tâche 1.

---

### Tâche 0 : branche

- [ ] Dans `D:\Users\Geoffrey\Documents\Claude Code\Dashboard projet IA` : `git switch -c feat/page-parcours` (depuis `main` à jour). Commiter la spec, les esquisses et ce plan :

```bash
git add docs/superpowers/specs/2026-12-04-page-parcours-design.md docs/superpowers/specs/2026-12-04-parcours-esquisses.svg docs/superpowers/plans/2026-12-04-page-parcours.md
git commit -m "docs: conception et plan de la page Parcours"
```

### Tâche 1 : pages, données et frise

**Files :**
- Create : `content/fr/parcours.md`, `content/en/journey.md`, `data/parcours.yaml`, `layouts/parcours/page.html`
- Modify : `i18n/fr.toml`, `i18n/en.toml`, `tests/run.sh`

**Interfaces :**
- Produces : `data/parcours.yaml` avec `chapitres` (liste) ; chaque chapitre : `id` (= nom du SVG, ex. `developpeur`), `periode`, `titre`, `lieu`, `resume` (objets `{fr, en}`), `details` (`{fr: [..], en: [..]}`). Ordre du fichier = ordre d'affichage (1998 d'abord). Ids : `developpeur`, `theatre-restaurant`, `chef-de-projet`, `program-manager`, `coach-agile`, `gouvernance-it`, `ia`.
- Produces : chaque chapitre rendu dans `<section class="chapitre" id="<id>">` contenant `<div class="chapitre__image">` (vide à cette tâche) et `<div class="chapitre__texte">` avec la période, `<h2>` titre, lieu, résumé, puis `<details><summary>` (libellé i18n `parcours_details`) et la liste des détails.
- Produces : clés i18n `parcours_titre` (« Parcours » / « Journey »), `parcours_details` (« Détails » / « Details »), `parcours_aujourdhui` (« Aujourd'hui » / « Today »), `retour_accueil`.

- [ ] **Étape 1 : écrire `test_parcours` dans `tests/run.sh`**

```bash
test_parcours() {
  build_ok parcours - OUT
  local fr="$OUT/fr/parcours/index.html" en="$OUT/en/journey/index.html"
  assert_contains "$fr" '<html lang="fr"'
  assert_contains "$en" '<html lang="en"'
  assert_count "$fr" 'class="chapitre"' 7
  assert_count "$en" 'class="chapitre"' 7
  assert_count "$fr" '<details' 7
  assert_contains "$fr" 'href="/en/journey/"'
  assert_contains "$en" 'href="/fr/parcours/"'
  assert_contains "$fr" 'Cap sur l&#39;IA'
  assert_contains "$en" 'Moving into AI'
  assert_not_contains "$en" 'Développeur'
  assert_contains "$fr" 'href="https://www.linkedin.com/in/geoffrey-etwein/"'
  assert_not_contains "$fr" '<script'
  assert_not_contains "$fr" 'style='
  # Ordre chronologique : 1998 avant 2024.
  local l1998 l2024
  l1998="$(grep -n '1998' "$fr" | head -1 | cut -d: -f1)"
  l2024="$(grep -n 'id="ia"' "$fr" | head -1 | cut -d: -f1)"
  [ -n "$l1998" ] && [ -n "$l2024" ] && [ "$l1998" -lt "$l2024" ] || fail "parcours : ordre chronologique"
}

test_parcours_traduction_manquante() {
  local dir log
  dir="$(prepare parcours-trad -)"
  log="$dir/build.log"
  # Retire le premier résumé anglais.
  awk '/^    resume:/{r=1} r && /^      en:/{r=0; next} {print}' "$ROOT/data/parcours.yaml" > "$dir/data/parcours.yaml"
  if (cd "$dir" && "$HUGO" --panicOnWarning --destination "$dir/public") >"$log" 2>&1; then
    fail "parcours : une traduction manquante aurait dû bloquer la construction"
  elif ! grep -qF 'parcours : traduction manquante' "$log"; then
    fail "parcours : message attendu absent"
  fi
}
```

(L'awk suppose l'indentation du YAML : `resume:` à 4 espaces, `en:` à 6. Écrire le YAML ainsi.)

- [ ] **Étape 2 : lancer `bash tests/run.sh`** — attendu : `FAIL test_parcours`, `FAIL test_parcours_traduction_manquante`, les autres PASS.

- [ ] **Étape 3 : écrire le contenu**
  - `content/fr/parcours.md` : front matter `title: "Parcours"`, `type: parcours`, `translationKey: parcours` ; corps = profil en 3 lignes (repris du Profil du CV FR - IA, sans nom de client : « …en banque privée et en conseil (Flowbank, EFG, Merkle)… »).
  - `content/en/journey.md` : idem, `title: "Journey"`, même `translationKey`.
  - `data/parcours.yaml` : les 7 chapitres du tableau de la spec ; `details` = puces du CV, raccourcies ; chapitre `ia` = « Développements de compétences » (n8n, agents IA, Claude, Mistral, certifications 2025) + Taleo-consulting (PMO IT conformité, projet cryptomonnaies, chef de projet BPM, pour « une banque privée genevoise »).

- [ ] **Étape 4 : écrire `layouts/parcours/page.html`** — `{{ define "main" }}` dans `baseof.html` ; en-tête : lien retour accueil, `<h1>` titre, lien de langue (même boucle que `home.html`) ; `<section class="aujourdhui">` avec `<h2>` `parcours_aujourdhui`, `.Content`, lien LinkedIn (`rel="noopener noreferrer me"`) ; puis la frise. Langue : `index $champ site.Language.Lang`. Pour chaque chapitre et chaque champ `periode/titre/lieu/resume/details`, si la valeur de la langue est vide : `errorf "parcours : traduction manquante (%s, %s, %s)" .id $champ site.Language.Lang`.

- [ ] **Étape 5 : ajouter les clés i18n** dans `i18n/fr.toml` et `i18n/en.toml`.

- [ ] **Étape 6 : lancer `bash tests/run.sh`** — attendu : tout PASS.

- [ ] **Étape 7 : commit** — `git add content/fr/parcours.md content/en/journey.md data/parcours.yaml layouts/parcours/page.html i18n tests/run.sh` puis `git commit -m "feat: page Parcours, frise chronologique bilingue"`.

### Tâche 2 : illustrations et mise en page

**Files :**
- Create : `assets/parcours/{developpeur,theatre-restaurant,chef-de-projet,program-manager,coach-agile,gouvernance-it,ia}.svg`
- Modify : `layouts/parcours/page.html`, `static/css/site.css`, `tests/run.sh`

**Interfaces :**
- Consumes : `id` des chapitres (tâche 1).
- Produces : SVG insérés dans `.chapitre__image` et dans `.aujourdhui` (robot `ia`), chacun avec `class="illustration" aria-hidden="true" focusable="false"` ; classes internes `papier` (remplissage = fond) et `accent` (remplissage ou trait = accent).

- [ ] **Étape 1 : compléter `test_parcours`**

```bash
  assert_count "$fr" 'class="illustration"' 8
  assert_not_contains "$fr" '<style'
  assert_contains "$OUT/css/site.css" 'position: sticky'
  local hex
  hex="$(grep -l '#[0-9a-fA-F]\{3,6\}' "$ROOT"/assets/parcours/*.svg || true)"
  [ -z "$hex" ] || fail "parcours : couleur en dur dans $hex"
```

et un test `test_parcours_illustration_manquante` sur le modèle de la tâche 1 : `prepare`, supprimer `$dir/assets/parcours/ia.svg`, attendre l'échec avec `parcours : illustration manquante`.

- [ ] **Étape 2 : lancer les tests** — attendu : FAIL sur les nouvelles assertions.

- [ ] **Étape 3 : créer les 7 SVG** à partir des groupes de `2026-12-04-parcours-esquisses.svg` (mêmes tracés, recentrés) : `viewBox="-70 -60 140 120"`, `#22201c` → `currentColor`, `#f7f4ee` → `class="papier"`, `#b23a2b` → `class="accent"` (ou `class="accent-trait"` pour les tracés de l'écran du développeur). Aucun `style`, aucun `<style>`, aucun commentaire.

- [ ] **Étape 4 : insérer les SVG** dans le gabarit : `resources.Get (printf "parcours/%s.svg" .id)` ; si `nil` → `errorf "parcours : illustration manquante (%s)" .id` ; sinon sortie de `.Content | safeHTML` après ajout des attributs `class`/`aria-hidden`/`focusable` sur la balise `<svg` (`replace` sur la première occurrence).

- [ ] **Étape 5 : CSS** dans `static/css/site.css`, section « Parcours » :
  - `.illustration { color: var(--texte); }`, `.illustration .papier { fill: var(--fond); }`, `.illustration .accent { fill: var(--accent); }`, `.illustration .accent-trait { stroke: var(--accent); }`.
  - À partir de `48rem` : `.chapitre` en grille `12rem 1fr` ; `.chapitre__image` `position: sticky; top: 2rem; align-self: start;`. En dessous : une colonne, dessin de 8rem au-dessus du texte.
  - Ligne de frise : bordure gauche en `var(--pointilles)` sur la colonne texte, pastille en `var(--accent)` par chapitre.

- [ ] **Étape 6 : lancer `bash tests/run.sh`** — attendu : tout PASS.

- [ ] **Étape 7 : commit** — `git commit -m "feat: illustrations SVG et défilement de la frise Parcours"`.

### Tâche 3 : certifications et lien depuis l'accueil

**Files :**
- Modify : `data/parcours.yaml`, `layouts/parcours/page.html`, `layouts/home.html`, `i18n/fr.toml`, `i18n/en.toml`, `static/css/site.css`, `tests/run.sh`

**Interfaces :**
- Produces : `data/parcours.yaml` → `certifications.visibles` (liste de `{nom, organisme, annee}` ; `annee` peut valoir `{fr: "en cours", en: "in progress"}`) et `certifications.themes` (liste de `{titre: {fr, en}, liste: [{nom, organisme, annee}]}`). Contenu exact : section « Certifications » de la spec (ITIL v3 absente, ICAgile en une ligne).
- Produces : clés i18n `certifs_titre`, `certifs_autres`, `lien_parcours` (« Parcours » / « Journey »).

- [ ] **Étape 1 : compléter les tests**

```bash
  # dans test_parcours
  assert_count "$fr" 'class="certif"' 7
  assert_count "$fr" '<details' 8
  assert_contains "$fr" 'ISO 42001'
  assert_not_contains "$fr" 'ITIL v3'
  assert_count "$fr" 'ICAgile' 1
  # dans test_tuiles (accueil)
  assert_contains "$OUT/fr/index.html" 'href="/fr/parcours/"'
  assert_contains "$OUT/en/index.html" 'href="/en/journey/"'
```

(dans `test_tuiles`, utiliser la variable de sortie de ce test.)

- [ ] **Étape 2 : lancer les tests** — attendu : FAIL sur ces assertions.

- [ ] **Étape 3 : données, gabarit, CSS** : bloc `<section class="certifications">` après la frise, 7 `<li class="certif">`, puis `<details>` `certifs_autres` avec un `<h3>` par thème. Accueil : lien `<a class="entete__lien" href="{{ (site.GetPage "/parcours").RelPermalink }}">` à côté du lien LinkedIn (la page EN est `/journey` : utiliser `site.GetPage` avec le chemin propre à la langue, ou une recherche par `translationKey`).

- [ ] **Étape 4 : lancer `bash tests/run.sh`** — attendu : tout PASS.

- [ ] **Étape 5 : commit** — `git commit -m "feat: certifications et lien Parcours depuis l'accueil"`.

### Tâche 4 : garde-fous et vérification

- [ ] **Étape 1 :** ajouter à `tests/.liste-privee` (non versionné) : le nom du client actuel, les deux noms de famille des références, le numéro de téléphone tel qu'écrit dans le CV, les adresses e-mail, le nom de la rue. Demander à Geoffrey d'ajouter les mêmes mots au secret GitHub `DENYLIST` (il le fait lui-même).
- [ ] **Étape 2 :** `bash tests/run.sh` — attendu : `test_fuites` PASS sans le message « liste privée absente », tout PASS.
- [ ] **Étape 3 :** `hugo server`, puis dans le navigateur intégré : `/fr/parcours/` et `/en/journey/` en largeur bureau (dessin collant pendant le défilement d'un chapitre), en 375 px (une colonne), en mode sombre (dessins lisibles). Corriger, relancer les tests, commiter si besoin.
- [ ] **Étape 4 :** montrer la page à Geoffrey et attendre son accord avant `git push` et l'ouverture de la pull request (la fusion publie le site).
