## architecture
Le [principe de fonctionnement de la base ATC a été décrit en détail en 2014](http://mim.cete-aix.fr/IMG/pdf/Base_ATC_Architecture_Fonctionement_v2.pdf).

Pour les données provenant d'open data TC structuré, les données actuelles GTFS et NEPTUNE ont été importées via [l'application CHOUETTE](http://www.chouette.mobi), pour plusieurs raisons:
- possibilité d'importer des données aux 2 formats GTFS et Neptune
- réutilisation de [scripts SQL écrits dans la BD de l'application Chouette](http://mim.cete-aix.fr/spip.php?article363), en 2013 lors d'un stage, pour calculer des indicateurs associés aux arrêts de transport, qui font partie des données publiées dans la base ATC : nombre d'habitants autour des arrêts, nombre de passages aux arrêts, amplitude horaire...

## calculs d'indicateurs
Dans Chouette, les données de chaque réseau de TC sont dans un schéma séparé, sur lequel on applique les scripts SQL pour calculer les indicateurs.
L'architecture actuelle n'est pas satisfaisante: il serait plus clair et plus maintenable de calculer ces indicateurs en dehors de la base ATC, en utilisant [la librairie gtfslib-python](https://github.com/afimb/gtfslib-python), conçue précisément pour cela. Cela pourrait impliquer de convertir en amont des données en GTFS (mais les dernières données de TC open data qui restaient publiées uniquement en NEPTUNE étaient celles des Bouches-du-Rhône, qui sont [désormais également publiées en GTFS](http://www.lepilote.com/fr/open-data/83)).
Pour mémoire, [8 indicateurs sont calculés actuellement](https://github.com/BATO-FR/lancement/blob/master/indicateurs_ATC_quays).
Ces indicateurs n'ont par ailleurs pas vocation, a priori, à figurer dans la BATO.

La base ATC incluait également des données sur les regroupements d'arrêts en arrêts commerciaux et les lignes, qui ne sont pas dans le périmètre de la BATO: seule la table baseatc_quays est réutilisée dans la BATO.
Au total, la table Quays comprend 33 colonnes dont 8 pour les indicateurs ; les 25 autres sont issues du [modèle d'arrêt partagé de l'AFIMB](http://www.developpement-durable.gouv.fr/Reutilisation-des-donnees.html)

## modèle de données
Pour la version 0 de la Bato, 3 tables ont été produites avec le même modèle de table Quays : 
- la partie open data
- la partie OpenStreetMap
- la fusion des deux

## <a name="donnees"></a>données bato-atc V0
Les données de la base sont [téléchargeables dans ce répertoire sous forme de fichiers Shapefiles](http://www.cete-mediterranee.fr/tt13/www/imgarea/bato/): 
- [base_atc_opendata](http://www.cete-mediterranee.fr/tt13/www/imgarea/bato/base_ATC_opendata.zip) contient les arrêts open data (gtfs, neptune, csv, shp, xls...) sur la base du [recensement des sources open data maintenu par le Cerema](http://petitpois.passim.info/poi/search?ack=&k=&q=open+data&w=&s=active) : cf. ci-dessous pour la liste des sources
- [base_osm_complement](http://www.cete-mediterranee.fr/tt13/www/imgarea/bato/base_OSM_complement.zip) contient les arrêts OSM: cf. ci-dessous

La règle de fusion adoptée pour cette base est : 
- garder en priorité les arrêts de référentiels régionaux par rapport aux autres open data (en pratique seul le Stif est dans ce cas: nous n'avons pas gardé les données Transilien ni RATP dans notre base)
- garder en priorité les arrêts open data par rapport à OSM : on supprime les arrêts OSM qui n'ont pas de nom, ou qui ont le même nom qu'un arrêt existant et sont à moins de 100 mètres de cet arrêt

Cette règle très simple donne [une 1ère idée du contenu d'une base nationale d'arrêts de TC](http://www.cete-mediterranee.fr/tt13/www/imgarea/bato/tests-BATO.pdf); évidemment il reste encore beaucoup de travail pour dédoublonner correctement les points (c'est d'ailleurs un des gros intérêts d'un travail collaboratif que d'améliorer collectivement la qualité des données).
Puisque les règles de fusion des sources données seront différentes dans la BATO, nous n'avons pas inclus ici les données fusionnées, néanmoins bien sûr toutes les données sont disponibles sur demande auprès de Patrick Gendre ou Silvio Rousic.

## <a name="datasources"></a>source open data
La partie open data utilisée pour la Bato fin 2015 comprend:
- [22 fichiers CSV ou SIG](https://github.com/BATO-FR/lancement/blob/master/atc_bato_SIG_2015.csv)
- [44 fichiers structurés GTFS ou Neptune](https://github.com/BATO-FR/lancement/blob/master/atc_bato_horaires_2015.csv)

A noter que malheureusement, selon le fonctionnement du portail, le lien indiqué n'est pas toujours le lien vers les données, cela peut être le lien vers la page permettant d'y accéder.

## source OSM
La partie OpenStreetMap a été produite en exécutant un seul des [scripts développés par Frédéric Rodrigo en 2014](http://www.cete-mediterranee.fr/tt13/www/spip.php?article358), qui permettent d'extraire toutes les données (TC mais aussi stationnement, covoiturage etc.), le [script STOP.SQL](https://github.com/BATO-FR/lancement/blob/master/stop.sql) - directement sur une base importée depuis un fichier .pbf pour la France, sans utiliser overpass -.

Point à vérifier (?) : il semble que cette requête stop.sql n'extrait pas tous les stops, il qu'il soit nécessaire de compléter par les arrêts de TC qui ne sont pas dans une relation public_transport, mais simplement des nodes highway=bus_stop , ou railway=halt, station ou tram_stop .

## reste à faire...
Il faudra, pour la BATO, compléter par les arrêts de TC qui ne sont pas dans une relation public_transport, mais simplement des nodes highway=bus_stop , ou railway=halt, station ou tram_stop .
Il faudrait également compléter par les ports et les aéroports.
En outre, cette V0 ATC_BATO ne contient que les données pour la Métropole et doit être complétée pour l'Outre-Mer.

