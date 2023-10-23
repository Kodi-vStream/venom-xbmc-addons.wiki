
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
Un menu propose : 
"Ajouter un dossier PasteBin".<br>
Saisissez un nom pour vous rappeler l'utilisation de ce groupe, par exemple : "Films".<br>
Cela permet de facilement l'identifier lorsque vous aurez créé plusieurs dossiers.

Entrer dans le dossier que vous venez de créer.
Utiliser l'action "Ajouter un lien PasteBin".<br>
Saisissez le code du pasteBin.<br>
Par exemple, pour un pasteBin à l'adresse http://pastebin.com/abcxyz456, vous devez saisir : _**abcxyz456**_<br>
Vous pouvez renseigner plusieurs liens pastebin dans un même dossier.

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

Les genres TMDB FILMS
```
ID  Genre
28  Action
12  Adventure
16  Animation
35  Comedy
80  Crime
99  Documentary
18  Drama
10751   Family
14  Fantasy
36  History
27  Horror
10402   Music
9648    Mystery
10749   Romance
878 Science Fiction
10770   TV Movie
53  Thriller
10752   War
37  Western
```
Les genres TMDB SÉRIES
```
ID  Genre
10759   Action & Adventure
16  Animation
35  Comedy
80  Crime
99  Documentary
18  Drama
10751   Family
10762   Kids
9648    Mystery
10763   News
10764   Reality
10765   Sci-Fi & Fantasy
10766   Soap
10767   Talk
10768   War & Politics
```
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


L'outil et son utilisation sont disponibles ici : https://github.com/Up2Paste/Windows

