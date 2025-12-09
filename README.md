# Système Intelligent de Classification et Valorisation des Déchets  
**Projet académique – Génie Industriel, IA et Data Science**  

---

## 📌 **Aperçu du projet**  
Ce projet développe une solution **intelligente et hybride** basée sur l’Intelligence Artificielle pour automatiser la **classification des déchets** et générer des **recommandations de valorisation** conformes à la norme **ISO 14001**.  
Il combine :  
- **Vision par ordinateur** (CNN) pour l’identification visuelle des déchets.  
- **Modèle de langage** (LLM) pour la génération de conseils contextualisés et de rapports normatifs.  

L’objectif est de **faciliter la gestion des déchets**, d’**augmenter les taux de recyclage** et de **réduire l’impact environnemental** des décharges.

---

## 🧠 **Architecture du système**  
Le système repose sur une **architecture à double IA** :  

### 1. **CNN (Vision IA)** – Classification des images  
- **Architecture** : 3 couches de convolution + pooling + dropout + softmax.  
- **Entrée** : Images de déchets (224×224 pixels).  
- **Sortie** : Classification binaire → **Organique (O)** ou **Recyclable (R)**.  
- **Performance** : Précision de validation de **82.6%**.  

### 2. **LLM (Intelligence Linguistique)** – Valorisation et conseils  
- **Modèle utilisé** : **LLaMA 3.3 70B** via l’API Groq.  
- **Rôle** : Génère des recommandations structurées (JSON) basées sur :  
  - Normes environnementales (ISO 14001).  
  - Contexte local (ex. Maroc).  
  - Bonnes pratiques de recyclage et valorisation.  
- **Sortie** : Rapport incluant :  
  - Méthodes de traitement recommandées.  
  - Précautions à prendre.  
  - Bénéfices environnementaux.  
  - Statut de conformité ISO 14001.  

### 3. **Interface utilisateur** – Gradio  
- Application web interactive pour :  
  - Téléverser une image de déchet.  
  - Obtenir en temps réel :  
    - Classification + score de confiance.  
    - Recommandations détaillées.  
    - Rapport de conformité ISO 14001.  

---

## 📊 **Dataset et prétraitement**  
- **Jeu de données** : **Waste Classification Data** (4 500+ images annotées).  
- **Classes** : 50% Organique / 50% Recyclable → Équilibre pour éviter les biais.  
- **Prétraitement** :  
  - Redimensionnement → 224×224 px.  
  - Normalisation des pixels → [0, 1].  
  - Augmentation des données (rotation, translation, zoom, luminosité).  
  - Split : 80% entraînement / 20% validation.  

---

## 🚀 **Fonctionnalités clés**  
- ✅ **Classification automatique** des déchets via CNN.  
- ✅ **Recommandations contextuelles** via LLM.  
- ✅ **Conformité ISO 14001** intégrée.  
- ✅ **Interface web interactive** (Gradio) pour démonstration et tests.  
- ✅ **Génération de rapports structurés** au format JSON.  
- ✅ **Adaptabilité géographique** (actuellement configuré pour le Maroc).  

---

## 📈 **Résultats et impact**  

### **Performance du modèle CNN**  
- Précision max. de validation : **82.6%**.  
- Courbes d’apprentissage convergentes → pas de surapprentissage.  

### **Impact du système**  
- **Éducatif** : Sensibilisation aux bonnes pratiques de tri.  
- **Opérationnel** : Aide à la documentation et traçabilité pour les entreprises.  
- **Environnemental** : Augmentation du recyclage, réduction des déchets enfouis.  

---

## 🛠️ **Technologies utilisées**  
- **Langages** : Python  
- **IA / ML** : TensorFlow/Keras (CNN), LLaMA 3.3 via API Groq (LLM)  
- **Interface** : Gradio  
- **Normes** : ISO 14001  
- **Données** : Waste Classification Data (images annotées)  

---

## 📁 **Structure du projet**  
<img width="262" height="265" alt="image" src="https://github.com/user-attachments/assets/1242cba0-060a-4c81-9386-e4b2d56a2477" />



## 🎯 **Perspectives d’amélioration**  
- 🔄 **Étendre les catégories** de déchets (verre, électronique, dangereux).  
- 📱 **Développer une application mobile** pour une utilisation grand public.  
- 🔗 **Intégration avec des systèmes ERP** pour les entreprises.  
- 🌍 **Adapter le LLM** à d’autres contextes géographiques.  
