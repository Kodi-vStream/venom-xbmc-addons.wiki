```apex
#!/bin/bash

#texte recherche
TEXT='avatar'

#categorie 1 Films - 2 Séries et Mangas - 3 Divers
CAT='1'

curl -i \
-H "Accept: application/json" \
-H "Content-Type:application/json" \
-X POST --data '{"jsonrpc":"2.0","method":"GUI.ActivateWindow","params":{"window":"videos","parameters":["plugin://plugin.video.vstream/?function=searchMovie&sCat='$CAT'&searchtext='$TEXT'&site=globalSearch"]},"id":"1"}}' http://localhost:8080/jsonrpc?request=
```

http://localhost:8080/ ou localhost peux être l'ip de votre Kodi.

**Fonctionnement:**

- Créer un fichier json.sh avec le code si dessus.
- (Linux) Dans un terminal executer : bash /cible du fichier/json.sh.
- (windows) Aucune idée.



Merci a @thib5 pour ce code.