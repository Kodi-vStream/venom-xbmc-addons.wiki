## Mise à jour entre les versions

### 1. Faire un Pull Request sur master (pour sécuriser le code)

https://github.com/Kodi-vStream/venom-xbmc-addons/compare/master...Beta

### 2. Créer une release (Draft news release) 

https://github.com/Kodi-vStream/venom-xbmc-addons/releases/new

- Tag Version `exemple: 0.6.31`
- Target Beta.
- Release Title `exemple: Version 0.6.31`
- Describle this release: 
`## ATTENTION: Ceci est une mise à jour automatique il n'y a pas de Zip.`

**Important**: Le (Tag version) doit toujours suivre la logique des numéros.
- Exemple pour une version mensuel 0.6.3, 0.6.4, ...etc. On peut faire 9 mises à jour.
- Exemple pour une version rapide 0.6.31, 0.6.32, ...etc. On peut faire 9 mises à jour.

### 3. Comment ça fonctionne: 
- L'addon va vérifier **tous les 3 jours** la dernière release.

https://api.github.com/repos/Kodi-vStream/venom-xbmc-addons/releases/latest

- Puis comparer la version installée à celle proposer pour l'addon. (Ce n'est pas limité aux Sources et Hosters).

https://api.github.com/repos/Kodi-vStream/venom-xbmc-addons/compare/OLD...NEWS

**exemple:**

https://api.github.com/repos/Kodi-vStream/venom-xbmc-addons/compare/0.6.5...0.6.52

---------------------------------------------------------------------------

## Mise à jour total

### 1. Vérification des sources

- Vérifier **plugin.video.vstream/resources/settings.xml**

`<setting visible="false" id="plugin_adkami_com" type="bool" label="ADKami" default="true"/>`

Tous les sites doivent être présents ou supprimés s'ils n'existent plus. L'id du site correspond toujours à **plugin_NOMDUFICHIER**


### 2. Changer la version

- Modifier **plugin.video.vstream/addon.xml**

`<addon id="plugin.video.vstream" name="vStream" version="0.6.9" provider-name="venom-xbmc-addons">`

Il suffit de modifier la version toujours en trois chiffre **0.7.0** par exemple.

- Lancer **addons_xml_generator.py** dans un IDE et run le script (supporte python 2&3).

- Vérifier que **addons.xml** (ATTENTION "addons" qui se trouve à la racine du github, pas plugin.video.vstream/addon.xml ) a été modifié avec la bonne version.

- Vérifier que **addons.xml.md5** a été modifié.

### 3. Préparer l'archive

- Crée un zip du dossier plugin.video.vstream nommé plugin.video.vstream-**version**.<br>
Le zip contient le dossier plugin.video.vstream (ce n'est pas directement le contenu du dossier).<br>
Le zip ne doit pas contenir de fichiers.pyo, il peut contenir des fichiers *.pyc dans le dossier lib.<br>
Ouvrir le zip pour supprimer les dossiers : hosters/trash et sites/trash

- Déplacer le dossier zip dans le dossier repo/plugin.video.vstream

Faire votre commit sur la branche bêta.

### 4. pull request Github

- Utiliser ce lien pour **create**, **merge** et **confirm** la pull request : compare master à bêta.<br>
https://github.com/Kodi-vStream/venom-xbmc-addons/compare/master...Beta


- Utiliser ce lien pour **create**, **merge** et **confirm** la pull request : compare bêta à master et commit.<br>
https://github.com/Kodi-vStream/venom-xbmc-addons/compare/Beta...master


### 5. Création de la release

(Draft news release)<br>
https://github.com/Kodi-vStream/venom-xbmc-addons/releases/new

- Tag Version `exemple: 0.8.5`
- Target : `Beta`.
- Release Title `exemple: Version 0.8.5`
- Description : `exemple: Version 0.8.5`
- **Attacher le zip** (celui qui a été mis dans repo/plugin.video.vstream)

=> Publier la release

La mise à jour auto fonctionnera grâce à addons.xml et les autres pourront avoir un zip propre grâce à la release.
