MA ROUTINE — V0.6.0
Application personnelle hors ligne ; stockage IndexedDB local. Aucun compte, abonnement ni serveur de collecte.

INSTALLATION
1. Dans la V0.5.0, exporter une sauvegarde et vérifier qu'elle se trouve bien dans Fichiers. Ne pas désinstaller l'application ni effacer les données Safari.
2. Extraire cette archive. Remplacer les huit fichiers de l'application à la racine du même dépôt GitHub Pages. Ne jamais déposer de sauvegarde, de programme personnel, d'export Garmin ou de clé API sur GitHub.
3. Après publication, ouvrir Ma routine en ligne, puis Réglages > Rechercher une mise à jour. Vérifier « version 0.6.0 ».
4. Vérifier les données existantes et les fonctionnalités ; conserver la sauvegarde et la V0.5.0.

CHANGEMENTS
- Chrono : trois bips courts à 3, 2 et 1 s avant la fin des exercices et récupérations chronométrés, signal final inchangé, volume et désactivation conservés. Le son reste dépendant d’iOS (tester avec Spotify, écran actif et hors ligne). Le dernier chrono ouvre le bilan, à enregistrer pour conserver les sensations.
- Garmin : import de l'historique complet une fois, puis garmin.json du raccourci. Les anciens fichiers d'activités seuls sont également acceptés. Les trois collections restent fusionnées par identifiant ou date. Les fichiers sources restent sur l'appareil.
- Association automatique : même date et catégorie sportive si une seule correspondance non ambiguë avec un bilan. Les liaisons manuelles sont conservées et une dissociation explicite est mémorisée. Les cas ambigus restent à associer manuellement dans Sport. Si une seule activité correspond à une séance sans bilan, une proposition apparaît dans le planning ; sa validation reste manuelle. Aucune répétition ou sensation n'est inventée.
- Mesures : la durée Garmin liée est utilisée par défaut dans les bilans. La distance personnelle déjà renseignée est préservée ; sinon celle de Garmin est utilisée. Les corrections explicites sont prioritaires et les mesures initiales restent disponibles. « Corriger le bilan » dans Sport permet aussi de modifier les sensations, l'effort et les commentaires.
- Historique : année, discipline, 10 activités récentes puis historique extensible. Les graphiques utilisent les mesures brutes Garmin et non les corrections personnelles. Piscine/eau libre, route/trail/tapis sont distingués selon le type Garmin ; types génériques conservés comme non précisés lorsque nécessaire.
- Comparaisons : 2018–2020 et 12 derniers mois ; dernière séance récente comparée aux références de même discipline et de distance ou durée à ±15 %, avec D+ proche pour le trail (±25 %, minimum 50 m). Allures globales indicatives, sensibles aux pauses, au terrain et aux différences de programme ; pas un test de niveau.
- Récupération : tendances sur 30 jours (sommeil, pas, FC repos, minutes intensives, stress). Les nouveaux indicateurs ne sont disponibles qu'après réimport d'un export Garmin les contenant. Les jours sans données restent vides. Les minutes intensives pondérées sont les minutes modérées + 2 × les minutes soutenues. Les journées incomplètement enregistrées ne sont pas assimilées à un manque d'activité.
- Les bilans personnels, la nutrition, les photos, le planning et les réglages existants sont conservés dans le même schéma de stockage. La sauvegarde reste non chiffrée.

VALIDATION
Contrôles de syntaxe JavaScript et tests isolés de fusion, association, correction, doublons et chronomètre effectués. Tests en navigateur complet non réalisés dans l'environnement de développement ; validation sur iPhone nécessaire, notamment migration réelle, Spotify, mode avion, modification des bilans et réimport Garmin.
