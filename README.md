# 🚌 Simulation d'implantation d'une station de transport : Carrefour Étoile Rouge (Cotonou)

## 🎯 Contexte et Objectif
Dans le cadre de l'instruction amont et de la planification des projets de transport urbain de masse (BRT, lignes de bus structurantes) en Afrique de l'Ouest, l'estimation fiable de la demande potentielle autour des futurs arrêts est un enjeu majeur, souvent freiné par l'absence de données de recensement à fine échelle.

**Note sur le cas d'étude :** À ce jour, Cotonou ne dispose pas encore de réseau de transport collectif structurant de type BRT. Ce projet présente donc une **simulation prospective (scénario fictif)** sous **Python (GeoPandas)** visant à évaluer le potentiel de desserte socio-démographique d'une **hypothétique future station** implantée au carrefour stratégique de l'**Étoile Rouge**, selon les rayons standards d'analyse de mobilité urbaine :
* **Rayon de 500 mètres** : zone d'accessibilité piétonne directe (environ 5 à 7 minutes de marche).
* **Rayon de 1 kilomètre** : zone élargie incluant le rabattement par les modes locaux existants (zémidjans, minibus, VTC).
---

## 📊 Source des données
Pour pallier le manque de données démographiques granulaires, cette étude mobilise une source alternative ouverte :
* **Kontur Population (Bénin)** : Jeu de données géospatiales découpant le territoire en hexagones H3 de 400 mètres de résolution, intégrant des estimations de population issues de l'imagerie satellite et du bâti (*via Humanitarian Data Exchange - HDX*).

---
## 🛠️ Méthodologie SIG & Traitement Python
L'analyse spatiale a été réalisée intégralement sous Python à l'aide de la bibliothèque **GeoPandas** :
1. **Reprojection métrique (`EPSG:32631`)** : Conversion des coordonnées géographiques (`WGS 84`) vers le système de projection locale du Bénin (*UTM Zone 31N*) afin de garantir l'exactitude des calculs de distances et de surfaces.
2. **Création des zones tampons (*Buffers*)** : Génération des périmètres d'attraction de 500 m et 1 000 m autour du point central de l'Étoile Rouge.
3. **Interpolation spatiale par surface (*Areal Interpolation*)** : Découpage géométrique (`gpd.overlay`) des hexagones de population interceptés par les rayons d'étude et pondération des effectifs au prorata de la surface réelle incluse dans chaque périmètre (évitant ainsi toute surestimation statistique).

---

## 📈 Résultats et Visualisation

D'après cette simulation spatiale, le potentiel de population résidente qui serait desservi autour d'une future station à l'Étoile Rouge s'élève à  :
* **À moins de 500 m (accès piéton) :** `[16 513]` habitants
* **À moins de 1 km (rabattement multimodal) :** `[63 000]` habitants

![Analyse de chalandise Étoile Rouge](carte_analyse_chalandise_etoile_rouge.png)

---

### ⚠️ Note méthodologique : Actualisation démographique (2023 – 2026)
Les données sources utilisées (*Kontur Population*) datent de fin **2023**. Compte tenu de la dynamique d'urbanisation rapide du Grand Cotonou (taux de croissance démographique urbaine estimé entre 2,5 % et 3 % par an), les chiffres présentés ci-dessus constituent une **base conservatrice**. 

Dans le cadre d'une étude de faisabilité ou de dimensionnement d'infrastructure en **2026**, il conviendrait d'appliquer un coefficient de majoration d'environ **+8 % à +9 %** pour estimer la population actuelle, puis de projeter ces effectifs à l'horizon de mise en service (5 et 10 ans).

---

## 💻 Outils et Bibliothèques utilisés
* **Langage :** Python 3
* **Analyse géospatiale :** `GeoPandas`, `Shapely`
* **Visualisation cartographique :** `Matplotlib`
* **Environnement & Assistance :** Google Colab, Gemini (assistance au développement et à la documentation)

---

## 👩🏾‍💼 Auteure
Projet réalisé par **Tayo Ouikotan** — *Ingénieure Génie Civil | Sustainable & Data-Driven Urban Mobility**(avec l'appui de Gemini pour l'optimisation du script Python)*
