# mise à jour rapide

### 1. Faire un Pull Requests sur master (pour sécuriser le code)

https://github.com/Kodi-vStream/venom-xbmc-addons/compare/master...Beta

### 2. Créer une releases (Draft news release) 

https://github.com/Kodi-vStream/venom-xbmc-addons/releases/new

- Tag Version `exemple: 0.6.31`
- Target Beta.
- Release Title `exemple : Version 0.6.31`
- Describle this release : 
`## ATTENTION : Ceci est une mise à jour automatique il n'y a pas de Zip.`

**Important**: Le (Tag version) doit toujours suivre la logique des numéros.
- Pour une version mensuel 0.6.4, 0.6.5 ont peux faire 9 mise à jour rapide.
- Exemple pour la version 0.6.3 ont peux faire des mise à jour rapide 0.6.31, 0.6.32 ect..

### 3. Comment ça fonctionne : 
- L'addon vas vérifier **tous les 3 jours** la dernières release.

https://api.github.com/repos/Kodi-vStream/venom-xbmc-addons/releases/latest

- Puis comparer la version installé a celle proposer pour tous l'addon y a plus de limite de site et host.

https://api.github.com/repos/Kodi-vStream/venom-xbmc-addons/compare/OLD...NEWS

**exemple:**

https://api.github.com/repos/Kodi-vStream/venom-xbmc-addons/compare/0.6.5...0.6.52

---------------------------------------------------------------------------

# Obsolète
1) Toujours modifier les sites et les hosts sur la branche Beta.

2) Mettre à jour les fichiers .py site/ et host/ sur Master par un pull request
- Pull Request / New Pull Request
- Compare Master ... Beta / Create Pull Request
- Merge Pull Request / confirm Merge.

3) Mettre à jour les fichiers .json sur la branche Beta

4) Mettre à jour Master avec les nouveaux fichier .json

- Même méthode que n°2

#Sites : 

Editer 

https://github.com/Kodi-vStream/venom-xbmc-addons/blob/Beta/sites.json
 
Coller
 
https://api.github.com/repos/Kodi-vStream/venom-xbmc-addons/contents/plugin.video.vstream/resources/sites?ref=master

#Hosts:

Editer

https://github.com/Kodi-vStream/venom-xbmc-addons/blob/Beta/hosts.json

Coller

https://api.github.com/repos/Kodi-vStream/venom-xbmc-addons/contents/plugin.video.vstream/resources/hosters?ref=master

3) Créer un Pull Requests

- Comparer Master à Beta
- créer le Pull request
- Merge le pull request






