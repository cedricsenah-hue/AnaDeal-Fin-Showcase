<p align="center">
  <img src="assets/banner-fr.jpg" alt="AnaDeal, analyse et valorisation : des états financiers à la note d'analyse et de valorisation" width="100%">
</p>

<p align="center">
  <a href="README.md">English</a> · <b>Français</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/statut-en%20d%C3%A9veloppement%20(V0.3)-C9A227?style=flat-square" alt="Statut : en développement, V0.3">
  <img src="https://img.shields.io/badge/Python-3.13-0B1422?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Streamlit-application%20web-0B1422?style=flat-square&logo=streamlit&logoColor=white" alt="Streamlit">
  <img src="https://img.shields.io/badge/tests-186%20automatis%C3%A9s-0B1422?style=flat-square" alt="186 tests automatisés">
  <img src="https://img.shields.io/badge/traitement-100%25%20local-0B1422?style=flat-square" alt="Traitement 100 % local">
  <img src="https://img.shields.io/badge/code%20source-priv%C3%A9-5B6B80?style=flat-square" alt="Code source privé">
</p>

# AnaDeal

**AnaDeal est une application d'analyse financière et de valorisation. Elle lit les états financiers d'une entreprise, les contrôle, les analyse, les compare à son secteur et au marché, valorise l'entreprise, puis rédige le tout sous forme de livrables professionnels : un modèle Excel, une présentation PowerPoint et une note d'analyse A4.**

C'est un projet professionnel que je construis seul, **Cédric Senah**. L'idée vient de mon expérience en analyse financière : les premières heures de chaque dossier partent dans la ressaisie des comptes, la reconstruction des mêmes tableaux et la vérification des totaux, avant que la vraie réflexion commence. AnaDeal automatise cette partie et laisse le jugement à l'analyste.

> **Pour qui.** D'abord pour les **étudiants et jeunes diplômés en finance** qui veulent apprendre et pratiquer l'analyse financière et la valorisation sur des comptes au format réel : chaque étape est visible, chaque chiffre reste une formule vivante dans Excel, et le commentaire rédigé explique le raisonnement. Ensuite, un jour, pour les **professionnels** : analystes crédit et leasing, transaction services, corporate finance, experts‑comptables et investisseurs.

---

## Sommaire
[Ce que fait AnaDeal](#ce-que-fait-anadeal) · [Captures](#captures) · [Fonctionnement](#fonctionnement) · [Principes](#principes-de-conception) · [Technologies](#technologies) · [État](#état-actuel) · [Feuille de route](#feuille-de-route) · [Qui suis-je](#qui-suis-je) · [Contact](#contact)

---

## Ce que fait AnaDeal

| Étape | Ce que fait AnaDeal |
|---|---|
| **Lire** | Lit les liasses fiscales, les états financiers les plus normalisés pour les PME françaises (formulaires 2050 à 2053 et 2033 du régime simplifié), natives ou scannées, sur l'exercice et l'exercice précédent. Les rapports annuels en format libre sont la prochaine étape. |
| **Contrôler** | Relie chaque montant à sa ligne source, puis vérifie les sous‑totaux, l'égalité actif = passif et le résultat avant tout calcul. Un montant non lu reste *n.d.*, jamais un zéro silencieux. |
| **Analyser** | Soldes intermédiaires de gestion avec EBE et EBITDA distincts, bilan fonctionnel, BFR (DSO, DIO, DPO, cycle de conversion du cash), dette nette et dette nette ajustée, passage de l'EBITDA au flux de trésorerie, qualité des résultats, ratios. |
| **Comparer** | Situe l'entreprise dans les quartiles de son secteur (données Banque de France par code NAF), utilise les bêtas sectoriels et les données de marché (taux BCE, prime de risque Damodaran), chaque donnée datée et sourcée. Récupère la fiche d'identité publique de l'entreprise (siège, forme juridique, dirigeants, comptes déposés) dans le répertoire officiel. |
| **Valoriser** | Multiples d'EBITDA, DCF sur cinq ans avec table de sensibilité, actif net comptable en plancher, et fourchette de valeur des titres. |
| **Livrer** | Un modèle Excel en formules (15 onglets), une présentation PowerPoint de 17 diapositives et une note d'analyse A4 en PDF, avec un commentaire rédigé pour chaque section : messages clés, points de vigilance et diligences recommandées. |

## Captures

> Tous les visuels ci‑dessous viennent de l'application réelle, exécutée en local sur une **société fictive** (*SAS ALPHA DEMO INDUSTRIE* : nom, chiffres et fiche d'identité inventés). Aucune donnée d'entreprise réelle n'est publiée. Voir [docs/demo-data-notice.md](docs/demo-data-notice.md).

<table>
<tr>
<td width="38%" valign="top">

**Écran d'ouverture**

<img src="assets/opening.gif" alt="Animation d'ouverture : la pièce AnaDeal tourne en 3D, accroche la lumière, puis le nom apparaît">

</td>
<td width="62%" valign="top">

**Accueil : on dépose un document, tout le reste est local**

<img src="assets/home.jpg" alt="Page d'accueil avec la pièce AnaDeal, la zone de dépôt et les quatre étapes">

</td>
</tr>
</table>

**Tableau de bord : l'entreprise au premier coup d'œil**

<img src="assets/dashboard.jpg" alt="Tableau de bord : fiche d'identité, comptes déposés au greffe, indicateurs clés, activité, fourchette de valorisation, position sectorielle, messages clés et points de vigilance">

Fiche d'identité et comptes déposés · six indicateurs clés · activité et marges · fourchette de valeur par méthode · position dans les quartiles du secteur · messages clés et points de vigilance.

**Livrables**

<img src="assets/deliverables.jpg" alt="Livrables : présentation PowerPoint, note d'analyse A4 en PDF et modèle Excel">

Couverture et intercalaires sombres, pages de contenu claires, Times New Roman partout. Chaque section présente son tableau, son graphique et la lecture de l'analyste.

## Fonctionnement

<img src="assets/workflow-fr.jpg" alt="Chaîne de traitement : états financiers, lecture et contrôles, analyse financière, référentiels, valorisation, livrables">

## Principes de conception

- **Signaler, jamais deviner.** Un montant non lu vaut *n.d.*, et tout indicateur qui en dépend affiche *n.d.* lui aussi. Une case vide sur le formulaire est enregistrée comme une case vide, ce qui n'est pas la même chose.
- **Tout est traçable.** Chaque chiffre garde le lien vers son formulaire, son code de ligne et sa page ; chaque donnée de marché garde sa source et sa date.
- **Des formules, pas de chiffres en dur.** Le modèle Excel se recalcule quand une saisie change ; les paramètres sont regroupés dans un onglet d'hypothèses. Ses valeurs sont comparées à celles de LibreOffice dans les tests.
- **Calcul exact.** Arithmétique décimale avec arrondis explicites, comme en comptabilité.
- **Confidentiel par construction.** Les documents sont lus sur le poste de l'analyste (OCR local). Seules des données publiques sont interrogées (taux de marché, statistiques sectorielles, et le numéro SIREN quand l'utilisateur demande la fiche d'identité). Aucun document financier n'est envoyé à un service ou à une IA externe.
- **Un commentaire rédigé par règles.** L'analyse écrite est produite par des règles explicites et testées à partir des chiffres calculés : le même dossier donne toujours le même texte.

## Technologies

| Domaine | Outils |
|---|---|
| Langage et interface | Python 3.13, Streamlit, Altair |
| Données et calculs | pandas, arithmétique décimale, contrat de données versionné entre lecture et analyse |
| Lecture des documents | pdfplumber, pypdfium2, OpenCV, Tesseract (modèle local), Apple Vision sur macOS |
| Livrables | openpyxl (Excel en formules), python‑pptx (PowerPoint), reportlab (PDF) |
| Données publiques | API de données de la BCE, jeux de données Damodaran, fascicules sectoriels de la Banque de France, API Recherche d'entreprises |
| Qualité | 186 tests automatisés : lecture, contrôles, moteur financier, livrables, données de marché, interface |

Le code source est conservé dans un dépôt privé.

## État actuel

| Composant | État |
|---|---|
| Liasses PDF natives, formulaires 2050 à 2053 et 2033, exercice et exercice précédent | ✅ Opérationnel |
| Liasses scannées (OCR local) | 🟡 Opérationnel sur les fichiers testés, en cours de fiabilisation |
| Contrôles de cohérence, revue et correction des montants | ✅ Opérationnel |
| Analyse financière : SIG, EBE et EBITDA, BFR, dette nette, cash, QoE, ratios | ✅ Opérationnel |
| Comparaison sectorielle, bêtas sectoriels, données de marché | ✅ Opérationnel |
| Valorisation : multiples, DCF avec sensibilité, actif net comptable | ✅ Opérationnel |
| Modèle Excel, présentation PowerPoint, note d'analyse PDF | ✅ Opérationnel |
| Rapports annuels et états financiers en format libre | 🔲 Prévu |

L'application tourne en local sur macOS ; elle n'est pas déployée en ligne. Elle a été testée sur un dossier fictif et sur plusieurs liasses réelles, qui restent confidentielles.

## Feuille de route

**Prochaines étapes**
- Formulaire des immobilisations (2054) pour lire les investissements réels.
- Rapports annuels et comptes annuels en format libre, pas seulement les liasses.
- Tendances sur plusieurs exercices et projections avec scénarios.

**Pour les étudiants et jeunes diplômés**
- Un mode guidé qui explique chaque indicateur et chaque étape de la valorisation.
- Interface et livrables en anglais.

**Pour les professionnels, un jour**
- Déploiement en ligne avec comptes sécurisés.
- Modules dédiés au crédit, au leasing et aux transaction services.
- Comptes consolidés et états financiers internationaux.

## Qui suis-je

**Cédric SENAH · Finance Guy**

Master en finance de Montpellier Business School (Programme Grande École), avec une expérience en analyse financière et en financement des entreprises. Je construis AnaDeal seul, de la lecture des comptes jusqu'au design des livrables, pour réunir ce que je connais du métier d'analyste et ce que le code peut lui apporter : la vitesse et la constance, sans renoncer à la rigueur, à la traçabilité ni au jugement.

## Contact

- LinkedIn : [cédric-senah](https://www.linkedin.com/in/c%C3%A9dric-senah-061407206)
- E‑mail : [cedric.senah@gmail.com](mailto:cedric.senah@gmail.com)
- GitHub : [cedricsenah-hue](https://github.com/cedricsenah-hue)

---

<sub>AnaDeal est un projet professionnel personnel en développement, ni un produit commercial ni une société. Toutes les données présentées dans ce dépôt sont fictives. Les numéros de formulaires et codes de lignes sont des références publiques de l'administration fiscale ; les données de la Banque de France, de la BCE et de Damodaran sont citées comme sources et ne sont pas redistribuées ici. Aucun logo officiel n'est utilisé.</sub>
