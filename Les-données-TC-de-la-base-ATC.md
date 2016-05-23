Le [principe de fonctionnement de la base ATC a été décrit en détail en 2014](http://mim.cete-aix.fr/IMG/pdf/Base_ATC_Architecture_Fonctionement_v2.pdf).

Pour les données provenant d'open data TC structuré, les données actuelles GTFS et NEPTUNE ont été importées via [l'application CHOUETTE](http://www.chouette.mobi), pour plusieurs raisons:
- possibilité d'importer des données aux 2 formats GTFS et Neptune
- réutilisation de scripts SQL écrits dans la BD de l'application Chouette, en 2013 lors d'un stage, pour calculer des indicateurs associés aux arrêts de transport, qui font partie des données publiées dans la base ATC : nombre d'habitants autour des arrêts, nombre de passages aux arrêts, amplitude horaire...

Dans Chouette, les données de chaque réseau de TC sont dans un schéma séparé, sur lequel on applique les scripts SQL pour calcul les indicateurs.
L'architecture actuelle n'est pas satisfaisante: il serait plus clair et plus maintenables de calculer ces indicateurs en dehors de la base ATC, en utilisant [la librairie gtfslib-python](https://github.com/afimb/gtfslib-python), conçue précisément pour cela. Cela pourrait impliquer de convertir en amont des données en GTFS (mais les dernières données open data qui restaient publiées uniquement en NEPTUNE étaient celles des Bouches-du-Rhône, qui sont [désormais également publiées en GTFS](http://www.lepilote.com/fr/open-data/83)).
Pour mémoire, les indicateurs sont les suivants:
- Nbhab_300m : Nombre d’habitants situés dans un rayon de 300 m à vol d’oiseau du quay 
- Min_time : Heure minimale du premier passage au quay 
- Max_time : Heure maximale du dernier passage au quay
Amplitude : Amplitude maximale entre le premier passage et le dernier passage au quay sur une journée
Nbpas_intr : Nombre de passages maximum en moyenne journée ( 09h30 – 16h29 )
Nbpas_pnte : Nombre de passages maximum en heure de pointe ( 07h30 - 9h29 / 16h30 -19h59 )
Nbpas_crse : Nombre de passages maximum en heure creuse ( 00h00 - 7h29 / 20h00 - 23h59 )
Nbpas_tot : Nombre total de passages sur la journé
Ces indicateurs n'ont par ailleurs pas vocation, a priori, à figurer dans la BATO.

La base ATC incluait également des données sur les regroupements d'arrêts en arrêts commerciaux et les lignes, qui ne sont pas dans le périmètre de la BATO: seule la table baseatc_quays est réutilisée dans la BATO.


