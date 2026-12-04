# Banc de test JRC

Application Windows, macOS et Linux pour piloter et tester le **module joueur** du Jeu de Rapidité
Collaboratif (SAE GEII).

## Installation

### Windows : [**télécharger l'installateur**](https://github.com/Arc421/JRC-Banc-Test/releases/latest/download/JRC_Banc_Test_Installation.exe)

1. Ouvrez `JRC_Banc_Test_Installation.exe`. Si Windows affiche « Windows a protégé votre ordinateur » :
   **Informations complémentaires**, puis **Exécuter quand même**.
2. Suivez l'installation (aucun droit administrateur n'est demandé) ; laissez cochée la case
   **Créer un raccourci sur le Bureau**.
3. Ensuite, lancez l'application avec le raccourci **Banc de test JRC** (Bureau ou menu Démarrer).
   Elle est installée sur votre PC, dans `%LOCALAPPDATA%\Programs\JRC_Banc_Test` ; ses données (scores,
   comptes rendus, journaux) sont dans le sous-dossier `JRC_Banc_Test_donnees`, ouvrable depuis le menu
   Démarrer (**Données du banc de test JRC**).

Désinstallation : *Paramètres > Applications > Banc de test JRC*. Vos données sont gardées.

L'exe seul (`JRC_Banc_Test.exe`, page [Releases](../../releases/latest)) sert aux mises à jour
automatiques ; ne le lancez pas depuis un lecteur réseau ou une clé : Windows peut le refuser
(« Windows ne parvient pas à accéder au périphérique… »). Utilisez l'installateur.

Les fichiers macOS et Linux sont sur la page [**Releases**](../../releases/latest).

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

L'application se met à jour **automatiquement à chaque lancement** quand internet est disponible ;
sans internet (ou sur un réseau filtré), elle démarre quand même avec la version présente. Les scores des parties sont envoyés au classement général (ils restent en
attente sur le PC s'il n'y a pas de réseau).

## Problème ?

- La carte n'est pas détectée : vérifiez le câble USB (données, pas seulement charge). Le débit est
  trouvé automatiquement (115200 bauds d'abord, puis les autres si la carte ne répond pas lisiblement).
- « Banc de test déjà ouvert » : une autre fenêtre de l'application (ou l'ancienne version) garde le port ;
  acceptez de la fermer, la carte se connecte.
- « Port occupé » sans IDE Arduino ouvert : fermez les autres logiciels série, puis débranchez et
  rebranchez la carte ; la connexion se refait seule.
- « Port occupé » / « Accès refusé » : l'IDE Arduino (son moniteur série) garde le port. L'application le
  détecte et propose de le fermer : enregistrez votre code avant d'accepter. La connexion se refait seule.
- « Windows ne parvient pas à accéder au périphérique, au chemin d'accès ou au fichier spécifié » : l'exe
  est lancé depuis un lecteur réseau ou a été bloqué par l'antivirus. Utilisez l'installateur ; si le message
  persiste, ouvrez *Sécurité Windows > Protection contre les virus et menaces > Historique de protection* et
  autorisez **JRC_Banc_Test**.
- L'application ne s'ouvre pas : un message indique la cause et le fichier `JRC_Banc_Test_erreur.txt`
  (dossier temporaire) ; si rien ne s'affiche, l'antivirus a peut-être bloqué l'exe : autorisez-le.
- Joignez le fichier `JRC_Banc_Test_donnees/logs/banc.log` à votre message à l'enseignant.
