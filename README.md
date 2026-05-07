# 📦 Nouvelle Archive — Analyse des Obstacles et du Potentiel Commercial en Afrique (CER)

Ce dépôt contient une analyse économétrique des **obstacles au commerce** et du **potentiel commercial** au sein des **Communautés Économiques Régionales (CER) africaines**, basée sur des modèles de données de panel estimés sous R.

---

# 📂 Structure globale du projet
📦 Nouvelle Archive
┣ 📁 test_obstacle_intra
┣ 📁 test_obstacle_extra
┣ 📁 test_potentiel_extra
┗ 📁 test_potentiel_intra

---

# 📊 Description des modules

## 🔹 test_obstacle_intra
Tests relatifs aux **modèles du troisième tableau d’estimation**.

## 🔹 test_obstacle_extra
Tests relatifs aux **modèles du quatrième tableau d’estimation**.

## 🔹 test_potentiel_extra
Tests relatifs aux **modèles du deuxième tableau d’estimation**.

## 🔹 test_potentiel_intra
Tests relatifs aux **modèles du premier tableau d’estimation**.

---

# 📁 Structure détaillée : test_obstacle_intra
test_obstacle_intra
┣ AFRIC_INTRA
┣ CEDEAO_INTRA
┣ CEEAC_INTRA
┣ CENSAD_INTRA
┣ COMESA_INTRA
┣ EAC_INTRA
┣ IGAD_INTRA
┣ SADC_INTRA
┣ UMA_INTRA
┗ Code_R.txt

---

# 🌍 Communautés Économiques Régionales (CER)

Les analyses sont effectuées pour les CER suivantes :

- AFRIC  
- CEDEAO  
- CEEAC  
- CENSAD  
- COMESA  
- EAC  
- IGAD  
- SADC  
- UMA  

---

# 📊 Contenu de chaque dossier CER

Chaque dossier CER contient :

### 📄 Résultats économétriques
- FixedEffects_Results_XXXX.txt  
- RandomEffects_Results_XXXX.txt  

### 🧪 Tests statistiques
- Test_Hausman_XXXX.txt  
- Test_Breusch_Godfrey_XXXX.txt  
- Test_Heteroscedasticite_BP_XXXX.txt  
- Test_Jarque_Bera_FE_XXXX.txt  
- Test_Pesaran_CD_XXXX.txt  
- Test_Honda_FixedEffects_XXXX.txt  
- Test_Honda_RandomEffects_XXXX.txt  

### 📈 Graphiques
- *_obs.png (visualisation des tests)

---

# 🔁 Notation des fichiers

Dans tous les fichiers :

XXXX = code de la région

| Code   | Région |
|--------|--------|
| AFRIC  | Afrique globale |
| CEDEAO | Afrique de l’Ouest |
| CEEAC  | Afrique centrale |
| CENSAD | Sahel-Sahara |
| COMESA | Afrique orientale et australe |
| EAC    | East African Community |
| IGAD   | Autorité intergouvernementale pour le développement |
| SADC   | Afrique australe |
| UMA    | Union du Maghreb Arabe |

---

# 💻 Script principal R

Le fichier :

contient :

- Importation des données
- Estimation des modèles :
  - Effets fixes
  - Effets aléatoires
- Tests économétriques :
  - Hausman
  - Breusch-Godfrey
  - Breusch-Pagan
  - Jarque-Bera
  - Pesaran CD
  - Honda
- Automatisation des résultats pour chaque CER

---

# ⚙️ Méthodologie

- Données de panel
- Modèles économétriques (FE / RE)
- Tests de diagnostic avancés
- Analyse comparative intra et extra-régionale

---

# 🎯 Objectifs du projet

- Identifier les **obstacles au commerce africain**
- Évaluer le **potentiel commercial intra et extra-CER**
- Tester la robustesse des modèles économétriques
- Fournir des résultats pour l’analyse de la **ZLECAf**

---

# 🧪 Technologies utilisées

- **R**
- Packages :
  - plm
  - lmtest
  - sandwich
  - tseries
  - ggplot2

---

# 👨‍🎓 Auteur

**Yassine Elhajoui**  
Doctorant en économétrie et modélisation économique  
Université Mohammed V de Rabat

---

# 📌 Remarque

Chaque CER est analysée indépendamment afin d’assurer une **comparabilité rigoureuse des résultats économétriques**.

---
