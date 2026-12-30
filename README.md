# 📊 BS Conseil — Rapport financier

Application du cabinet **BS Conseil** — dépôt officiel : **bs-conseil/bsconseil** ·
site : https://bs-conseil.github.io/bsconseil/

Application web **100 % client-side** (HTML / CSS / JS vanilla, aucun serveur) qui transforme un
fichier **Excel (`.xlsx`, `.xls`), CSV (`.csv`) ou PDF (`.pdf`)** d'états financiers / balance en un
**rapport financier autonome (single-file HTML)** avec onglets et impression **A4 / PDF**.

> Ouvrez simplement `index.html` dans un navigateur — rien à installer, aucune donnée n'est envoyée
> sur un serveur (tout reste dans le navigateur, y compris en `localStorage`).

## ✨ Fonctionnalités

### Import
| Source | Mécanisme |
|---|---|
| **Excel / CSV** | [SheetJS](https://sheetjs.com/) (CDN) — **100 % automatique** : feuille, ligne d'en-tête et colonnes **Compte / Libellé / N / N-1** détectés seuls, lignes construites à l'import, millésimes (2026 / 2025) repris pour les libellés de période. Mapping manuel possible dans **⚙️ Réglages avancés** (replié), exclusion des lignes de sous-totaux |
| **PDF** | [pdf.js](https://mozilla.github.io/pdf.js/) (CDN) — extraction du texte **avec les positions des cellules** (colonnes repérées par coordonnée X, fiable même quand un montant contient la référence de note : `13 (26 960,872)`), détection automatique des **métadonnées** (société, matricule fiscal, adresse, date de clôture, devise, millésimes N / N-1) et **import en un clic** ⚡ |

### Import PDF en un clic ⚡
- **Tout est automatique** : déposer le PDF → texte extrait → **⚡ import automatique exécuté seul**
  (société, matricule, période, colonnes, comptes des notes ou rubriques des états) → **rapport
  généré**. Un simple « OK » remplace les données précédentes si le fichier change ; réimporter le
  même PDF ne duplique rien.
- **Choix des pages du PDF** : après l'import, les **vignettes des pages** apparaissent → clique pour
  cocher celle(s) à recopier (Bilan original, rapport signé…), choisis l'onglet, **➕ Ajouter les pages
  cochées**. La page est recopiée en image nette (A4) et devient une **page imprimée à part** dans l'onglet.
- **⚡ Import automatique** : société, matricule fiscal, clôture, colonnes N / N-1, puis comptes des
  notes (ou rubriques des états en repli). **📇 Comptes** / **📊 États** pour choisir la source.
| Bouton | Rôle |
|---|---|
| **⚡ Import automatique** | Détecte l'en-tête + les colonnes, puis importe les **comptes détaillés des notes** (dé-dupliqués par numéro de compte) ; à défaut, les **rubriques des états** (Bilan / État de résultat) |
| **📇 Comptes (notes)** | Force la source « comptes » |
| **📊 États (Bilan / Résultat)** | Force la source « états » — jamais les deux en même temps (double comptage signalé) |

Le repli manuel reste disponible : affectation ligne par ligne, ajout rapide, saisie manuelle pour un PDF scanné.

### Traitement
- **Plans comptables intégrés** : `PCG Tunisie` (défaut) ou `PCG France`, commutables, puis éditables à la main.
- **Rubriques + sous-titres** : chaque rubrique possède un champ *Sous-titre* (ex. « Actifs courants »)
  qui devient un **en-tête de groupe avec sous-total automatique** dans le rapport.
- **Agrégation par préfixes de comptes** la plus longue possible, éditables (ajout / suppression / drapeau « trésorerie »).
- **Édition avant export** : table de données éditable ligne à ligne, ajout rapide multi-lignes.
- **Contrôle d'équilibre manuel** : les totaux (Actif, Passif, Résultat) sont affichés **tels quels,
  sans aucun calcul automatique** — vous saisissez vous-même l'*Écart constaté* (0 si équilibré) et le
  badge ✔/✘ ainsi que le rapport suivent votre saisie.
- **Décimales adaptatives** : l'affichage suit la précision des données (2 pour l'EUR, 3 pour les millimes…)
  pour que le total affiché soit toujours égal à la somme des lignes.
- **Accessibilité & confort (UI/UX)** : anneau de focus visible, `aria-label` sur tous les boutons
  icône, `label[for]` sur les champs, zones de clic ≥ 24 px, régions `aria-live` pour le statut et les
  notifications, texte ≥ 12 px, `prefers-reduced-motion` respecté.

### Rapport généré
- **Onglets gérables** : renommer, réordonner (↑ ↓), masquer (œil), supprimer, et **ajouter des onglets
  personnalisés** (titre + contenu). Les onglets masqués n'apparaissent ni à l'écran ni à l'impression.
- Onglets de base : Couverture · Sommaire · Présentation · Bilan · État de résultat · Flux de trésorerie · Notes & Rapport
- **Couverture enrichie** : société, adresse, **matricule fiscal**, **date de clôture**, période, devise, équilibre.
- **Images embarquées** : logo, signature, scan… insérés en `data-URI` (rien ne casse, tout s'imprime).
- **Pages multiples par onglet** : bouton « ＋ Ajouter une page » sous chaque onglet → titre + texte
  (une ligne = un paragraphe). Chaque page devient une **page imprimée A4 à part** (`page-break-before`),
  avec son en-tête numéroté. Les pages se réordonnent (↑ ↓) et se suppriment (✕).
- **Duplication d'onglet** (⧉) : copie complète (contenu + pages + éditions) juste après l'original.

### ✏️ Édition en place de l'aperçu (WYSIWYG)
- Bouton **✏️ Éditer l'aperçu** (barre du haut) → tous les blocs du rapport deviennent modifiables
  **directement dans l'aperçu** : texte, titres, nombres des tableaux, légendes…
- **Images** : un clic sur une image en mode édition ouvre le sélecteur de fichier pour la remplacer.
- **✔ Valider** enregistre uniquement les blocs réellement touchés (les autres suivent toujours les
  données importées) · **✖ Annuler** rejette les modifications · **↺ Régénérer** reconstruit tout.
- Un badge **✏️ modifié ↺** apparaît sur l'onglet concerné : `↺` revient au contenu généré automatiquement.
- Sécurité : le HTML saisi est **assaini** (scripts, attributs `on*`, `javascript:` retirés ;
  les images `data:image` sont conservées).
- **Le Bilan, l'État de résultat et les autres onglets de base gardent leur structure découpée**
  (Actif / Passif / groupes / sous-totaux) : l'édition se fait par-dessus, sans casser les sections.

### Raw HTML (mode avancé ⚙️)
- **Interface simple par défaut** : seul l'**Aperçu** est affiché ; le code brut se cache derrière le
  bouton **⚙️ Avancé** (inutile pour un usage classique — l'édition se fait dans l'aperçu).
- Deux vues : **Aperçu en live** (iframe) et **Code HTML Raw** (éditeur).
- Boutons : **Copier Raw**, **Télécharger `.html`**, **Appliquer Raw**, **Régénérer**.
- Le HTML généré est **complet** (`<!doctype html>…`), **CSS/JS inline**, toutes les saisies sont
  échappées (`escapeHtml`), et il inclut `@page A4` + `@media print` (tous les onglets imprimés,
  en-têtes de table répétés, sauts de page).

## 🚀 Utilisation

1. Ouvrir `index.html` dans Chrome / Edge / Firefox.
2. 📂 **Importer Excel / CSV** ou 📄 **Importer PDF** — ou **glisser-déposer le fichier n'importe où
   sur la page** : c'est importé **et le rapport est généré directement**, sans cliquer.
   (🧪 **Exemple** charge un jeu de données équilibré.)
3. **Rien d'autre à faire pour Excel/CSV** : les colonnes et les lignes sont construites automatiquement
   (badge vert « N ligne(s) » + détail de la détection). Un réglage manuel reste possible dans
   **⚙️ Réglages avancés** (feuille, ligne d'en-tête, colonnes) si la détection se trompe.
   PDF : cliquer **⚡ Import automatique** — société, matricule fiscal, période et colonnes sont détectés,
   puis les comptes (ou les rubriques d'état) sont importés ; les **vignettes des pages** permettent de
   recopier n'importe quelle page du PDF dans un onglet.
4. Saisir l'écart d'équilibre constaté (aucun calcul automatique), vérifier les rubriques / sous-titres,
   les onglets et les métadonnées.
5. **Copier Raw** ou **Télécharger `.html`** → le fichier exporté est un site autonome.
6. **Imprimer / PDF** pour une sortie A4.

## 🛠️ Développement

Aucun build, aucune dépendance locale : ouvrir le fichier suffit.
Les seules dépendances sont les CDN (SheetJS + pdf.js) — un réseau est donc requis à l'ouverture.

```bash
# prévisualisation locale éventuelle
npx serve .        # ou : python -m http.server 8000
```

## 📄 Licence

MIT — à utiliser librement.
