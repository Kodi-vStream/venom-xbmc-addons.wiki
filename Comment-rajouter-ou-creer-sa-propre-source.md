Tout d'abord verifiez que le site n'existe pas deja (meme sous un autre nom) et que quelqu'un n'est pas deja sur le coup. Il y a egalement un repertoire de sources commencees mais jamais finie.

Pour vous aider, vous pouvez partir du fichier squelette https://github.com/Kodi-vStream/venom-xbmc-addons/blob/Beta/ajouter_une_source.py (et c'est meme conseille de partir de ce fichier, plutot que d'une source existante.

Placez ce fichier dans le repertoire "site" de Vstream et vous le verrez s'afficher dans "toutes les sources". Si ce n'est pas le cas vous avez surement une erreur de syntaxe ou de mise en page. Malheureusement pour vous, a cette etape Vstream "cache" toute les erreurs dans les logs (pour eviter de tout planter), donc si vous lisez

`01:16:19 T:6276 NOTICE: [PLUGIN] Vstream: Load Plugin masource_org`   
`01:16:19 T:6276 NOTICE: [PLUGIN] Vstream: Cant import plugin masource_org`

C'est effectivement un probleme dans le code. Si vous etes vraiment perdu, le site http://infoheap.com/python-lint-online/ peut vous aider a trouver la ligne en defaut.

Le debut est facile, mais vous allez surement ralentir en arrivant aux regex. Pour vous aider, le site https://regex101.com/ sera votre meilleur ami, pensez a mettre en option (le petit drapeau a droite) "GMIS".


**La methode sous firefox.**   
Selectionnez la partie de la page qui vous interesse, (quelques titres/images/liens), clic droit "code source de la selection", copier/coller le code obtenu sur le site regex101 (ou celui que vous preferez), et il ne vous reste plus qu'a tester vos regex.

Pour avoir un explication sur les regex, le plus simple etant de chercher "tutorial expression reguliere" sur google. Les plus utilisées sur Vstream sont:


En cas de blocage total, mettez votre fichier sur un site comme pastebin, et demandez un coup de main sur le Github en passant le lien.

Merci de faire un effort pour au moins commencer le fichier avant de demander de l'aide.

Une fois finis, vous pouvez aussi le proposer en version officielle, sans votre feu vert, votre fichier ne sera pas reutilise.

###Logiciel Utile###
Editeur Python: 
[Sublime Text](http://www.sublimetext.com/)
ou
[Notepad++](http://notepad-plus-plus.org/fr/)

Test ``sPatern``: 
[Pythex](http://pythex.org/)

