### Script Bash par Venom ###
```bash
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

### Script Bash par 1shad ###
```bash
#!/bin/sh

#
# exemples d'utilisation:
# $ json.sh -t "les bracelets rouges"
# $ json.sh -t "les bracelets rouges" -c 2 -p 8080 -i localhost
#

text=""
ip="localhost"
port="8080"
categorie="1"


# ecrit un message d'aide
usage() {
    echo "Usage: json.sh [-hipc] [ -t <TEXT> ]"
    echo ""
    echo "      -h: Affiche ce message d'aide"
    echo "      -i: Adresse ip de Kodi (default: localhost)"
    echo "      -p: Le port (default: 8080)"
    echo "      -c: La catégorie (1:film, 2:series et mangas, 3:divers; default: 1)"
    echo "      -t: Le text à rechercher"
    echo ""
    exit 1
}

# recupere les paramètres de la ligne de commande
while getopts c:t:i:p: option ; do
    case "$option" in
    c)
        opt_c=1
        categorie="${OPTARG}"
        ;;
    t)
        opt_t=1
        text="${OPTARG}"
        ;;
    i)
        opt_i=1
        ip="${OPTARG}"
        ;;
    p)
        opt_p=1
        port="${OPTARG}"
        ;;
    *)
        usage
        ;;
    esac
done

# sort et affiche le message d'aide si aucune option n'est choisie
# ou que le texte a rechercher est vide
if [ $(( opt_c + opt_t + opt_i + opt_p )) -eq 0 ] || ! [ -n "$text" ] ; then
    usage
fi

# sort et affiche le message d'aide si le paramètre catégorie n'est pas 1 ou 2 ou 3
if ! ( echo "$categorie" | grep -E '^[123]$' >/dev/null) ; then
    usage
fi

# execute la requete
curl -i \
-H "Accept: application/json" \
-H "Content-Type:application/json" \
-X POST --data '{"jsonrpc":"2.0","method":"GUI.ActivateWindow","params":{"window":"videos","parameters":["plugin://plugin.video.vstream/?function=searchMovie&sCat='"$categorie"'&searchtext='"$text"'&site=globalSearch"]},"id":"1"}}' http://${ip}:${port}/jsonrpc?request=
```

### Script Php par thib5 ###
```php
<?php
function Vstream($Film) {
$url = "http://192.168.1.2:8080/jsonrpc?request=";
$data = '{"jsonrpc":"2.0","method":"GUI.ActivateWindow","params":{"window":"videos","parameters":["plugin://plugin.video.vstream/?function=searchMovie&sCat=1&searchtext='.$Film.'&site=globalSearch"]},"id":"1"}}';
$options = array( 'http' => array(
                  'header'  => "Content-Type: application/json\r\n",
                  'method'  => 'POST',
                  'content' => $data));
$context  = stream_context_create($options);
$result = file_get_contents($url, false, $context);
return $result;
echo str_replace(" "," ",$Film);
echo $Film;

}
$curl = curl_init();
// Set some options - we are passing in a useragent too here
curl_setopt_array($curl, array(
    CURLOPT_RETURNTRANSFER => 1,
    CURLOPT_URL => 'http://thib5.com:7070/rest/items/VstreamMovie/state',
    CURLOPT_USERAGENT => 'Codular Sample cURL Request'
));
// Send the request & save response to $resp
$resp = curl_exec($curl);
// Close request to clear up some resources
curl_close($curl);

Vstream($resp)

?>
```

Vous pouvez retrouver la conversation : https://github.com/Kodi-vStream/venom-xbmc-addons/issues/1966