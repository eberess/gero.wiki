# Protocoles de Sécurité et Éthique

### 1. Sécurité Opérationnelle
La sécurité du robot G1 et de son environnement immédiat est la priorité absolue. Aucun algorithme de mouvement ne peut outrepasser les couches de sécurité matérielles et logicielles définies ci-dessous.

#### 1.1 Dispositifs d'Arrêt d'Urgence (E-Stop)
* **E-Stop Physique :** Activation manuelle via le bouton d'arrêt d'urgence situé sur le châssis du robot.
* **E-Stop Logiciel :** Commande prioritaire via le heartbeat du SDK. Une perte de connexion supérieure à 100ms déclenche une mise en sécurité immédiate (Locked Stance).
* **Détection de Chute :** En cas de perte d'équilibre critique détectée par l'IMU, le robot passe en mode "Passive Collapse" pour minimiser les dommages structurels et les risques d'impact.

#### 1.2 Enveloppes de Mouvement
* **Limitation de Vitesse :** En environnement dense, la vitesse de marche est bridée à 0.5 m/s.
* **Zones d'Exclusion :** Définition logicielle de zones interdites (Keep-out zones) basées sur la télémétrie LiDAR.



### 2. Éthique et Confidentialité
Le projet GERO s'engage à respecter une transparence totale sur le traitement des données et l'interaction avec le public.

#### 2.1 Anonymat par Design
* **Traitement Local :** 100% de l'analyse visuelle est traitée sur l'unité de calcul embarquée (On-device).
* **Non-Conservation :** Aucune image permettant l'identification faciale ou biométrique n'est enregistrée sur disque ou transmise via le réseau.
* **Extraction Sémantique :** Le système convertit immédiatement les flux vidéo en métadonnées anonymes (ex: "Entité mobile" plutôt que "Visage").

#### 2.2 Interaction Humanoïde
* **Signalisation d'État :** Utilisation d'indicateurs visuels (LEDs) pour informer le public de l'état du robot (En marche, En interaction, En veille).
* **Communication Verbale :** Clarté absolue sur la nature artificielle de l'entité lors des interactions audio.

### 3. Conformité et Standards
Le LabX s'appuie sur les cadres de référence suivants pour le développement de GERO :
* **ISO 13482 :** Robots et dispositifs robotiques — Exigences de sécurité pour les robots de soins personnels.
* **Directives Éthiques de l'IA (High-Level Expert Group on AI) :** Transparence, redevabilité et robustesse technique.

### 4. Protocole d'Incident
Tout dysfonctionnement ou comportement imprévu doit être consigné dans le registre de télémétrie du Lab. Une analyse post-mortem est systématiquement effectuée pour ajuster les modèles de décision.