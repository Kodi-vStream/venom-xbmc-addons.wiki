
Vous voulez voir sur vStream la bibliothèque que vous entretenez sur :
- un hebergeur (UptoBox, 1fichier, Uploaded, etc.)
- un débrideur (AllDebrid, debrid-file.com, etc.)
- en FTP, sur un site http
- etc.

=> Et vous voulez partager cette bibliothèque !


Il suffit de faire un export texte de votre bibliothèque dans un fichier PasteBin.<br>
Vous n'avez plus qu'à déclarer l'identifiant PasteBin dans vStream et vous accéderez à vos fichiers.

<u>=> Et n'oubliez pas de partager cet identifiant PasteBin !</u>


## PRINCIPE

Cela se passe sur http://pastebin.com

Le fichier PasteBin doit contenir une ligne d’entête avec la liste des champs dont vous disposez.<br>
Et vous remplissez ensuite le fichier selon ces champs.


Si vos fichiers sont stockés sur **UptoBox**, utilisez directement cet outil pour générer le PasteBin :

=> Pour l'outil Up2Paste (**U2P**), [VOIR ICI](https://github.com/Kodi-vStream/venom-xbmc-addons/wiki/Voir-et-partager-sa-biblioth%C3%A8que-priv%C3%A9e/#outil)

Cet outil permet également d'importer depuis un simple fichier `csv` constitué des titres de films et des liens.



Dans vStream, rendez vous ensuite sur la source **PasteBin**.<br>
Un menu propose : "Ajouter un lien PasteBin".<br>
Saisissez le code du pasteBin.<br>
Par exemple, pour un pasteBin à l'adresse http://pastebin.com/abcxyz456, vous devez saisir : _**abcxyz456**_<br>
Puis, donner une description à votre lien.<br>
Cela permet de facilement l'identifier lorsque vous aurez rentré plusieurs liens.


Avec un compte pasteBin, vous pouvez mettre à jour un pasteBin existant.<br>
Cela évite de supprimer/ajouter le nouvel identifiant dans vStream.<br>
Et de devoir partager le nouvel identifiant.


**Métadonnées**

N'oubliez pas d'activer les métadonnées dans les paramètres de l'extension vStream pour profiter d'une présentation avec les affiches et le synopsis de vos vidéos (films/séries/animes).



## PRÉPARATION MANUELLE

Si vous n'utiliser pas l'outil pour préparer le fichier PasteBin,<br>
ou si vous voulez modifier quelques informations manuellement,<br>
voici comment le fichier doit être constitué.


### Déclarer des films

Exemple minimum : 

```
TITLE;URLS
Le Maître du jeu;'https://uptobox.com/azerty123'
De chair et d'os;'http://123.234.456.678/private/de.chair.et.d.os.2019.FRENCH.HDRip.mkv'
```


### Déclarer des séries

Exemple minimum : 

```
CAT;TITLE;SAISON;URLS
serie;Dr House;1;{1: "https://uptobox.com/mqymtitn", 2: "https://uptobox.com/xt41p4dxs", 3: "https://uptobox.com/7cfereuyf"}
```

### Déclarer des films et Séries

Si vous déclarez des films et des séries dans le même fichier, le champ CAT est obligatoire, le champ SAISON peut rester vide pour les films.
 
```
CAT;TITLE;SAISON;URLS
serie;Dr House;'01';{'S01E01': 'https://uptobox.com/mqymtitn', 'S01E02': 'https://uptobox.com/xt41p4dxs', 'S01E03': 'https://uptobox.com/7cfereuyf', 'S01E4': 'https://uptobox.com/nap3q9dyd'}
film;Le Maître du jeu;;'https://uptobox.com/azerty123'
film;De chair et d'os;;'http://123.234.456.678/private/de.chair.et.d.os.2019.FRENCH.HDRip.mkv'
```


## PARAMETRES AVANCÉS

=> Voir plus bas l'utilisation d'un outil qui permet de renseigner automatiquement tous ces champs !<br>
Pour l'outil Up2Paste (**U2P**), [VOIR ICI](https://github.com/Kodi-vStream/venom-xbmc-addons/wiki/Voir-et-partager-sa-biblioth%C3%A8que-priv%C3%A9e/#outil)


### CHAMPS

Voici la liste des champs disponibles : 
-    CAT      # (optionnel) - Catégorie 'film', 'serie' ou 'anime' (Film par défaut)
-    TMDB     # (optionnel) - Identifiant du média sur le site TheMovieDB
-    TITLE    # Titre de la vidéo
-    SAISON   # Saison pour les séries OU Saga pour les films (ex 'Mission impossible') (optionnel pour les films)
-    GROUPES  # (optionnel) - Groupes tel que "NETFLIX", "DISNEY", "4K", "Films enfants", "Mes films préférés"...
-    YEAR     # (optionnel) - Année de la vidéo
-    RES      # (optionnel) - Résolution (1080p, 4K, SD, 720, ...)
-    GENRES   # (optionnel) - Liste des genres (aventure, action, etc.)
-    URLS     # Liste des liens de la vidéo, avec épisodes pour les séries


#### _CAT_

Si cette colonne n'est pas précisée, le contenu du pasteBin sera considéré comme des films.<br>
Pour déclarer des séries, utiliser ce champ avec la valeur 'serie'.<br>
Pour déclarer des jap-animes, utiliser ce champ avec la valeur 'anime'.
Pour déclarer des films, la valeur est 'film'.


#### _TMDB_
Champ optionnel.

C'est la référence du film/série/anime sur le site http://themoviedb.com<br>
Ce code sera utilisé pour retrouver les informations (Metadonnées) par vStream : Poster, synopsis, bande annonce, acteurs, films similaires, etc. (dans la fenêtre Information du film).

Si cet identifiant n'est pas précisé, vStream fera tout de même une recherche à partir du nom du film (et de l'année si elle est précisée).


#### _TITLE_

Titre de la vidéo, tel qu'il apparaîtra dans vStream.


#### _URLS_

Les liens directs vers la vidéo.<br>
Par exemple : 

```
CAT; TITLE, URLS
film; Le Maître du jeu;'https://uptobox.com/azerty123'
film; De chair et d'os;'http://123.234.456.678/private/de.chair.et.d.os.2019.FRENCH.HDRip.mkv'
```


Il est possible de donner plusieurs liens pour une même vidéo, il faut alors utiliser des crochets :

```
CAT; TITLE; URLS
film; De chair et d'os;['https://uptobox.com/dcetdo23', 'http://123.234.456.678/private/de.chair.et.d.os.2019.FRENCH.HDRip.mkv']
```


<u>**Fournisseur unique**</u>

Si toutes vos vidéos sont hébergées chez le même fournisseur, vous pouvez préciser le préfixe pour ne pas avoir à le donner dans chaque URL.<br>
URLS = 'http://AdresseHebergeur/'

Exemple avec uptobox, si vous avez ceci :

```
CAT, TITLE, URLS
film; Le Maître du jeu;'https://uptobox.com/azerty123'
film; De chair et d'os;['https://uptobox.com/dcetdo23', 'https://uptobox.com/dcesfdsd24']
```

Vous pouvez également l'écrire :
```
CAT; TITLE; URLS=https://uptobox.com/
film; Le Maître du jeu; 'azer123ty'
film; De chair et d'os; ['dcet23do', 'dcesfd24sd']
```

Pour éviter que vos fichiers soient retrouvés lors de recherches sur le site PasteBin, vous pouvez mettre des espaces dans cette URL : 
```
URLS=htt ps://up to box.c om/
```


#### _YEAR_
Champ optionnel.<br>
Année de la vidéo.

Cela permet le classement des vidéos par années.<br>
D'avoir un trie des dossiers par date.<br>
Et sert également à obtenir de meilleures résultats pour les métadonnées (si vous n'avez pas préciser l'ID TMDB).

=> Cela permet à vStream de proposer une section "Films (Par années)"


#### _RES_
Champ optionnel.<br>
Uniquement pour les films.

Il permet de préciser la résolution de la vidéo.<br>
Pas de règles de nommages en particulier, voici des exemples :<br>
1080p, 4K, SD, 720, HD

=> Les films seront regroupés par résolution dans une section "Films (Par résolutions)"

_L'outil UpToPaste (**U2P) retrouve automatiquement cette valeur en accédant directement à la vidéo.<br>
(Plusieurs passes sont nécessaires car cette fonctionnalité est réalisée par blocs)_

Avec plusieurs liens, vous devez préciser toutes les résolutions dans l'ordre des vidéos,<br>
laissez vide si vous ne connaissez pas certaines résolutions :

```
CAT; TITLE; RES; URLS=https://uptobox.com/
film; De chair et d'os; ['4K', '', '1080'], ['dcetdo23', 'dcesdf55ds', 'dcesfdsd24']
```


#### _SAISON_ de séries

Pour les séries et animes, c'est le numéro de saison.<br>
Pas de règles de nommages, tous les formats sont acceptés :
* 'S02'
* '02'
* 2
* Episodes spécials
* Partie 01


Pour les épisodes, ces formats sont acceptés :
* 'S02E05'
* 'E05'
* '05'
* 5

Exemple :
```
CAT;TITLE;SAISON;URLS
serie;Dr House;S01;{'S01E01': 'https://uptobox.com/mqymtitn', 'E02': 'https://uptobox.com/xt41p4dxs', '03': 'https://uptobox.com/7cfereuyf', 4: 'https://uptobox.com/nap3q9dyd'}
```

Ce format permet de déclarer une seule ligne par saison.

=> Permet à vStream de regrouper les séries par saisons.


#### _SAGA_ de films
Champ optionnel.

Pour un film, le champ **SAISON** est utilisé pour renseigner la Saga, tel que :<br>
Alien, James Bond, Mission impossible, Matrix, etc.


Exemple avec la saga "Alien" : 

```
CAT;TMDB;TITLE;SAISON;URLS
film;348;Alien, le huitième passager;Alien;['https://uptobox.com/pxscvmhu2']
film;679;Aliens, le retour;Alien;['https://uptobox.com/8ka7azqr']
film;8077;Alien 3;Alien;['https://uptobox.com/4kbih0gr0']
film;8078;Alien, la résurrection;Alien;['https://uptobox.com/by1qprknq']
```

=> Cela permet à vStream de proposer une section "Films(SAGA)"


#### _GENRES_

Le genre de la vidéo, tel que :<br>
Action, Aventure, Fantastique, Animation, Drame, Horreur, Comédie, etc.

Une vidéo peut appartenir à plusieurs genre, il faut alors utiliser des crochets :<br>
`['Action', 'Aventure', 'Science-Fiction']`

Par exemple : 
```
CAT;TMDB;TITLE;YEAR;GENRES;URLS
film;311324;La Grande muraille;2016;['Action', 'Aventure', 'Fantastique'];https://uptobox.com/9ehpwahrukzb
film;293167;Kong : Skull Island;2017;['Aventure', 'Fantastique'];https://uptobox.com/tk29o00mjsbo
```


L'utilisation des identifiants de genre de TMDB est supportée, ce qui donne pour l'exemple précédent : <br>
['Action', 'Aventure', 'Science-Fiction'] => [28, 12, 14]

```
CAT;TMDB;TITLE;YEAR;GENRES;URLS
film;311324;La Grande muraille;2016;[28, 12, 14];https://uptobox.com/9ehpwahrukzb
film;293167;Kong : Skull Island;2017;[12, 14];https://uptobox.com/tk29o00mjsbo
```


=> Cela permet à vStream de proposer une section "Films(GENRES)"


#### _GROUPES_
Champ optionnel.<br>

Permet de regrouper des films.<br>
Vous pouvez créer autant de groupes que vous voulez.<br>
Les films seront regroupés selon le nom des groupes.

Un titre de groupe ne doit pas contenir le caractère ':'.


=> Cela permet à vStream de proposer une section "Films(Listes)"


Exemple avec le groupe "Films enfants" : 


```
CAT;TMDB;TITLE;GROUPES;URLS
film;62211;Monstres Academy;"Films enfants";'https://uptobox.com/33q38ha42atu'
film;150540;Vice-versa;"Films enfants";'https://uptobox.com/s422zpq3wu2a'
film;127380;Le Monde de Dory;"Films enfants";'https://uptobox.com/4jwfgz2514s1'
film;301528;Toy Story 4;"Films enfants";'https://uptobox.com/ay6sdsuroao7'
film;457943;Massacre au Pensionnat;;'https://uptobox.com/ph822vx1awyr'
```

_(Noter que le dernier film n'est pas dans le groupe, le champ est resté vide)_


Un film peut appartenir à plusieurs groupes, il faut alors utiliser des crochets.<br>
Exemple : 

```
CAT;TMDB;TITLE;GROUPES;URLS
film;301528;Toy Story 4;['Films enfants', 'DISNEY', 'PIXAR'];'https://uptobox.com/ay6sdsuroao7'
```

=> vStream proposera le même film dans trois listes différentes.


**Deuxième niveau**

Il est possible de définir un deuxième niveau hiérarchique.<br>
Il faut utiliser le séparateur ':'.

Si vous voulez que les dossiers PIXAR et DISNEY soient regroupés dans un premier dossier nommé "Films enfants".<br>
Voici la syntaxe :<br>
'Films enfants:DISNEY'<br>
'Films enfants:PIXAR'


Ce qui donne :

```
CAT;TMDB;TITLE;GROUPES;URLS
film;62211;Monstres Academy;'Films enfants:PIXAR';'https://uptobox.com/33q38ha42atu'
film;150540;Vice-versa;['Films enfants:PIXAR', 'Films enfants:DISNEY'];'https://uptobox.com/s422zpq3wu2a'
```

Ici, cela donnera un dossier "Films enfants" qui contient les deux dossiers PIXAR et DISNEY.<br>
Dans le dossier DISNEY, il y aura le film "Monstres Academy".<br>
Dans le dossier "PIXAR", vous retrouverez les films "Monstres Academy" et "Vice-versa".

Il est possible de donner un alias au groupe "Films enfants", pour ne pas avoir à le répéter.<br>
Par exemple, pour lui attribuer la lettre K (comme Kids), on définie cet alias dans l'entête.


```
CAT;TMDB;TITLE;SAISON;GROUPES={"K":"Films enfants","D":"Diffuseur"};URLS=ht tps://upto box.com/
film;62211;Monstres Academy;Monstres & Cie;'K:DISNEY';'33q38ha42atu'
film;150540;Vice-versa;;['K:PIXAR', 'K:DISNEY'];'s422zpq3wu2a'
serie;66788;13 Reasons Why;4;['Séries préférées', 'D:Netflix'];{1: "h0jydwlc3ylw", 2: "o696srice7d6", 3: "5yxalpd5ajhw"}
```

Dans cet exemple, pour accéder à la série "13 Reasons Why", il faudra passer par le dossier "Diffuseur", puis par le dossier "NETFLIX".
Ou directement dans le dossier "Séries préférées".


_L'outil UpToPaste (**U2P) produit automatiquement ces deux regroupements grâce aux informations TMDB :<br>_
- Réalisateurs
- Diffuseurs (NETFLIX, Canal+, OCS, AppleTV+, Disney+, ...)

=><u>Les alias de groupe "R" et "D" sont réservés dans ce sens : </u>
GROUPES={"R":"Réalisateurs","D":"Diffuseurs"}


## OUTIL

L'outil Up2Paste (**U2P**), permet de créer automatiquement un fichier au bon format, à partir des sources :
- Compte UPTOBOX privé
- Dossier UPTOBOX publique
- fichier CSV


L'outil est disponible ici : https://github.com/Up2Paste/Windows


### PRINCIPE

A partir d'un compte Uptobox ou d'un fichier csv, l'outil produit un fichier texte.<br>
Coller le contenu de ce fichier dans un PasteBin.

Avec un compte pasteBin, vous pouvez mettre à jour un pasteBin existant.<br>
Cela évite de supprimer/ajouter le nouvel identifiant dans vStream.<br>
Et de devoir partager le nouvel  identifiant.


Selon le contenu à récupérer (compte ou fichier csv, films ou séries), <br>
il est nécessaire de préparer la configuration dans le fichier <br>
`\config\makePastebin.cfg`


#### EXPORT DE SÉRIES UPTOBOX
Exemple minimum pour une extraction de séries depuis un compte UptoBox :

```
[keys]
keyUpto = MonTokenUptoBox # RENSEIGNER ICI VOTRE TOKEN UPTOBOX
keyMovieDB = votreCleTMDB  # VOTRE CLEF TMDB si vous en avez une

[RepDistant]
serie = SERIES # Le nom de votre dossier Uptobox qui contient vos séries

[Extract]
film = 0
serie = 1
anime = 0

stockage = 2
#1=repertoire publique UptoBox, 2=compte privé UptoBox, 3=fichier csv

modeTMDB = 2 # Si vous avez renseigné une clé TMDB
#0=mode manuel, 1= semi-automatique, 2 automatique

```


#### IMPORT DE FILMS CSV

Exemple minimum pour l'import de films depuis un fichier CSV :

_**L'import csv n'est possible que pour les films !**_


```
[Config]
name = mesFilms

[keys]
keyMovieDB = votreCleTMDB  # CLEF TMDB si vous en avez une

[Extract]
film = 1
serie = 0
anime = 0

stockage = 3
#1=repertoire publique UptoBox, 2=compte privé UptoBox, 3=fichier csv

modeTMDB = 2
#0=mode manuel, 1= semi-automatique, 2 automatique

# Le fichier csv doit se nommer filesFilms_mesFilms.csv (selon le paramètre '[config] - name' ci-dessus)
# Il doit être constitué des deux colonnes :
# Titre; url

```


### Installation LINUX
Procédure pour une utilisation sous Linux :<br>

```
sudo apt-get install python3-tk
virtualenv -p python3 --no-site-packages venvPastebin
source venvPastebin/bin/activate
pip install requests
pip install pillow
pip install requests-toolbelt
```

Lancement :<br>
`python main.py`


### Installation Windows

Téléchargeable ici pour Windows : [Up2Paste](https://github.com/Kodi-vStream/venom-xbmc-addons/files/5212571/windows.zip) <br>
Vous devez le décompresser dans un chemin court qui ne comporte ni d'espace ni d'accent.<br>

Vous devez également installer manuellement le fichier `ffprobe.exe` dans le dossier \build\ <br>
Pour cela, télécharger la version ffmpeg qui correspond à votre système d'exploitation ici : [FFMPEG](https://www.videohelp.com/software/ffmpeg)<br>
Le fichier `ffprobe.exe` se trouve dans le dossier `\bin` du zip.


Lancement depuis ce programme : U2P.exe


## PARAMETRES AVANCÉS

Avant de lancer le programme, vous devez modifier le fichier **\config\makePastebin.cfg**.

Ci-dessous l'ensemble des paramètres ajustable du fichier.
 
_**[Config]**_<br>

_**name**_ = MonCompte
```
Nom du fichier de sortie
Avec name = MonCompte, le fichier sera nommé 'extractFilm_MonCompte.txt' pour les films et 'extractSerie_MonCompte.txt' pour les séries.
```

_**lang**_ = fr
```
Langue de recherche pour les informations sur TMDB
```

_**certification**_ = 16

```
Définie l'age minimum (inclue) pour qu'un film soit extrait.
```

Les films qui dépassent cette limite sont regroupés dans le fichier _**censure.txt**_

**Vous prenez la responsabilité de recopier les lignes de ce fichier dans votre PasteBin.**

Les lignes en haut d'un PasteBin apparaissent en premier, il est conseillé de les ajouter à la fin.


_**nbFormat**_ = 50

```
Si vous avez déclaré votre token Uptobox, l'outil peut chercher à identifier la résolution des films pour vous les proposer selon un classement.<br>
Cette recherche ne se fait pas pour l'ensemble des fichiers analysés mais par bloc.<br>
Ce paramètre défini le nombre de fichiers à analyser par bloc.<br>
```

**La limite est 100.**

Si vous avez plus de fichiers que cette limite, vous devrez lancer plusieurs fois l'outil.
La valeur 0 permet de désactiver la fonctionnalité.



_**[keys]**_<br>

_**keyMovieDB**_ = XXXX
```
Key TMDB api, afin de produire les informations Genres, Saga, Année, classement par réalisateur, classement par diffuseur (Netflix, Amazon, Canal+, AppleTV+, etc.)
Cette clef est utilisée quelque soir le mode de stockage (1, 2 ou 3)
```

_**keyUpto**_ = YYYY
```
token de votre Compte Uptobox.
```
Cette clef est obligatoire si vos fichiers sont stockés sur un compte Uptobox (mode de "stockage = 2" dans la section [extract] de ce fichier).
Elle est utilisée également avec les autres modes de stockage (2 ou 3) pour retrouver la résolution des films.
(Elle est optionnelle dans ce cas).

_**[Extract]**_<br>
_**film**_ = 1<br>
_**serie**_ = 1<br>
_**anime**_ = 0

```
# Pour activer le type de contenu à extraire (1 pour extraire, 0 sinon)
```
Même s'il est conseillé de générer un fichier par type de vidéos pour une meilleur gestion (mise à jour par exemple),<br>
vous pouvez activer plusieurs contenus qui se retrouveront dans la même extraction.


_**stockage**_ = 2
```
Pour préciser le mode de stockage de vos vidéos à extraire
# 1 = répertoire publique Uptobox
# 2 = compte uptobox (voir le paramètre [RepDistant] pour déclarer les répertoires qui contiennent les vidéos à extraire)
# 3 = fichier csv  (uniquement pour des films)
```

Le fichier csv doit se nommer `filesFilms_MonCompte.csv` (selon le paramètre 'name' de la section [Config])<br>
Il doit être constitué des deux colonnes :<br>
`titre; url`


_**linkFolderFilm**_ = https://uptobox.com/user_public?hash=………
```
L'URL du dossier publique Uptobox qui contient les FILMS à extraire.
Uniquement pour les films. Pour les séries, voir ci-dessous pour l'utilisation d'un fichier.
Pour utiliser ce mode de stockage, vous devez positionner le paramètre "stockage = 1"
```

Vous pouvez également laisser ce paramètre vide et fournir un fichier qui contient une liste de dossiers publiques.<br>
Séries : le fichier doit s'appeler : `listeFolderFichiers_MonCompte.txt`<br>
Films : le fichier doit s'appeler : `listeFolderFilms_MonCompte.txt`<br>
(le suffixe 'MonCompte' dépend du paramètre 'name' défini dans la section [Config])

Le fichier doit être constitué ainsi, sans entête : <br>
`titre;url`

```
VICTOR LESSARD;https://uptobox.com/user_public?hash=………...
AU NOM DU PERE ET DU FILS (1993);https://uptobox.com/user_public?hash=………….
LÉO;https://uptobox.com/user_public?hash=..........
```

_**[Fournisseur]**_<br>
_**url**_ = https://uptobox.com/

```
Optionnel<br>
url de base commune a tous les fichiers du pastebin<br>
L'exemple correspond au mode stockage = 2<br>
```


_**modeTMDB**_ = 0
```
Mode de traitement des résultats TMDB
# 0 => mode manuel : une fenêtre s'ouvre pour choisir les médias si la recherche renvoie plusieurs résultats.
# 1 => mode semi-automatique, prend le premier résultat trouvé si moins de 3 résultats, sinon propose une liste de sélection.
# 2 => mode automatique : prend le premier résultat trouvé.
```

_**Retrouver dans le fichier "resultMap.csv", les noms de fichiers dont la syntaxe n'a pas permis de retrouver le nom de la vidéo.**_

Également, si les informations retrouvées ne correspondent pas au film, vous pouvez demander le rescan du film.<br>
Pour cela, il faut sélectionner la ligne dans le fichier pastebin créé, puis la copier dans un fichier film_MonCompte.txt a l'intérieur du répertoire "correction scan". Ainsi le film sera proposé pour une sélection manuelle des informations lors du prochain scan.


_**[RepDistant]**_<br>
_**serie**_ = SERIES<br>
_**film**_ = FILMS<br>
_**anime**_ = ANIMES<br>

```
Avec le mode stockage=2, le nom des répertoires sur votre compte uptobox.
```

_**groupe**_ = REP_

```
Permet de définir le préfixe des noms de groupes de votre compte Uptobox qui doivent être conservés dans vStream.<br>
Si par exemple vous nommer un dossier `REP_Mes films à voir` dans un votre dossier `FILMS`, un dossier `Films à voir` sera créé dans vStream.
```

Les fichiers qui se trouvent dans les autres dossiers de votre compte seront bien importés également, mais sans conservation des dossiers.


_**[Logger]**_<br>
_**niveau**_ = info
```
# info ou debug
```
Niveau d'information dans les log.
Retrouver dans le fichier "activity.log", les log de niveau "error"


#### FICHIERS CRÉES
Avec le paramètre "name = test", les fichiers générés seront : <br>


- \extractPastebin\extractFilm_test.txt => Fichier au format pastebin pour les films
- \extractPastebin\extractSerie_test.txt => Fichier au format pastebin pour les séries
- \extractPastebin\extractAnime_test.txt => Fichier au format pastebin pour les séries
- \bd\mediaVstream_test.bd => historique des recherches TMDB utilisé lors des extractions suivantes
- errorFilm.txt => liste des films sans resultat de recherche TMDB
- errorSerie.txt => liste des séries sans resultat de recherche TMDB
- resultMap.csv => les noms de fichiers dont la syntaxe n'a pas permis de retrouver le nom du média


# RAPPEL

Il peut être important de choisir son hébergeur en fonction du pays de résidence de ses serveurs.

https://www.phonandroid.com/hadopi-savoue-desarmee-face-aux-nouveaux-moyens-de-piratage.html<br>
https://www.zoneadsl.com/dossiers/maison-connectee/hadopi-les-pieges-a-eviter-et-comment-contourner-la-loi.html<br>
https://www.aeres-evaluation.fr/risques-telechargement-ddl-torrent/<br>
https://syskb.com/meilleurs-sites-telechargement-direct/ (dernier paragraphe)

