# 📊 Segmentation Clientèle E-Commerce (ACP & K-Means)

> **Projet de Data Mining** : Segmentation non supervisée d'une base de 1 000 clients e-commerce afin de transformer des variables comportementales brutes en leviers d'action marketing ciblés.

---

## 🎯 1. Contexte & Objectifs Métier

Dans un environnement e-commerce concurrentiel, les campagnes marketing indifférenciées manquent d'efficacité et génèrent des coûts inutiles. L'objectif de ce projet est de construire une **vision client à 360°** en identifiant des groupes homogènes d'acheteurs (*Personas*) pour :
* **Valoriser et fidéliser** la clientèle VIP (forte valeur).
* **Personnaliser l'expérience en ligne** pour les utilisateurs très actifs sur le web.
* **Optimiser les incitations d'achat** pour la clientèle occasionnelle.
* **Prévenir l'attrition (*Churn*)** en identifiant les clients inactifs.

---

## 📂 2. Jeu de Données (Dataset)

L'étude repose sur le fichier `donnees_clients_segmentation.csv` composé de **1 000 clients** décrits par 6 variables quantitatives comportementales et financières :

* `Age` : Âge du client (en années).
* `Revenu_Annuel_EUR` : Revenu annuel estimé (en €).
* `Recence_Jours` : Nombre de jours depuis le dernier achat.
* `Frequence_Achats` : Nombre total d'achats effectués sur l'année.
* `Montant_Total_EUR` : Cumul des dépenses du client (en €).
* `Visites_Web_Mois` : Nombre de visites mensuelles sur la plateforme e-commerce.

---

## 🛠️ 3. Démarche & Méthodologie (Processus KDD)

Le projet suit les étapes fondamentales du processus d'extraction de connaissances (KDD / CRISP-DM) :

```text
 Données Brutes (1 000 x 6)
       │
       ▼
 [1. Normalisation]  ──► StandardScaler (Centrage-Réduction : Moyenne=0, Écart-type=1)
       │
       ▼
 [2. ACP (2D)]       ──► PC1 (51.9%) + PC2 (28.1%) = 80.0% de Variance Expliquée
       │
       ▼
 [3. K-Means (K=4)]  ──► Détermination de K via la Méthode du Coude (Elbow Method)
       │
       ▼
 [4. Personas]       ──► Profilage statistique et Recommandations Marketing
```

1. **Prétraitement & Normalisation (`StandardScaler`)** :
   * Les variables présentant des échelles très disparates (des milliers d'euros contre des dizaines de visites web), la normalisation par *z-score* est indispensable pour éviter que le revenu n'écrase les autres critères dans le calcul des distances.
2. **Réduction de Dimension par ACP (`PCA`)** :
   * Projection des 6 variables initiales sur **2 axes principaux** (`PC1` et `PC2`).
   * **Inertie expliquée** : Axe 1 (51,9 %) + Axe 2 (28,1 %) = **80,0 % de l'information préservée**.
3. **Clustering Non Supervisé (`KMeans`)** :
   * Recherche du nombre optimal de clusters par la **méthode du coude** (*Elbow Method*).
   * Choix de **\(K = 4\) clusters** pour un découpage équilibré et interprétable.
4. **Profilage & Interprétation Métier** :
   * Calcul des centroïdes (moyennes par cluster) et formalisation des recommandations stratégiques.

---

## 📈 4. Résultats & Profils des Segments (Personas)

L'algorithme K-Means a permis de segmenter la base de données en **4 profils d'acheteurs distincts** :

| Segment | Intitulé Persona | Caractéristiques Clés (Centroïdes) | Recommandation Marketing |
| :--- | :--- | :--- | :--- |
| **Cluster 0** | 💎 **Clients VIP** | Revenu élevé, Montant total très fort, haute fréquence d'achat. | Programme de fidélité premium, conciergerie dédiée, invitations exclusives. |
| **Cluster 1** | 🌐 **Acheteurs Digital Engagés** | Fort volume de visites web, achats récents, panier moyen stable. | Vente croisée (*cross-selling*), recommandations de produits en temps réel. |
| **Cluster 2** | 🛒 **Acheteurs Occasionnels** | Revenu et dépenses modérés, fréquence d'achat espacée. | Remises sur le 2ème article, coupons d'incitation à la réouverture du panier. |
| **Cluster 3** | ⚠️ **Clients à Risque de Churn** | Récence très élevée (pas d'achat récent), faible activité web/achat. | Campagne d'activation/réengagement ciblée (*"Vous nous manquez -20%"*). |

---

## 💻 5. Stack Technique & Bibliothèques

* **Langage** : Python 3.12
* **Environnement** : Anaconda / Jupyter Notebook
* **Manipulation de données** : `pandas`, `numpy`
* **Machine Learning & Statistique** : `scikit-learn` (`StandardScaler`, `PCA`, `KMeans`)
* **Visualisation graphique** : `matplotlib`, `seaborn`

---

## 📁 6. Structure du Dépôt

```text
.
├── donnees_clients_segmentation.csv     # Jeu de données d'analyse (1 000 lignes x 6 colonnes)
├── 1_Segmentation_Client_ACP_KMeans.ipynb # Notebook Jupyter interactif complet
└── README.md                               # Document de présentation du projet
```

---

## 🚀 7. Guide d'Exécution Pas à Pas

### Prérequis
Assurez-vous d'avoir installé **Anaconda** (ou un environnement Python 3 avec `pandas`, `scikit-learn` et `matplotlib`).

### Lancement du Projet
1. **Cloner ou télécharger** ce dépôt GitHub sur votre machine local.
2. Déplacer le fichier `donnees_clients_segmentation.csv` dans le même dossier que le notebook.
3. Ouvrir **Anaconda Navigator** puis lancer **Jupyter Notebook**.
4. Naviguer jusqu'au dossier du projet et ouvrir `1_Segmentation_Client_ACP_KMeans.ipynb`.
5. Exécuter les cellules séquentiellement (`Shift + Entrée`) ou aller dans le menu **`Kernel` ➔ `Restart & Run All`**.
