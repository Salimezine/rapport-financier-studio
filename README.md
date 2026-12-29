# 📊 Rapport Financier Studio

Application web **100 % client-side** (HTML / CSS / JS vanilla, aucun serveur) qui transforme un
fichier **Excel (`.xlsx`, `.xls`), CSV (`.csv`) ou PDF (`.pdf`)** d'états financiers / balance en un
**rapport financier autonome (single-file HTML)** avec onglets et impression **A4 / PDF**.

> Ouvrez simplement `index.html` dans un navigateur — rien à installer, aucune donnée n'est envoyée
> sur un serveur (tout reste dans le navigateur, y compris en `localStorage`).

## ✨ Fonctionnalités

### Import
| Source | Mécanisme |
|---|---|
| **Excel / CSV** | [SheetJS](https://sheetjs.com/) (CDN) — détection automatique des feuilles et des colonnes **Compte / Libellé / N / N-1**, mapping manuel si besoin, exclusion des lignes de sous-totaux |
| **PDF** | [pdf.js](https://mozilla.github.io/pdf.js/) (CDN) — extraction du texte **avec les positions des cellules** (colonnes repérées par coordonnée X, fiable même quand un montant contient la référence de note : `13 (26 960,872)`), détection automatique des **métadonnées** (société, matricule fiscal, adresse, date de clôture, devise, millésimes N / N-1) et **import en un clic** ⚡ |

### Import PDF en un clic ⚡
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
- **Contrôle d'équilibre automatique** : `Actif = Passif`, puis `Actif = Passif + Résultat` — badge ✔/✘ en direct.
- **Décimales adaptatives** : l'affichage suit la précision des données (2 pour l'EUR, 3 pour les millimes…)
  pour que le total affiché soit toujours égal à la somme des lignes.

### Rapport généré
- **Onglets gérables** : renommer, réordonner (↑ ↓), masquer (œil), supprimer, et **ajouter des onglets
  personnalisés** (titre + contenu). Les onglets masqués n'apparaissent ni à l'écran ni à l'impression.
- Onglets de base : Couverture · Sommaire · Présentation · Bilan · État de résultat · Flux de trésorerie · Notes & Rapport
- **Couverture enrichie** : société, adresse, **matricule fiscal**, **date de clôture**, période, devise, équilibre.
- **Images embarquées** : logo, signature, scan… insérés en `data-URI` (rien ne casse, tout s'imprime).

### Raw HTML
- Deux vues : **Aperçu en live** (iframe) et **Code HTML Raw** (éditeur).
- Boutons : **Copier Raw**, **Télécharger `.html`**, **Appliquer Raw**, **Régénérer**.
- Le HTML généré est **complet** (`<!doctype html>…`), **CSS/JS inline**, toutes les saisies sont
  échappées (`escapeHtml`), et il inclut `@page A4` + `@media print` (tous les onglets imprimés,
  en-têtes de table répétés, sauts de page).

## 🚀 Utilisation

1. Ouvrir `index.html` dans Chrome / Edge / Firefox.
2. 📂 **Importer Excel / CSV** ou 📄 **Importer PDF** (ou 🧪 **Exemple** pour un jeu de données équilibré).
3. PDF : cliquer **⚡ Import automatique** — société, matricule fiscal, période et colonnes sont détectés,
   puis les comptes (ou les rubriques d'état) sont importés. Excel/CSV : vérifier le mapping → **Construire les données**.
4. Vérifier l'équilibre, les rubriques / sous-titres, les onglets et les métadonnées.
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
