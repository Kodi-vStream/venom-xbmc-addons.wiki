Vous pouvez passer les sources protégées par cloudFlare en utilisant l'outil FlareSolverr.

# Windows

### INSTALLATION
_1. PYTHON<br>_
Télécharger et installer la dernière version de Python à cette adresse :
https://www.python.org/downloads/

<br>

_2. FlareSolverr_
<br>
Rendez-vous ensuite à cette adresse :
https://github.com/FlareSolverr/FlareSolverr/releases<br>
Et téléchargez le fichier "Source code (zip)" de la dernière version.
Décompressez le fichier zip.

<br>

_3. Préparation de l'Installation de FlareSolverr_
<br>
Dans le dossier de FlareSolverr<br>
Créer un nouveau fichier texte et placez-y ces deux lignes : <br>
```
%USERPROFILE%\AppData\Local\Programs\Python\Python311\Scripts\pip install -r requirements.txt
pause
```
Enregistrer le fichier et nommer-le : "install.bat"

<br>

_4. Installation de FlareSolverr_
<br>
Exécuter le fichier "install.bat" en double-cliquant dessus.<br>
**-> Cela ne doit être fait qu'une seule fois.**

<br>

_5. Préparation de FlareSolverr_
<br>
Dans le dossier de FlareSolverr<br>
Créer un nouveau fichier texte et placez-y cette ligne : <br>
```
%USERPROFILE%\AppData\Local\Programs\Python\Python311\python src/flaresolverr.py
```

Enregistrer le fichier et nommer-le : "flare.bat"<br>


### DEMARRER FLARESOLVERR

A chaque fois que vous voudrez activer FlareSolverr, il vous suffit d'exécuter le fichier : 
`Flare.bat`


Vous obtiendrez cette fenêtre : 

![image](https://user-images.githubusercontent.com/47307622/153732451-823209bc-f50d-4bcb-9dd0-916e2fde1b6a.png)

Si vous utilisez Kodi sur le même PC, vous n'avez rien d'autre à faire.<br>
Sinon, indiquer l'adresse ip de ce PC dans l'adresse flaresolverr du paramètre de vStream.

<br>

# ANDROID

### Installation
Si vous utilisez Kodi sur un appareil Android, suivez la procédure ci-dessus pour exécuter flaresolverr sur un PC windows qui se trouve sur le même réseau que votre boitier Android.

### Paramètrage
Et dans les paramètres de vStream qui se trouve sur votre boitier, modifier l'adresse de flaresolverr pour indiquer celle du PC : 

<br>
Par exemple : <br>

![image](https://user-images.githubusercontent.com/47307622/153732527-83a53912-fa33-4979-981f-4e1c63ebd26a.png)

