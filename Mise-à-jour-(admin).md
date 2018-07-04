Nouvelle méthode en test : 

J'ai pas fait de test sur Master pour le moment sur bêta.

créer une releases (Draft news release) Target Beta.

L'important c'est le Tag toujours suivre la logique des numéros pour la version 0.6.3 ont peux faire des mise a jour rapide TAG 0.6.31 ou 0.6.311 L'addon vas vérifier la dernières release et comparer la version installé a celle proposer pour tous l'addon y a plus de limiter de site et host.

---------------------------------------------------------------------------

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






