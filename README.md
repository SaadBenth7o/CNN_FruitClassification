# 🍎 CNN - Fruit Classification

**Auteur :** Saad Bendahou  
**Projet :** Classification d'images de fruits avec Réseaux de Neurones Convolutifs

## 📋 Description

Ce projet développe un système intelligent de classification d'images de fruits utilisant un Réseau de Neurones Convolutifs (CNN). Le modèle est capable de distinguer trois types de fruits : pommes, bananes et oranges avec une grande précision.

### Fruits classifiés
- 🍎 **Pommes** (Apple)
- 🍌 **Bananes** (Banana)
- 🍊 **Oranges** (Orange)

## 🚀 Fonctionnalités

- ✅ Classification d'images multi-classes
- ✅ Architecture CNN avec couches convolutives et pooling
- ✅ Dataset structuré (train/validation/test)
- ✅ Modèle optimisé pour mobile (TensorFlow Lite)
- ✅ Visualisation des résultats de classification

## 📁 Structure du Projet

```
CNN_FruitClassification/
├── Lab_cnn.py                    # Script Python exécutable
├── Lab_cnn.ipynb                 # Notebook Jupyter interactif
├── model.tflite                  # Modèle optimisé pour mobile
├── fruits/                       # Dataset d'images
│   ├── train/                    # Images d'entraînement
│   ├── validation/               # Images de validation
│   └── test/                     # Images de test
├── requirements.txt              # Dépendances Python
└── README.md                     # Documentation
```

## 🛠️ Installation

```bash
# Installer les dépendances
pip install -r requirements.txt
```

## 💻 Utilisation

### Version Script Python

```bash
python Lab_cnn.py
```

### Version Notebook Jupyter

```bash
jupyter notebook Lab_cnn.ipynb
```

## 🏗️ Architecture du Modèle

Le modèle CNN utilise :
- **Couches Convolutives** : Extraction de caractéristiques
- **MaxPooling** : Réduction de dimensionnalité
- **Normalisation** : Rescaling (0-1)
- **Couches Denses** : Classification finale

```
Input (32x32) → Conv2D → MaxPooling → Conv2D → MaxPooling → 
Conv2D → MaxPooling → Flatten → Dense(128) → Dense(3)
```

## 📊 Dataset

Le dataset contient :
- **Train** : ~460 images par classe
- **Validation** : ~66 images par classe
- **Test** : ~43 images par classe

## 🔧 Technologies Utilisées

- **TensorFlow/Keras** - Framework de deep learning
- **TensorFlow Lite** - Optimisation pour mobile
- **NumPy** - Calculs numériques
- **Matplotlib** - Visualisation

## 📱 Déploiement Mobile

Le modèle est exporté au format `.tflite` pour une utilisation sur appareils mobiles avec TensorFlow Lite.

---

**Développé par Saad Bendahou** | Projet académique Deep Learning
