# IA et Perception

### 1. Objectifs de la Couche Perception
La couche perception a pour mission de transformer les données brutes des capteurs (LiDAR 3D, caméras de profondeur, centrale inertielle) en une représentation sémantique exploitable par le module de décision. Le focus est mis sur la navigation en milieu dense et dynamique.

### 2. Architecture du Pipeline de Vision
Le système utilise une architecture hybride combinant géométrie classique et apprentissage profond :

* **Vision Transformers (ViT) :** Analyse des flux RGB pour l'identification des types d'agents (humains, obstacles mobiles, signalétique).
* **Point Cloud Processing :** Filtrage et segmentation des données LiDAR pour la détection de collision immédiate.
* **Temporal Fusion :** Suivi des trajectoires des agents externes pour anticiper les mouvements et éviter les comportements réactifs brusques.



### 3. Grille d'Occupation et Cartographie (Occupancy Grid)
Une grille d'occupation probabiliste est maintenue en temps réel.

* **Résolution :** 0.05m par cellule.
* **Mise à jour :** Fusion Bayésienne des données LiDAR et Depth.
* **Fonction :** Génération de la carte de coût (Costmap) pour le planificateur de trajectoire local.

### 4. Anonymisation et Éthique des Données
Conformément aux standards de confidentialité en espace public, aucun flux vidéo brut n'est stocké.

* **Edge Processing :** Les calculs d'inférence sont effectués localement sur l'unité G1-Comp.
* **Anonymisation Native :** Seuls les vecteurs de position et les boîtes de délimitation (bounding boxes) sont transmis au module de décision.
* **Zéro Stockage :** Les images sont purgées de la mémoire vive immédiatement après extraction des métadonnées.

### 5. Spécifications Techniques (Inférence)
* **Modèle de base :** Base-ViT ou MobileNet-v4 selon la charge CPU/NPU.
* **Latence cible :** < 50ms par frame pour garantir une réaction en temps réel.
* **Framework :** PyTorch avec accélération via NVIDIA TensorRT.