<div align="center">

# 🐛 Insect Detector

**Application Android qui reconnaît les insectes ravageurs des cultures à partir d’une photo, grâce à un modèle TensorFlow Lite embarqué.**

![Android](https://img.shields.io/badge/Android-6.0%2B-3DDC84?logo=android&logoColor=white)
![Java](https://img.shields.io/badge/Java-8-007396?logo=openjdk&logoColor=white)
![TensorFlow Lite](https://img.shields.io/badge/TensorFlow%20Lite-FF6F00?logo=tensorflow&logoColor=white)
![Gradle](https://img.shields.io/badge/Gradle-7.5-02303A?logo=gradle&logoColor=white)
![Licence](https://img.shields.io/badge/licence-MIT-green)

</div>

## 📑 Sommaire

- [Présentation](#-présentation)
- [Fonctionnalités](#-fonctionnalités)
- [Fonctionnement du modèle](#-fonctionnement-du-modèle)
- [Stack technique](#️-stack-technique)
- [Installation](#-installation)
- [Utilisation](#-utilisation)
- [Structure du projet](#-structure-du-projet)
- [Limites et pistes d’amélioration](#️-limites-et-pistes-damélioration)
- [Licence](#-licence)
- [Auteur](#-auteur)

## 📌 Présentation

**Insect Detector** (nom affiché : *Insect Pest Recognition*) aide à identifier un insecte nuisible directement sur le téléphone. L’utilisateur prend une photo ou choisit une image de la galerie, et l’application affiche l’espèce reconnue parmi **102 classes de ravageurs** (riz, maïs, blé, betterave, luzerne, vigne, agrumes, mangue…). Ces classes correspondent à celles du jeu de données de référence IP102.

L’inférence se fait entièrement sur l’appareil : aucune connexion Internet n’est nécessaire.

## ✨ Fonctionnalités

- 📷 **Prendre une photo** avec l’appareil photo (permission `CAMERA` demandée au premier usage).
- 🖼️ **Choisir une image** dans la galerie.
- 🧠 **Classifier l’image** avec le modèle `model.tflite` embarqué.
- 🏷️ **Afficher le résultat** : la classe la plus probable parmi les 102 espèces.

## 🧠 Fonctionnement du modèle

1. L’image est recadrée au carré, puis redimensionnée en **224 × 224** pixels.
2. Les valeurs RGB de chaque pixel sont normalisées entre 0 et 1 et placées dans un tenseur `float32` de forme `[1, 224, 224, 3]`.
3. Le modèle (`app/src/main/ml/model.tflite`, environ 2 Mo) renvoie un score de confiance par classe.
4. L’application retient l’indice du score maximal et affiche le nom de classe correspondant.

La liaison avec le modèle est générée par Android Studio (`buildFeatures { mlModelBinding true }`), qui crée la classe `Model` utilisée dans `MainActivity`.

## 🛠️ Stack technique

| Composant | Détail |
|---|---|
| Langage | Java 8 |
| Plateforme | Android, `minSdk 23` (Android 6.0), `targetSdk 30` |
| Interface | AndroidX AppCompat, Material Components, ConstraintLayout |
| Machine learning | TensorFlow Lite (`tensorflow-lite-support` et `tensorflow-lite-metadata` 0.1.0) |
| Build | Gradle 7.5, Android Gradle Plugin 7.4.2 |

## 🚀 Installation

### Prérequis

- [Android Studio](https://developer.android.com/studio) récent, avec le SDK Android 30.
- JDK 11 ou plus récent (celui fourni par Android Studio convient).
- Un téléphone Android 6.0 ou plus récent, ou un émulateur avec une caméra virtuelle.

### Étapes

```bash
git clone https://github.com/JENNAH-IMAD/Insect-detector.git
cd Insect-detector
```

1. Ouvrez le dossier dans Android Studio et laissez Gradle synchroniser le projet.
2. Vérifiez que `local.properties` pointe vers votre SDK Android (`sdk.dir=…`). Android Studio le corrige en général automatiquement.
3. Branchez un téléphone avec le débogage USB activé, ou démarrez un émulateur.
4. Cliquez sur **Run ▶** pour installer l’application.

En ligne de commande, vous pouvez aussi générer l’APK de débogage :

```bash
./gradlew assembleDebug      # Windows : gradlew.bat assembleDebug
```

L’APK est créé dans `app/build/outputs/apk/debug/`.

## 📱 Utilisation

1. Ouvrez **Insect Pest Recognition**.
2. Touchez **Take Picture** pour photographier l’insecte, ou **Launch Gallery** pour choisir une image existante.
3. L’image s’affiche et le résultat apparaît sous **Classified as:**.

Pour de meilleurs résultats, cadrez l’insecte au centre, de près et sur un fond net.

## 📁 Structure du projet

```text
app/
├── build.gradle                         # Dépendances et configuration Android
└── src/main/
    ├── AndroidManifest.xml              # Permission caméra et activité principale
    ├── java/app/ij/mlwithtensorflowlite/
    │   └── MainActivity.java            # Capture, prétraitement, inférence, 102 classes
    ├── ml/model.tflite                  # Modèle TensorFlow Lite
    └── res/layout/activity_main.xml     # Interface (boutons, image, résultat)
```

## ⚠️ Limites et pistes d’amélioration

- Seule la classe la plus probable est affichée, sans le pourcentage de confiance.
- La photo prise avec **Take Picture** est la miniature renvoyée par l’appareil photo, d’où une résolution limitée.
- L’interface est en anglais.
- Aucune capture d’écran n’est encore incluse dans ce dépôt : l’application doit être lancée sur un appareil ou un émulateur Android.

## 📄 Licence

Distribué sous licence MIT. Voir [LICENSE](LICENSE). Le projet s’appuie sur le modèle d’application *ML with TensorFlow Lite* d’IJ Apps (licence MIT).

## 👤 Auteur

**Imad Jennah** · [GitHub](https://github.com/JENNAH-IMAD) · [LinkedIn](https://www.linkedin.com/in/imad-jennah/)
