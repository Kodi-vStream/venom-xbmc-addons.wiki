1) Toujours modifier les sites et les hosts sur la branche Beta.

2) Mettre a jour les fichiers .py site/ et host/ sur Master par un pull request
- Pull Request / New Pull Request
- Compare Master ... Beta / Create Pull Request
- Merge Pull Request / confirm Merge.

3) Mettre a jour les fichiers .json sur la branche Beta

4) Mettre a jour Master avec les nouveaux fichier .json

- Même metode que n°2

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

- Comparing Master à Beta
- creer le Pull request
- Merge le pull request






