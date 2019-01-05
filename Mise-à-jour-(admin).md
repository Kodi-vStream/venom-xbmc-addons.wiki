## Mise à jour entre les versions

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

## Mise à jour total

- Verifier **plugin.video.vstream/resources/settings.xml**

`<setting visible="false" id="plugin_adkami_com" type="bool" label="ADKami" default="true"/>`

Tous les sites doivent être présent ou supprimer s'il n'existe plus.Id du site correspond toujours a **plugin_NOMDUFICHIER**

- Modifier **plugin.video.vstream/addon.xml**

`<addon id="plugin.video.vstream" name="vStream" version="0.6.9" provider-name="Venom,TmpName,Johngf,Arias800">`

Il suffis de modifier la version toujours en trois chiffre **0.7.0** par exemple.

Lancer **addons_xml_generator.py** dans un IDLE et run le script (supporte python 2&3).

- Verifier que **addons.xml** (ATTENTION addons et pas addon celui de la racine du github) est était modifier avec la bonne version.

- Verifier que **addons.xml.md5** et était modifier.

- Crée un zip du dossier plugin.video.vstream nommé plugin.video.vstream-**version** (pas de .pyo) (pas de fichier hosters/trash et sites/trash)

- Déplacer le dossier zip dans le dossier repo/plugin.video.vstream

Faire votre commit sur la branche bêta.

###Sur github.

- Faite un pull request compare master a beta et commit.
- Faire un pull request compare beta a master et commit.

Faite un nouvelle release et attacher le zip que vous avez mis dans repo/plugin.video.vstream

Les mises a jour auto fonctionneras grâce à addons.xml et les autres pourrons avoir un zip propre grâce à la release.






