_Inspiré de ce tuto :_ 
https://kodi.wiki/view/HOW-TO:Debug_Python_Scripts_with_Eclipse


**1 - Installer Python**
Télécharger la dernière version de python 2.7 : https://www.python.org/downloads/
A installer où vous voulez.


**2 - Installer Eclipse**
http://www.eclipse.org/downloads/

Au lancement, saisir un chemin pour votre espace de travail (Workspace).

Paramétrer l'encodage des caractères, par le menu **Window, Préference, General, Workspace**
Text file Encoding : UTF-8

![image](https://user-images.githubusercontent.com/47307622/74786063-1fd31080-52ac-11ea-8b71-209b9a8dee1f.png)



**3 - Installer PyDev dans Eclipse**

Aller dans le menu **Help -> Install new software**
Saisir l'adresse 
`http://pydev.org/updates`
Cocher 'PyDev' puis **Next** jusqu'à **Finish**

![image](https://user-images.githubusercontent.com/47307622/74783522-2a8aa700-52a6-11ea-9a7c-70d429ae24b2.png)


Il est possible qu'on vous demande de valider le Trust Authorities de GitHub.com
![image](https://github.com/Kodi-vStream/venom-xbmc-addons/assets/47307622/fbf9ac7d-e2c7-4710-9225-d7d2aed7769a)



**4 - Récupérer les sources PySrc**
A REFAIRE APRES LES MISES A JOUR DE KODI (De 17.6 à 18.4 ou de 18.5 à 18.6 par exemple)

**SPECIAL WINDOWS**

Copier le dossier PySrc, depuis Pydev dans l'installation d'eclipse, vers le dossier \python\lib\ de KODI.

Selon la version d'Eclipse, peut se trouver là :<br>
C:\Users\UserName\.p2\pool\plugins\org.python.pydev.core_XX.Y.Z.nnnnnnnnn\pysrc


![image](https://user-images.githubusercontent.com/47307622/74786603-6aa15800-52ad-11ea-9126-2f2d6705db28.png)

**INIT**
Créer un nouveau fichier vide à la racine de pysrc : 
`__init__.py`
`C:\Program Files (x86)\Kodi\system\Python\Lib\pysrc\__init__.py`

**SPECIAL LINUX**
- Installer l'addon pydevd dans Kodi via https://github.com/powlo/script.module.pydevd.
- Une fois l'installation de l'addon effectuée, copier le contenu du répertoire pysrc, qui se trouve dans votre installation du pydev effectuée via éclipse, dans le repertoire lib de l'addon ajouté dans Kodi.

Par exemple sur cette installation le repertoire pysrc se situe dans le home directory ici : 
```
XXXXXXXX:~$ ls ~/.eclipse/360744286_linux_gtk_x86_64/plugins/org.python.pydev.core_7.5.0.202001101138/pysrc/
build_tools         pycompletionserver.py              pydev_coverage.py            pydevd_file_utils.pyc  pydevd_tracing.pyc  pydev_run_in_console.py  setup_cython.py
conftest.py         pydev_app_engine_debug_startup.py  pydevd_attach_to_process     _pydevd_frame_eval     _pydev_imps         pydev_sitecustomize      setup.py
interpreterInfo.py  _pydev_bundle                      _pydevd_bundle               pydevd_plugins         pydev_ipython       pytest.ini               stubs
LICENSE             pydevconsole.py                    pydevd_concurrency_analyser  pydevd.py              pydev_pysrc.py      README.rst               third_party
MANIFEST.in         pydevconsole.pyc                   pydevd_file_utils.py         pydevd_tracing.py      _pydev_runfiles     runfiles.py
```

L'addon dans Kodi se situe ici : 
`~/.kodi/addons/script.module.pydevd/`

Voici la commande permettant d'effectuer la copie avec les éléments ci-dessus :
` cp -rp ~/.eclipse/360744286_linux_gtk_x86_64/plugins/org.python.pydev.core_7.5.0.202001101138/pysrc/* ~/.kodi/addons/script.module.pydevd/lib/`


**5 - Chemin de python dans Eclipse**
Par le menu **Window, Preferences, PyDev, Interpreters, Python Interpreter**.
Utiliser le bouton : **Browse for Python**, et aller chercher votre installation de Python.

![image](https://user-images.githubusercontent.com/47307622/74783824-cae0cb80-52a6-11ea-873b-ca9c67dcbd44.png)


**6 - Configurer l'environnement Eclipse**

Ajouter la perspective PyDev : 

![image](https://user-images.githubusercontent.com/47307622/74784533-658dda00-52a8-11ea-94bf-5d4d962e5892.png)

Ajout des boutons pour démarrer / arrêter le debug
Par le menu **Window, Perspective, Custom perspective**
Dans l'onglet **Action Set Availability**, cochez **PyDev Debug**

![image](https://user-images.githubusercontent.com/47307622/74785181-f913da80-52a9-11ea-9d5b-eeef09460f0e.png)

Cela ajoutera ces deux actions : 
![image](https://user-images.githubusercontent.com/47307622/74785244-2496c500-52aa-11ea-96b2-af36f1bc8b29.png)

Ajouter les fenêtres intéressantes, par le menu **Window, Show view, Other ...**
_General / Console_<br>
_Debug / Variables_<br>
_Debug / Debug_<br>
_Debug / Breakpoints_<br>


**7 - Projet VStream dans Eclipse**

**File, New, project, PyDev, PyDev Project**

Saisir un nom de projet (ex : VSTREAM).
Sélectionner comme **directory** le chemin complet vers l'addon.
Et **Finish**

![Pydev Project](https://user-images.githubusercontent.com/47307622/74887022-04363b80-537a-11ea-95b6-bd1c5c0a9c4a.JPG)


Modifier le fichier default.py pour déclarer le chemin des sources PyDev : 

![image](https://user-images.githubusercontent.com/47307622/82496710-72aba680-9aed-11ea-9416-faf86b21652a.png)


**8 - Debugger Vstream**

Ce morceau de code vous permet de mettre en pause le fichier que vous voulez debugguer : 

```
# Mettre True pour activer le debug
DEBUG = False

if DEBUG:

    import sys  # pydevd module need to be copied in Kodi\system\python\Lib\pysrc
    sys.path.append('H:\Program Files\Kodi\system\Python\Lib\pysrc')

    try:
        import pysrc.pydevd as pydevd
        pydevd.settrace('localhost', stdoutToServer=True, stderrToServer=True)
    except ImportError:
        try:
            import pydevd  # with the addon script.module.pydevd, only use `import pydevd`
            pydevd.settrace('localhost', stdoutToServer=True, stderrToServer=True)
        except ImportError:
            sys.stderr.write("Error: " + "You must add org.python.pydev.debug.pysrc to your PYTHONPATH.")
```


Copier ce code en haut de votre fichier et modifier la valeur :<br>
`DEBUG = True`

Ce code existe déjà dans le fichier default.py.
Si vous activer le DEBUG dans le fichier default.py, cela vous permettra de debugger n'importe quelle source.


Appuyer ensuite sur le petit cafard vert (CELUI AVEC LE 'p'), le _Debug Server_ doit démarrer.

![image](https://user-images.githubusercontent.com/47307622/82497102-07160900-9aee-11ea-9bfe-5f1edd0aace3.png)

Lancer KODI.

En arrivant dans votre source en naviguant dans Vstream, un premier arrêt va arriver : 

![image](https://user-images.githubusercontent.com/47307622/74788448-0a60e500-52b2-11ea-88e7-bda7bcab965f.png)

Utiliser le raccourci F8 pour le libérer.

Pour ajouter des points d'arret, double-cliquez sur le numéro de ligne.
F6 pour avancer ligne par ligne sans entrer dans les méthodes.
F5 pour entrer dans le code de la méthode de la ligne en cours..
F7 pour exécuter le code de la méthode en cours et s'arreter en ressortant.
F8 pour exécuter le code (jusqu'au prochain point d'arret s'il y en a)

**9 - Arreter le Debug**

Arrêter le _Python Server_ ne suffit pas, il faut remettre : 
`DEBUG = False`


**10 - ASTUCES**

Astuce 1 - 
Il est possible d'activer le DEBUG à tout moment lorsque que KODI est déjà lancé.
Ainsi, il est plus rapide de lancer KODI sans le DEBUG, naviguer jusqu'au lien à tester, et activer DEBUG=True juste avant le dernier clic.

Astuce 2 - 
Au bout d'un certain temps, d'un certain nombre d’arrêts sur les points d’arrêt, le "debug server" commence à être fatigué (met du temps à répondre). En laissant DEBUG=True et KODI lancé, vous arrêtez le server et vous le relancez par les deux boutons pydev "Stop the debugger server" et "start the pydev server".

Astuce 3 - 
Eclipse réagit mal lorsqu'on supprime un point d’arrêt alors que le code est arrêté. 
La solution est alors de désactiver le point d'arrêt plutôt que de le supprimer. 
Avec un clic-droit sur le point d'arrêt : "Disable BreakPoint". On le réactive de la même façon avec "Enable BreakPoint".
