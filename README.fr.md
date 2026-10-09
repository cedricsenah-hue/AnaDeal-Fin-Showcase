<p align="center">
  <img src="assets/banner.png" alt="AnaDeal Fin, des PDF financiers aux données vérifiées et prêtes à analyser" width="100%">
</p>

<p align="center">
  <a href="README.md">English</a> · <b>Français</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/statut-prototype%20V0.2-E0A83A?style=flat-square" alt="Statut : prototype V0.2">
  <img src="https://img.shields.io/badge/Python-3.10%2B-0B1626?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Streamlit-application%20web-0B1626?style=flat-square&logo=streamlit&logoColor=white" alt="Streamlit">
  <img src="https://img.shields.io/badge/pandas-donn%C3%A9es-0B1626?style=flat-square&logo=pandas&logoColor=white" alt="pandas">
  <img src="https://img.shields.io/badge/OpenCV-d%C3%A9tection%20de%20tableaux-0B1626?style=flat-square&logo=opencv&logoColor=white" alt="OpenCV">
  <img src="https://img.shields.io/badge/Excel-export%20en%20formules-0B1626?style=flat-square" alt="Excel">
  <img src="https://img.shields.io/badge/code%20source-priv%C3%A9-5B6B80?style=flat-square" alt="Code source privé">
</p>

# AnaDeal Fin

**AnaDeal Fin est un projet personnel : une application d'analyse financière qui transforme les liasses fiscales françaises (PDF) en données structurées et vérifiées, en contrôles de cohérence, en premiers indicateurs financiers et en modèle Excel piloté par des formules.**

Elle automatise la partie répétitive de l'analyse financière (ressaisie des chiffres, vérification des totaux) tout en laissant la main à l'analyste : chaque montant est relié à sa source, et toute lecture incertaine est signalée plutôt que devinée.

> **Ce qui fonctionne aujourd'hui :** lecture des liasses en PDF natif (formulaires 2050 à 2053), rattachement aux codes Cerfa, 24 contrôles de cohérence, indicateurs, export Excel.
> **Ce qui est expérimental :** les PDF scannés (OCR). **Ce qui est prévu :** tout ce qui figure dans la [feuille de route](#feuille-de-route).

---

## Sommaire
[Proposition de valeur](#proposition-de-valeur) · [Le problème métier](#le-problème-métier) · [Fonctionnalités](#fonctionnalités-développées) · [Captures d'écran](#captures-décran) · [Exemple de processus](#exemple-de-processus-danalyse) · [Technologies](#technologies-utilisées) · [Architecture](#architecture-simplifiée) · [État actuel](#état-actuel-du-développement) · [Feuille de route](#feuille-de-route) · [Le développeur](#présentation-du-développeur) · [Contact](#contact)

---

## Proposition de valeur

| Pour l'analyste | Ce qu'apporte AnaDeal Fin |
|---|---|
| **Rapidité** | Les montants des quatre principaux formulaires de la liasse sont lus automatiquement au lieu d'être ressaisis. |
| **Fiabilité** | 24 contrôles de cohérence comptable s'exécutent avant tout calcul. Un chiffre mal lu fait échouer un total et se repère aussitôt. |
| **Traçabilité** | Chaque montant est relié à son code officiel et à sa page, et surligné sur le document d'origine. |
| **Maîtrise** | Les lectures incertaines sont signalées, affichées à côté de l'extrait du PDF et corrigeables ; tout se recalcule immédiatement. |
| **Livrable exploitable** | L'export Excel fonctionne entièrement en formules : modifiez une donnée, et le bilan, le compte de résultat, les contrôles et les ratios se mettent à jour. |

## Le problème métier

En analyse crédit, en crédit‑bail, en Transaction Services ou en Corporate Finance, les premières heures d'un dossier sont souvent consacrées à un travail à faible valeur ajoutée : ressaisir les états financiers depuis un PDF, reconstruire le bilan et le compte de résultat, puis vérifier que les totaux tombent juste.

En France, les entreprises déposent leurs comptes sur des formulaires fiscaux normalisés, la liasse fiscale. Chaque ligne y porte un code officiel à deux caractères (par exemple **FL** pour le chiffre d'affaires net, **DL** pour les capitaux propres, **HN** pour le résultat). AnaDeal Fin s'appuie sur ces codes comme sur des ancres : une fois un montant rattaché à son code, il peut être classé, contrôlé et analysé de façon homogène, quels que soient l'entreprise et le logiciel comptable qui a produit le PDF.

## Fonctionnalités développées

**Extraction documentaire**

* Import de fichiers PDF financiers.
* Repérage automatique des formulaires 2050 (actif), 2051 (passif), 2052 et 2053 (compte de résultat).
* Lecture des PDF natifs à partir de leur texte, avec les coordonnées de chaque mot.
* Détection des traits des tableaux et construction d'une **grille de cellules virtuelles** : chaque page devient un tableau, comme une feuille Excel.

**Rattachement, contrôles et analyse**

* Chaque montant est rattaché à son code Cerfa, avec des garde‑fous (ordre officiel des codes, signalement des lectures douteuses).
* 24 contrôles de cohérence : sous‑totaux, totaux, *actif = passif*, *résultat du bilan = résultat du compte de résultat*.
* Écran de validation : l'analyste peut vérifier et corriger chaque montant extrait.
* Indicateurs : chiffre d'affaires, EBE, marges, résultat net, capitaux propres, dette financière nette, levier, BFR en jours de chiffre d'affaires.

**Export Excel**

* Classeur généré avec des formules actives, sans résultat figé.
* Onglets : données de la liasse (saisies modifiables), table de correspondance, bilan et compte de résultat normalisés, contrôles, indicateurs clés et pages PDF quadrillées.
* Une seule table de correspondance (code Cerfa vers poste normalisé), partagée par l'application et par le classeur.

**Expérimental : PDF scannés (OCR)**

* La lecture des documents scannés est en cours de développement, d'abord avec Tesseract, puis avec une intégration d'Apple Vision sur macOS.
* Les premiers essais sur une liasse scannée ont permis de reconnaître les formulaires et le quadrillage, mais la lecture des montants et leur rattachement aux codes Cerfa **ne sont pas encore fiables**. Cette fonctionnalité n'est pas présentée comme validée.

## Captures d'écran

> Toutes les captures proviennent de l'application réelle, exécutée en local sur une **liasse entièrement fictive** créée pour cette vitrine (*SAS ALPHA DEMO INDUSTRIE*, société et montants inventés). Aucune donnée d'entreprise réelle n'est publiée. Voir [docs/demo-data-notice.md](docs/demo-data-notice.md).

**1. Lecture de la liasse**

<img src="assets/extraction.png" alt="Écran d'extraction avec les montants rattachés aux codes Cerfa et surlignés sur le PDF">


① Formulaires repérés automatiquement · ② Nombre de montants à vérifier · ③ Montants rattachés à leur code Cerfa, modifiables · ④ Page d'origine avec chaque cellule lue surlignée (vert : lue et rattachée, orange : à vérifier)

**2. Contrôles de cohérence**

<img src="assets/checks.png" alt="24 contrôles de cohérence, tous réussis sur le fichier de démonstration">


① Synthèse des 24 contrôles · ② Chaque contrôle écrit avec les codes Cerfa (ex. `GG = FR-GF`) · ③ Résultat, avec une tolérance liée à l'arrondi de chaque ligne à l'euro

**3. Indicateurs et export Excel**

<img src="assets/dashboard.png" alt="Indicateurs financiers clés calculés depuis la liasse">


① EBE et marge · ② Levier (dette nette / EBE) · ③ Téléchargement du modèle Excel en formules

**4. Modèle Excel en formules**

<img src="assets/excel-model.png" alt="Onglet compte de résultat normalisé du classeur exporté, avec sa formule SUMIFS">


Onglet « CR » du classeur exporté. La cellule sélectionnée affiche la vraie formule : elle additionne les lignes de la liasse via la table de correspondance commune. Valeurs affichées après recalcul.

**5. Quadrillage libre de n'importe quelle page**

<img src="assets/grid.png" alt="Page PDF transformée en grille de cellules et sa vue tableur">


① Cellules détectées sur la page · ② Vue tableur de la même page, exportable en CSV · ③ Méthode de détection (traits du tableau ou alignement du texte)

## Exemple de processus d'analyse

<img src="assets/workflow.png" alt="Chaîne de traitement : PDF financier, extraction, rattachement Cerfa, contrôles, indicateurs, export Excel">

1. **Import** de la liasse au format PDF.
2. **Extraction** : les formulaires sont repérés, chaque page devient une grille de cellules.
3. **Rattachement** : chaque montant est relié à son code Cerfa et à un poste normalisé.
4. **Contrôles** : 24 vérifications valident la lecture. Tout montant douteux est signalé.
5. **Validation** : l'analyste compare les montants signalés avec l'extrait du PDF et les corrige si besoin.
6. **Indicateurs** : marges, dette, levier et BFR sont calculés.
7. **Export** : le modèle Excel est téléchargé, prêt pour les retraitements et les projections.

Sur la liasse fictive de démonstration : 4 formulaires repérés, 98 montants lus, 24 contrôles sur 24 réussis, aucun montant à vérifier.

## Technologies utilisées

| Domaine | Outils |
|---|---|
| Langage et interface | Python, Streamlit |
| Données | pandas, NumPy |
| Lecture des PDF | pdfplumber (texte et coordonnées), pypdfium2 (rendu des pages) |
| Détection des tableaux | OpenCV, Pillow |
| OCR (expérimental) | Tesseract via pytesseract, Apple Vision via PyObjC sur macOS |
| Livrables | Classeurs Excel générés avec openpyxl |

## Architecture simplifiée

```text
app.py                      Interface Streamlit (extraction, contrôles, indicateurs, quadrillage libre)
engine/
├── pdf_grid.py             Lecture des PDF, détection des traits, grille de cellules virtuelles
├── cerfa.py                Repérage des formulaires et rattachement des montants aux codes Cerfa
├── controls.py             Contrôles de cohérence et indicateurs financiers
└── excel_export.py         Classeur Excel piloté par des formules
data/
└── cerfa_mapping.csv       Référentiel unique : code Cerfa, libellé, poste normalisé
```

Choix de conception : chaque règle est écrite une seule fois (les contrôles sont des expressions de codes Cerfa, réutilisées en Python et en formules Excel), la table de correspondance est l'unique source de vérité, et l'outil **signale plutôt qu'il ne devine**. Le code source est conservé dans un dépôt privé.

## État actuel du développement

| Composant | Statut |
|---|---|
| Liasses en PDF natif, formulaires 2050 à 2053 | ✅ Opérationnel |
| Rattachement aux codes Cerfa et 24 contrôles | ✅ Opérationnel |
| Vérification et correction des montants extraits | ✅ Opérationnel |
| Indicateurs comptables (EBE, dette nette, BFR) | ✅ Opérationnel |
| Export Excel en formules | ✅ Opérationnel |
| PDF scannés (OCR) | 🟠 Expérimental, pas encore fiable |
| EBITDA ajusté, dette nette retraitée, BFR normatif | 🔲 Prévu (V0.3) |

Tests réalisés : une liasse fictive construite pour cette vitrine (98 montants, 24 contrôles sur 24) et une liasse réelle en PDF natif, restée confidentielle (formulaires reconnus, 94 montants extraits, classeur Excel généré et ouvert sur macOS). L'application fonctionne en local ; elle n'est pas déployée en ligne.

## Feuille de route

**V0.2 · Prototype actuel**

* Extraction des liasses fiscales françaises (PDF natifs).
* Contrôles de cohérence.
* Export Excel.
* OCR expérimental pour les PDF scannés.

**V0.3 · Retraitements financiers** *(prévu)*

* EBITDA ajusté (quality of earnings).
* Dette nette retraitée (éléments assimilés à de la dette).
* BFR normatif.
* Retraitements documentés et validés par l'analyste.
* Extension à d'autres formulaires et annexes.

**Évolutions futures** *(non disponibles aujourd'hui)*

* Import de comptes annuels non structurés.
* États financiers consolidés et internationaux.
* Modélisation financière dynamique, prévisions et scénarios.
* Valorisation d'entreprises.
* Modules spécialisés Crédit, Crédit‑bail et Transaction Services.
* Tableaux de bord pédagogiques pour les non‑spécialistes.
* Assistant IA d'aide à l'analyse et à la vérification.

## Présentation du développeur

**Cédric SENAH · Finance Guy**

Master en finance (Montpellier Business School). Parcours en analyse financière et en risque de crédit, avec une expérience du financement d'entreprises et du crédit‑bail. AnaDeal Fin est né de cette expérience : les mêmes étapes manuelles répétées à chaque dossier, et la conviction qu'elles peuvent être automatisées sans renoncer à la rigueur, à la traçabilité ni au jugement de l'analyste.

Le projet associe une expertise métier (lecture des liasses, cohérence comptable, analyse crédit et transactionnelle) au développement Python, à la structuration des données et à la conception d'un outil pensé pour ses utilisateurs.

## Contact

* LinkedIn : [cédric-senah](https://www.linkedin.com/in/c%C3%A9dric-senah-061407206)
* E‑mail : [cedric.senah@gmail.com](mailto:cedric.senah@gmail.com)
* GitHub : [cedricsenah-hue](https://github.com/cedricsenah-hue)

---

<sub>AnaDeal Fin est un projet personnel en cours de développement, et non un produit ou une société commerciale. Toutes les données présentées dans ce dépôt sont fictives. Les numéros de formulaires et les codes de lignes Cerfa sont des références publiques de l'administration fiscale française ; aucun logo officiel n'est utilisé.</sub>
