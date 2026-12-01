# Banc de test JRC

Application Windows pour piloter et tester le **module joueur** du Jeu de Rapidité Collaboratif (SAE GEII).

## Installation

1. Ouvrez la page [**Releases**](../../releases/latest) et téléchargez `JRC_Banc_Test.exe`.
2. Placez-le dans un dossier où vous pouvez écrire (Bureau, Documents, clé USB). Les scores, journaux et
   comptes rendus sont rangés à côté, dans `JRC_Banc_Test_donnees/`.
3. Lancez-le. Au premier lancement, Windows peut afficher « Windows a protégé votre ordinateur » :
   cliquez sur **Informations complémentaires**, puis **Exécuter quand même**.

## Utilisation

- **Branchez le module** en USB : il est détecté et connecté automatiquement, son numéro de série s'affiche.
- **Jeu** : lancez les jeux A et B, suivez vos scores, le podium et votre courbe de temps.
- **Démonstration** : la fiche de démonstration (14 points, notée sur 40) se déroule pas à pas ;
  « Générer le CR » produit le compte rendu PDF.
- **F7** : mode debug (terminal série, tests rapides des LED et des trames).

## Mises à jour

L'application se met à jour **automatiquement à chaque lancement** ; une connexion à internet est
nécessaire pour démarrer. Les scores des parties sont envoyés au classement général (ils restent en
attente sur le PC s'il n'y a pas de réseau).

## Problème ?

- La carte n'est pas détectée : vérifiez le câble USB (données, pas seulement charge) puis le débit
  dans le menu en haut (115200 bauds par défaut).
- Joignez le fichier `JRC_Banc_Test_donnees/logs/banc.log` à votre message à l'enseignant.
