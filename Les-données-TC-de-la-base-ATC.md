## architecture
Le [principe de fonctionnement de la base ATC a été décrit en détail en 2014](http://mim.cete-aix.fr/IMG/pdf/Base_ATC_Architecture_Fonctionement_v2.pdf).

Pour les données provenant d'open data TC structuré, les données actuelles GTFS et NEPTUNE ont été importées via [l'application CHOUETTE](http://www.chouette.mobi), pour plusieurs raisons:
- possibilité d'importer des données aux 2 formats GTFS et Neptune
- réutilisation de scripts SQL écrits dans la BD de l'application Chouette, en 2013 lors d'un stage, pour calculer des indicateurs associés aux arrêts de transport, qui font partie des données publiées dans la base ATC : nombre d'habitants autour des arrêts, nombre de passages aux arrêts, amplitude horaire...

## calculs d'indicateurs
Dans Chouette, les données de chaque réseau de TC sont dans un schéma séparé, sur lequel on applique les scripts SQL pour calcul les indicateurs.
L'architecture actuelle n'est pas satisfaisante: il serait plus clair et plus maintenables de calculer ces indicateurs en dehors de la base ATC, en utilisant [la librairie gtfslib-python](https://github.com/afimb/gtfslib-python), conçue précisément pour cela. Cela pourrait impliquer de convertir en amont des données en GTFS (mais les dernières données open data qui restaient publiées uniquement en NEPTUNE étaient celles des Bouches-du-Rhône, qui sont [désormais également publiées en GTFS](http://www.lepilote.com/fr/open-data/83)).
Pour mémoire, [8 indicateurs sont calculés actuellement](https://github.com/BATO-FR/lancement/blob/master/indicateurs_ATC_quays).
Ces indicateurs n'ont par ailleurs pas vocation, a priori, à figurer dans la BATO.

La base ATC incluait également des données sur les regroupements d'arrêts en arrêts commerciaux et les lignes, qui ne sont pas dans le périmètre de la BATO: seule la table baseatc_quays est réutilisée dans la BATO.
Au total, la table Quays comprend 33 colonnes dont 8 pour les indicateurs ; les 25 autres sont issues du [modèle d'arrêt partagé de l'AFIMB](http://www.developpement-durable.gouv.fr/Reutilisation-des-donnees.html)

## modèle de données
Pour la version 0 de la Bato, 3 tables ont été produites avec le même modèle de table Quays : 
- la partie open data
- la partie OpenStreetMap
- la fusion des deux

## source open data
La partie open data utilisée pour la Bato fin 2015 comprend:
- [22 fichiers CSV ou SIG](https://github.com/BATO-FR/lancement/blob/master/atc-bato-SIG2015.csv)
- [44 fichiers structurés GTFS ou Neptune](https://github.com/BATO-FR/lancement/blob/master/atc-bato-opendata2015.csv)

## source OSM
A noter qu'un [diagnostic sur le modèle de données d'arrêts de transport public présentes dans la base OpenStreetMap](http://mim.cete-aix.fr/spip.php?article416) a été fait par Christophe Duquesne, Aurige, notamment en vue de comparer avec les normes européennes existantes. 
La partie OpenStreetMap a été produite en exécutant un seul des [scripts développés par Frédéric Rodrigo en 2014](http://www.cete-mediterranee.fr/tt13/www/spip.php?article358), qui permettent d'extraire toutes les données (TC mais aussi stationnement, covoiturage etc.), le [script STOP.SQL](https://github.com/BATO-FR/lancement/blob/master/stop.sql) - directement sur une base importée depuis un fichier .pbf pour la France, sans utiliser overpass - ; 
ce script n'extrait que les stops qui font partie d'une relation public_transport /




## reste à faire...
Il faudra, pour la BATO, compléter par les arrêts de TC qui ne sont pas dans une relation public_transport, mais simplement des nodes highway=bus_stop , ou railway=halt, station ou tram_stop .
Il faudrait également compléter par les ports et les aéroports.
En outre, cette V0 ATC_BATO ne contient que les données pour la Métropole et doit être complétée pour l'Outre-Mer.

