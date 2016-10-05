1) Toujours modifier les sites et les hosts sur la branche Beta.

2) Mettre a jour les fichiers .json sur la branche Beta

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


Note a priori Github veut qu'on merge aussi beta des Pull Request fait sur Master même si y a pas de modification de fichier, c'est pas terrible mais bon pour le moment pas la peine.






