Le [principe de fonctionnement de la base ATC a été décrit en détail en 2014](http://mim.cete-aix.fr/IMG/pdf/Base_ATC_Architecture_Fonctionement_v2.pdf).

Pour les données provenant d'open data TC structuré, les données actuelles GTFS et NEPTUNE ont été importées via [l'application CHOUETTE](http://www.chouette.mobi), pour plusieurs raisons:
- possibilité d'importer des données aux 2 formats GTFS et Neptune
- réutilisation de scripts SQL écrits dans la BD de l'application Chouette, en 2013 lors d'un stage, pour calculer des indicateurs associés aux arrêts de transport, qui font partie des données publiées dans la base ATC : nombre d'habitants autour des arrêts, nombre de passages aux arrêts, amplitude horaire...

L'architecture actuelle n'est pas satisfaisante: il serait plus clair et plus maintenables de calculer ces indicateurs en dehors de la base ATC, en utilisant [la librairie gtfslib-python](https://github.com/afimb/gtfslib-python), conçue précisément pour cela. Cela pourrait impliquer de convertir (mais les dernières données open data qui restaient publiées uniquement en NEPTUNE étaient celles des Bouches-du-Rhône, qui sont [désormais également publiées en GTFS](http://www.lepilote.com/fr/open-data/83)).

Ces indicateurs n'ont par ailleurs pas vocation, a priori, à figurer dans la BATO.

La base ATC incluait également des données sur les regroupements d'arrêts en arrêts commerciaux et les lignes, qui ne sont pas dans le périmètre de la BATO: seule la table baseatc_quay est réutilisée dans la BATO.

