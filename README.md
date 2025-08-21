# -OTDR-Analyzer-Pro
Analyseur professionnel de fichiers OTDR avec interface graphique et rapports PDF


🎯 Guide Complet d'Utilisation - OTDR Analyzer Pro
📖 Table des Matières
Premier Lancement

- Interface Utilisateur
- Analyse d'un Fichier
- Visualisation des Résultats
- Export des Rapports
- Cas d'Usage Pratiques
- Conseils Avancés
- Dépannage

Installation et Lancement

# 1. Téléchargez le projet
git clone https://github.com/asserola/OTDR-Analyzer-Pro.git
cd otdr-analyzer

# 2. Installez les dépendances
pip install -r requirements.txt

# 3. Lancez l'application
python OTDR-Analyzer-Pro.py

Première Utilisation
L'interface s'ouvre avec une fenêtre principale bleu foncé
La barre de statut indique "Prêt - Sélectionnez un fichier OTDR"
Cliquez sur "Parcourir" pour sélectionner votre premier fichier
 Interface Utilisateur
Zones Principales
Zone de sélection de fichier : Chemin du fichier actuel
Zone d'information : Résultats détaillés de l'analyse
Boutons d'action : Analyse, Visualisation, Export
Barre de statut : Messages en temps réel

Navigation
Parcourir : Ouvre l'explorateur de fichiers
Analyser : Lit et interprète le fichier sélectionné
Graphique : Affiche la courbe OTDR
PDF : Génère un rapport complet
CSV : Exporte les données brutes
📁 Analyse d'un Fichier
Étapes d'Analyse
Sélectionnez un fichier → Cliquez sur "Parcourir"

Supported formats: .sor, .trc, .txt, .dat
Exemple : C:\Mesures\fibre_backbone.sor
Lancez l'analyse → Cliquez sur "Analyser le Fichier"

✅ Barre de statut devient "Analyse en cours..."
✅ Lecture des métadonnées et données
✅ Détection automatique des événements

Vérifiez les résultats dans la zone d'information :
Métadonnées de l'appareil
Paramètres de mesure
Statistiques des données
Événements détectés

Exemple de Sortie d'Analyse text

=== RAPPORT D'ANALYSE OTDR ===

Fichier: fibre_backbone.sor
Type: .SOR
Date d'analyse: 2024-01-15 14:30:25

=== MÉTADONNÉES ===
vendor               : Yokogawa
model                : AQ1200
serial               : AQ123456
wavelength           : 1550.0 nm
pulse_width          : 100 ns
range                : 50 km
measurement_time     : 30 s

=== DONNÉES ===
Points de données: 5,000
Puissance min: -45.235 dB
Puissance max: -12.157 dB
Puissance moyenne: -28.453 dB

=== ÉVÉNEMENTS ===
Événement 1 à 12.350 km : Connecteur (0.150 dB)
Événement 2 à 25.800 km : Épissure (0.080 dB)
Événement 3 à 37.500 km : Connecteur (0.250 dB)
📊 Visualisation des Résultats
Graphique Interactif
Cliquez sur "Afficher Graphique"

Une fenêtre matplotlib s'ouvre avec :
Courbe bleue de la trace OTDR
Lignes rouges pour les événements
Grid et légendes
Titre avec nom du fichier

Interprétation du Graphique

Axe X : Distance en points de mesure
Axe Y : Puissance en dB
Pente négative : Atténuation normale de la fibre
Pics négatifs : Événements de perte
Pics positifs : Réflexions (connecteurs)
Zoom et Navigation
Zoom : Molette souris ou clic-droit
Pan : Clic-gauche + drag
Reset : Bouton maison dans la toolbar

📄 Export des Rapports
Export PDF Complet
Cliquez sur "Exporter PDF"

Choisissez l'emplacement de sauvegarde
Attendez la génération (barre de progression)
Ouvrez le PDF généré
Contenu du PDF :
Page 1 : Résumé exécutif et métadonnées
Page 2 : Graphique principal haute résolution
Page 3 : Analyses statistiques détaillées
Page 4 : Tableaux de données organisées
Page 5 : Analyse approfondie des événements

Export CSV des Données Brutes
Cliquez sur "Exporter CSV"

Sélectionnez le dossier de destination

Fichier généré avec toutes les données :
Index des points
Puissance en dB
Distance approximative
Type d'événement

🔧 Cas d'Usage Pratiques
Pour les Techniciens sur Site
bash
# 1. Mesure sur le terrain
python otdr_analyzer.py --file mesure_terrain.sor

# 2. Analyse rapide
- Vérification des événements
- Validation de la longueur
- Contrôle de l'atténuation

# 3. Rapport client immédiat

- Export PDF sur tablette
- Envoi par email au client
Pour les Ingénieurs Réseau
python

# Analyse comparative

fichiers = ["janvier.sor", "fevrier.sor", "mars.sor"]
for fichier in fichiers:
    reader = OTDRFileReader(fichier)
    reader.read_file()
    # Comparaison de la dégradation
Pour les Laboratoires de Test
bash

# Analyse par lot
python OTDR-Analyzer-Pro.py --batch tests/ --format sor --output rapports/

# Génération automatique
- Tests de certification
- Rapports de conformité
- Archivage des résultats
⚡ Conseils Avancés
Optimisation des Performances
python
# Pour les gros fichiers (>10k points)
app = ProfessionalOTDRAnalyzer()
app.optimize_memory = True  # Réduction mémoire
app.fast_analysis = True    # Analyse rapide
Personnalisation des Seuils
ini
# config.ini
[Analysis]
detection_threshold = 0.1      # Seuil de détection (dB)
min_event_distance = 100       # Distance minimale entre événements
reflection_threshold = -40.0   # Seuil de réflexion (dB)
Automatisation avec Scripts
python
# script_automatique.py
from otdr_analyzer import ProfessionalOTDRAnalyzer

def analyse_automatique(dossier):
    app = ProfessionalOTDRAnalyzer()
    for fichier in os.listdir(dossier):
        if fichier.endswith('.sor'):
            app.analyze_file(os.path.join(dossier, fichier))
            app.export_pdf(f"rapports/{fichier}.pdf")
🆘 Dépannage
Problèmes Courants
❌ Erreur : "Format non supporté"

bash
# Solution : Vérifiez le format
file measurement.txt  # Sous Linux
# Ou renommez l'extension si nécessaire
❌ Erreur : "Fichier corrompu"

bash
# Solution : Essayez la réparation
python -c "from otdr_analyzer import repair_file; repair_file('fichier.sor')"
❌ Erreur : "Mémoire insuffisante"

bash
# Solution : Activez le mode optimisé
python otdr_analyzer.py --optimize-memory --file gros_fichier.sor
Optimisation Mémoire
python
# Pour les très gros fichiers
reader = OTDRFileReader("very_large.sor")
reader.chunk_size = 10000  # Lecture par blocs
reader.read_file()
Support Technique
bash
# Mode debug
python otdr_analyzer.py --debug --file probleme.sor

# Génération de logs
python otdr_analyzer.py --log-level DEBUG --log-file analyse.log
🎯 Best Practices
Organisation des Fichiers
text
Mesures_OTDR/
├── 2024-01-15_Paris-Lyon/
│   ├── mesure_1.sor
│   ├── mesure_2.sor
│   └── rapports/
│       ├── mesure_1.pdf
│       └── mesure_2.pdf
├── 2024-01-16_Lyon-Marseille/
└── archives/
Nomenclature des Fichiers
bash
# Bonne pratique
YYYY-MM-DD_LIEU-DESTINATION_LONGUEUR_FOURNISSEUR.sor

# Exemple
2024-01-15_Paris-Lyon_50km_Orange.sor
Sauvegarde Automatique
python
# Script de sauvegarde automatique
import schedule
import time

def sauvegarde_quotidienne():
    # Export de tous les nouveaux fichiers
    pass

schedule.every().day.at("18:00").do(sauvegarde_quotidienne)
📞 Support Complémentaire
Documentation Additionnelle
📖 Guide des formats OTDR

🎥 Tutoriels vidéo

🔧 API avancée

Communauté
💬 Forum d'entraide

🐛 Signaler un bug

💡 Suggestions
