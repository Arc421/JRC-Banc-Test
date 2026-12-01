# Banc de test JRC

Application Windows pour piloter et tester le **module joueur** du Jeu de Rapidité Collaboratif (SAE GEII).

## Installation

Téléchargez le fichier de votre système sur la page [**Releases**](../../releases/latest).

### Windows — `JRC_Banc_Test.exe`
1. Placez-le dans un dossier où vous pouvez écrire (Bureau, Documents, clé USB). Les scores, journaux et
   comptes rendus sont rangés à côté, dans `JRC_Banc_Test_donnees/`.
2. Lancez-le. Si Windows affiche « Windows a protégé votre ordinateur » :
   **Informations complémentaires**, puis **Exécuter quand même**.

### macOS — `JRC_Banc_Test-macos.zip` (tous les Mac ; sur Apple Silicon, macOS propose d'installer Rosetta)
1. Double-cliquez le zip, puis glissez `JRC_Banc_Test.app` dans votre dossier **Applications**.
2. L'application n'est pas signée par Apple : au premier lancement, **clic droit > Ouvrir**, puis **Ouvrir**.
   Si macOS dit qu'elle est « endommagée », dans le Terminal :
   `xattr -dr com.apple.quarantine /Applications/JRC_Banc_Test.app`
3. Données : `~/Library/Application Support/JRC_Banc_Test/`.

### Linux — `JRC_Banc_Test-linux.tar.gz` (x86-64, Ubuntu 22.04 ou plus récent)
```bash
tar xzf JRC_Banc_Test-linux.tar.gz -C ~/   # crée ~/JRC_Banc_Test
sudo usermod -aG dialout $USER             # accès au port série, une seule fois (puis se reconnecter)
~/JRC_Banc_Test
```
Données : `~/JRC_Banc_Test_donnees/` (à côté de l'exécutable).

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
