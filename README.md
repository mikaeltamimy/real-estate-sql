# 🏠 Base de Données Immobilière — SQL

![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Database](https://img.shields.io/badge/Base%20de%20données-667eea?style=for-the-badge)
![Data Modeling](https://img.shields.io/badge/Modélisation-764ba2?style=for-the-badge)
![ETL](https://img.shields.io/badge/ETL%20Pipeline-f093fb?style=for-the-badge)

> Conception d’une base de données relationnelle appliquée au secteur immobilier : modélisation, requêtes d’analyse et extraction d’insights sur les ventes immobilières en France (2020).

-----

## 🎯 Objectif

Concevoir et interroger une **base de données relationnelle** pour analyser les transactions immobilières françaises : prix au m², évolution des ventes, classement des régions et communes.

-----

## 🗄️ Modélisation de la base de données

### Schéma relationnel (UML)

```
bien ──────────── ventes
 │
 └──── commune ──── région
           │
           └──── population
```

### Tables & volumétrie

|Table       |Lignes|Description                              |
|------------|------|-----------------------------------------|
|`bien`      |34 169|Biens immobiliers (type, surface, pièces)|
|`ventes`    |34 166|Transactions (valeur foncière, date)     |
|`commune`   |3 125 |Communes françaises                      |
|`région`    |19    |Régions françaises                       |
|`population`|34 631|Population par commune                   |

-----

## 🔄 Pipeline du projet

```
Modélisation UML → Création des tables → Import des données → Requêtes SQL → Analyse
```

### 1. 📐 Modélisation

- Conception du schéma UML (diagramme Draw.io)
- Définition des clés primaires / étrangères
- Dictionnaire de données complet

### 2. ⚙️ Requêtes SQL réalisées

|# |Analyse                                                |Technique                               |
|--|-------------------------------------------------------|----------------------------------------|
|1 |Nombre d’appartements vendus au 1er semestre 2020      |`COUNT DISTINCT`, `JOIN`, filtre date   |
|2 |Ventes par région au 1er semestre 2020                 |`GROUP BY`, `JOIN` multiple, `ORDER BY` |
|3 |Proportion de ventes par nombre de pièces              |Sous-requête, `ROUND`                   |
|4 |Top 10 départements — prix au m² le plus élevé         |`AVG`, `GROUP BY`, `ORDER BY`           |
|5 |Prix moyen au m² maison en Île-de-France               |`AVG`, `JOIN` multiple, filtre région   |
|6 |Top 10 appartements les plus chers                     |`ORDER BY DESC`, `LIMIT`                |
|7 |Taux d’évolution des ventes T1 vs T2 2020              |`WITH` (CTE), calcul de taux            |
|8 |Classement régions — prix m² appart. > 4 pièces        |`GROUP BY`, `AVG`, filtre surface       |
|9 |Communes avec 50+ ventes au T1                         |`WITH` (CTE), `HAVING`                  |
|10|Écart de prix m² entre 2P et 3P                        |`WITH` (CTE double), calcul différentiel|
|11|Top 3 communes par valeur foncière (dép. 6,13,33,59,69)|`WITH`, `RANK() OVER PARTITION BY`      |
|12|Top 20 communes — transactions pour 1000 habitants     |`JOIN` population, `GROUP BY`, `LIMIT`  |

-----

## 🔍 Résultats clés

- ✅ **34 166 transactions** analysées sur le 1er semestre 2020
- ✅ Identification des **départements les plus chers** au m²
- ✅ Prix moyen au m² des maisons en **Île-de-France** calculé
- ✅ Taux d’évolution des ventes entre **T1 et T2 2020**
- ✅ Classement des **top communes** par volume de transactions

-----

## 🛠️ Stack technique

|Outil          |Usage                                           |
|---------------|------------------------------------------------|
|`SQL` / `MySQL`|Requêtes d’analyse (JOIN, CTE, Window Functions)|
|`Draw.io`      |Modélisation UML du schéma relationnel          |
|`Excel`        |Dictionnaire de données                         |

-----

## 📁 Structure du projet

```
real-estate-sql/
│
├── REQUETE_SQL_IMMO_BASES.pdf         # 12 requêtes SQL commentées
├── Table_SQL.pdf                       # Volumétrie des tables
├── Nouveau_Diagramme_en_UML.drawio    # Schéma relationnel UML
├── Template_dico_donnees.xlsx         # Dictionnaire de données
└── README.md
```

-----

## 👤 Auteur

**Mikaël Tamimy** — Data Analyst
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Mika%C3%ABl%20Tamimy-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/mikael-tamimy-56b144182)
