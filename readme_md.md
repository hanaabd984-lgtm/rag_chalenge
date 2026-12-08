# 🏛️ Biens Culturels d'Algérie — Scraping & Chatbot RAG

Ce dépôt regroupe deux travaux réalisés dans le cadre du cours **Data Mining / Python (ENSSEA)** autour du patrimoine culturel algérien recensé sur Wikipédia (*List of cultural assets of Algeria*).

---

## 📁 Structure du projet

```text
├── README.md
├── .gitignore
├── challenge_1_scraping/
│   ├── DATA_MINING_F_EN.ipynb          # Notebook de scraping, nettoyage et analyse exploratoire
│   └── algeria_cultural_assets.csv     # Jeu de données extrait et catégorisé
└── challenge_2_rag_chatbot/
    └── Challenge_2_RAG_Chatbot.pdf     # Énoncé du Challenge 2 (Chatbot Q&R avec RAG)
```

---

## 📌 Challenge 1 : Scraping & Analyse des données

### 🎯 Objectif
Collecter de manière éthique et structurée la liste officielle des biens culturels d'Algérie depuis Wikipédia, puis analyser leur répartition géographique (par wilaya) et typologique.

### 🛠️ Méthodologie & Règles respectées
- **Respect de `robots.txt` & sobriété :** Vérification préalable des autorisations, identification via un `User-Agent`, pause entre les requêtes et mise en cache locale du fichier HTML (2 requêtes HTTP au total).
- **Extraction robuste (`BeautifulSoup`) :** Lecture des 48 tableaux par nom de colonne (`Monument`, `Type`, `Municipality`, `Coordinates`, `ID`), association dynamique à chaque wilaya via les balises `<h2>` et gestion des cellules fusionnées (`rowspan`).
- **Catégorisation & Analyse (`pandas`, `matplotlib`, `seaborn`) :** Classification par expressions régulières en grandes catégories patrimoniales (Antiquité, Islamique/Religieux, Nature/Parcs, Objets et œuvres d'art, etc.) et calcul d'indicateurs de concentration (indice de Gini).

### 📊 Principaux résultats
- **Concentration géographique :** Alger, Tlemcen et Oran arrivent en tête des biens recensés sur la page.
- **Catégories dominantes :** L'**Antiquité** constitue la catégorie la plus représentée, suivie du patrimoine **islamique/religieux** et des **sites naturels/parcs**.

---

## 🤖 Challenge 2 : Chatbot Q&R (RAG) sur les données scrapées *(À venir)*

### 🎯 Objectif
Construire un assistant conversationnel en Python basé sur la technique **Retrieval-Augmented Generation (RAG)** capable de répondre aux questions des utilisateurs **uniquement** à partir des données extraites dans `algeria_cultural_assets.csv`.

### ⚙️ Contraintes techniques
- **Modèle de langage :** `gemini-2.5-flash-lite` via le SDK officiel `google-genai`.
- **Base de connaissances :** Indexation vectorielle du jeu de données scrapé (recherche sémantique).
- **Fiabilité :** Citation systématique des sources utilisées et refus explicite de répondre lorsque l'information est absente des données.
- **Sécurité :** Aucune clé API ne doit être enregistrée dans le code source ni publiée sur le dépôt (utiliser une variable d'environnement `GEMINI_API_KEY` ou un fichier `.env` ignoré par Git).

---

## 🚀 Installation & Utilisation

1. **Cloner le dépôt :**
   ```bash
   git clone https://github.com/<TON_NOM_UTILISATEUR>/<NOM_DU_DEPOT>.git
   cd <NOM_DU_DEPOT>
   ```

2. **Installer les dépendances Python :**
   ```bash
   pip install pandas numpy requests beautifulsoup4 lxml matplotlib seaborn jupyter
   ```

3. **Lancer le notebook du Challenge 1 :**
   ```bash
   jupyter notebook challenge_1_scraping/DATA_MINING_F_EN.ipynb
   ```

---

## 📄 Source des données
- Wikipédia : [List of cultural assets of Algeria](https://en.wikipedia.org/wiki/List_of_cultural_assets_of_Algeria)