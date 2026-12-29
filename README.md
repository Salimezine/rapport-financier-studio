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
| **PDF** | [pdf.js](https://mozilla.github.io/pdf.js/) (CDN) — extraction du texte ligne par ligne (regroupement par coordonnée Y), prévisualisation, affectation rapide **Bilan / État de résultat / Notes & Rapport / Manuel**, avec **saisie manuelle de secours** si le PDF est scanné |

### Traitement
- **Agrégation par rubrique** via des règles de préfixes de comptes entièrement éditables (ajout / suppression / drapeau « trésorerie »).
- **Édition avant export** : table de données éditable ligne à ligne, ajout rapide multi-lignes.
- **Contrôle d'équilibre automatique** : `Actif = Passif`, puis `Actif = Passif + Résultat` — badge ✔/✘ en direct.

### Rapport généré (7 onglets)
Couverture · Sommaire · Présentation · Bilan · État de résultat · Flux de trésorerie · Notes & Rapport

### Raw HTML
- Deux vues : **Aperçu en live** (iframe) et **Code HTML Raw** (éditeur).
- Boutons : **Copier Raw**, **Télécharger `.html`**, **Appliquer Raw**, **Régénérer**.
- Le HTML généré est **complet** (`<!doctype html>…`), **CSS/JS inline**, toutes les saisies sont
  échappées (`escapeHtml`), et il inclut `@page A4` + `@media print` (tous les onglets imprimés,
  en-têtes de table répétés, sauts de page).

## 🚀 Utilisation

1. Ouvrir `index.html` dans Chrome / Edge / Firefox.
2. 📂 **Importer Excel / CSV** ou 📄 **Importer PDF** (ou 🧪 **Exemple** pour un jeu de données équilibré).
3. Vérifier le mapping des colonnes → **Construire les données**.
4. Affecter les lignes du PDF (le cas échéant) → **Appliquer les affectations**.
5. Contrôler l'équilibre, éditer les métadonnées et les notes.
6. **Copier Raw** ou **Télécharger `.html`** → le fichier exporté est un site autonome.
7. **Imprimer / PDF** pour une sortie A4.

## 🛠️ Développement

Aucun build, aucune dépendance locale : ouvrir le fichier suffit.
Les seules dépendances sont les CDN (SheetJS + pdf.js) — un réseau est donc requis à l'ouverture.

```bash
# prévisualisation locale éventuelle
npx serve .        # ou : python -m http.server 8000
```

## 📄 Licence

MIT — à utiliser librement.
