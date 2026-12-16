# Installer Obsidian sur Windows 10 sans droits administrateur

Recherche du 2026-12-16 (agent chercheur). Version vue : 1.15.1 du 12/11/2026.
Rien n'a été testé sur le PC.

## Méthode
1. [Confirmé] Télécharger l'installateur « Universal » `Obsidian-1.15.1.exe` sur obsidian.md/download, l'ouvrir et suivre les instructions. Il permet aussi d'installer pour tous les utilisateurs.
2. [Déduit du manifeste winget : portée `user` avec `/currentuser`, portée `machine` avec élévation] Choisir « seulement pour moi » si la question apparaît : aucun mot de passe administrateur ne devrait être demandé. La documentation officielle ne le garantit pas, et une stratégie d'entreprise peut bloquer l'installation.

## Emplacements
- Programme (non officiel : sites tiers et forum) : probablement `%LOCALAPPDATA%\Programs\Obsidian` (un autre guide dit `%LOCALAPPDATA%\Obsidian`).
- [Confirmé] Réglages globaux : `%APPDATA%\Obsidian\`. Chaque coffre (« vault », le dossier de notes) a son sous-dossier `.obsidian`.

## Mises à jour
- [Confirmé] L'application se met à jour seule (appliqué au redémarrage).
- [Confirmé] L'installateur (le socle Electron qui fait tourner l'application) se met à jour à la main : retélécharger le .exe, fermer Obsidian, l'exécuter, sans désinstaller.
- [Déduit] Cela reste sans administrateur si l'installation est par utilisateur.

## Alternatives
- Winget, le gestionnaire de paquets de Windows (existence du paquet confirmée par le manifeste) : `winget install -e --id Obsidian.Obsidian --scope user`. Commande composée d'après la documentation Microsoft, non exécutée ; présence de winget sur ce PC non vérifiée.
- Portable : aucune version officielle parmi les fichiers de la release. Seul un script .bat communautaire existe (extraction avec 7-Zip, 2026), non audité, déconseillé par défaut.

## Coût
[Confirmé] Gratuit, y compris en usage commercial. Options payantes : Sync 4 $/mois (annuel) ou 5 $ (mensuel), Publish 8 ou 10 $/mois par site, Catalyst 25 $ une fois, licence commerciale facultative 50 $/utilisateur/an.

## Sources
- [Téléchargement](https://obsidian.md/download)
- [Release GitHub](https://github.com/obsidianmd/obsidian-releases/releases/latest)
- [Aide : installation](https://github.com/obsidianmd/obsidian-help/blob/master/en/Getting%20started/Download%20and%20install%20Obsidian.md)
- [Aide : mises à jour](https://github.com/obsidianmd/obsidian-help/blob/master/en/Getting%20started/Update%20Obsidian.md)
- [Déploiement en équipe](https://obsidian.md/help/teams/deploy)
- [Aide : stockage des données](https://github.com/obsidianmd/obsidian-help/blob/master/en/Files%20and%20folders/How%20Obsidian%20stores%20data.md)
- [Manifeste winget 1.15.1](https://raw.githubusercontent.com/microsoft/winget-pkgs/master/manifests/o/Obsidian/Obsidian/1.15.1/Obsidian.Obsidian.installer.yaml)
- [winget install (Microsoft)](https://learn.microsoft.com/en-us/windows/package-manager/winget/install)
- [Tarifs](https://obsidian.md/pricing) ; [licence](https://obsidian.md/license)
- Non officiel : [script portable (forum)](https://forum.obsidian.md/t/windows-portable-install-update-via-batch-file/111531)
- Non officiel : [emplacement (site tiers)](https://advanceduninstaller.com/Obsidian-76e25608d47d16ccc4a3820d849be303-application.htm)
