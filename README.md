Reconnaissance de Pokémon (Computer Vision)
Après mon projet sur la restauration, j'ai voulu explorer le domaine de la Vision par Ordinateur. Ce projet consiste à créer un modèle capable de classer des images de Pokémon parmi 150 espèces différentes.

 Mon approche technique
Pour ce projet, j'ai dû transformer des images brutes en données exploitables par un algorithme de Machine Learning :


Prétraitement PyTorch : J'ai uniformisé les images en les redimensionnant en 64x64 pixels et en les passant en niveaux de gris pour simplifier les calculs.


Vectorisation : Chaque image a été "aplatie" (flatten) pour passer d'une grille de pixels à un vecteur de 4096 caractéristiques.


Réduction de dimension (PCA) : Pour éviter que le modèle ne rame avec trop de données, j'ai utilisé une Analyse en Composantes Principales (PCA) pour compresser ces 4096 variables en seulement 150 composantes clés.


Classification SVM : J'ai entraîné un modèle SVM (Support Vector Machine) avec un noyau RBF pour apprendre à distinguer les formes spécifiques de chaque Pokémon.

Résultats
Dataset : Découpé en 70% pour l'entraînement, 15% pour la validation et 15% pour le test final.

Performance : J'obtiens une précision solide sur le set de validation, ce qui prouve que la combinaison PCA + SVM est efficace pour ce type de classification multi-classes.

Analyse : J'ai généré une matrice de confusion pour visualiser quelles espèces de Pokémon le modèle a plus de mal à distinguer.
