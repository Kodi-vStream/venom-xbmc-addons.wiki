ptvsd avec VScode

**1) installation de l'addon ptvsd dans Kodi** 
	

- git clone -b v5 https://github.com/piejanssens/repo-scripts.git
- 	Création d'un zip avec le repertoire script.module.ptvsd
- 	Installation de l'addon ptvsd via ce zip.
- 	Pydevd est également nécessaire (pour la partie debugger en elle-même) - installation de l'addon pydevd via la même methode que pour eclipse (autre tuto)

**2) Installation de ptvsd sur le Remote "local"**
	`pip install ptvsd `

**3) Modifiation des fichiers du projet :** 
	ajout de cette ligne dans addons.xml : `<import addon="script.module.ptvsd" version="5.0.0"/>`
	Ajout de ces lignes dans default.py : 
```
		import ptvsd
		ptvsd.enable_attach(address=('0.0.0.0', 5678))
		ptvsd.wait_for_attach()
		import pydevd
		pydevd.settrace('localhost', stdoutToServer=True, stderrToServer=True)
```

**4) Lancement de Kodi et de vStream**
le comportement est similaire qu'avec un autre debugger sur vStream (attente)

**5) Modification de la configuration Remote debugger dans VScode (fichier json)** 
Ajouter/modifier les éléments suivants comme indiqué ici https://forum.kodi.tv/showthread.php?tid=349345 : 
	`"debugServer": 5678 `
et 
     `  "remoteRoot": "${workspaceFolder}"`

**6) Lancement du debug dans VSCode**
Les informations remontent correctement dans VSCode.

**REMARQUES :**
le service qui ouvre la socket sur le port 5678 ne s'arrete pas automatiquement, même lorsque l'on fait _continue_ dans le debugger VSCode, il faut le killer avant de pouvoir relancer le debug.

Exemple du service qui "tient" le port 5678 :  
`/usr/bin/python /home/XXX/.kodi/addons/script.module.ptvsd/lib/ptvsd/adapter --host 0.0.0.0 --port 5678 --for-enable-attach`

Il faut peut-être ajouter quelque chose comme `ptvsd.disable_attach()`, à la fin de ce que l'on souhaite debugger pour liberer le port ou alors ajouter une information pour que pydev indique à ptvsd que le debug est fini et que le port peut être fermé.

