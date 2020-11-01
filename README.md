# Web semantic project - our chosen dataset: World Happiness

This project is part of our 'Web Semantic' module. 

## Consignes projet 
* [Consignes](https://docs.google.com/document/d/1QL7D6zpCqcbWIOy2oitHO7SfcmTnf1Ps1ncrEOEwWZE/edit)
* [Slides de tout les groupes](https://docs.google.com/document/d/1LE7Jh_jwyxZoCOW7hc7caXb946pYNszV1U9HiaZ6nQA/edit)

## Rendu
* [Diapo happiness report](https://docs.google.com/presentation/d/1xv-MBmoSdE04zFjmj5UKY_AnCqqhu3dZnK-nblnLPl4/edit)
* Etape 1 : [sur dataset avec seulement l'année 2017 présenté à l'oral](https://github.com/RoxaneKM/web-semantic-project/blob/master/README.md#etape-1)
* Etape 2: [sur dataset avec seulement l'année 2017 (présenté à l'oral)](https://github.com/RoxaneKM/web-semantic-project/blob/master/README.md#etape-2)
* [Etape 1 et 2 refait avec dataset contenant les années 2015, 2016 et 2017](https://github.com/RoxaneKM/web-semantic-project#new-update--ann%C3%A9es-2015-2016-et-2017)
* [Etape 5](https://github.com/RoxaneKM/web-semantic-project/blob/master/README.md#etape-5)

## Dataset 
* Source du dataset : [https://www.kaggle.com/unsdsn/world-happiness](https://www.kaggle.com/unsdsn/world-happiness)

## *NEW UPDATE* : Années 2015, 2016 et 2017
* [Dataset format au format CVS](https://github.com/RoxaneKM/web-semantic-project/blob/master/happiness.csv)
* [Dataset au format ttl](https://github.com/RoxaneKM/web-semantic-project/blob/master/happiness.ttl)
* [Mapping sparql](https://github.com/RoxaneKM/web-semantic-project/blob/master/mapping.rq)

### Requêtes 

#### Top 10 
*Top 10 des pays les plus heureux pour les années 2015, 2016 et 2017*
* [Lien code](https://github.com/RoxaneKM/web-semantic-project/blob/master/top10.rq)
* [Résultat de la requête](https://github.com/RoxaneKM/web-semantic-project/blob/master/resultats_requetes/top10.txt)

#### Rang par année
*Afficher tout les pays ainsi que leur rang pour les années 2015, 2016 et 2017*
* [Lien code](https://github.com/RoxaneKM/web-semantic-project/blob/master/rank_by_year.rq)
* [Résultat de la requête](https://github.com/RoxaneKM/web-semantic-project/blob/master/resultats_requetes/rank_by_year.txt)

#### Rang de bonheur des pays ayant eu des catastrophes naturels
*Pour chaque pays, afficher leur rang et le nomlbre de tsunamis et d'éruptions volcaniques*
* [Lien code](https://github.com/RoxaneKM/web-semantic-project/blob/master/catahappiness.rq)
* [Résultat de la requête](https://github.com/RoxaneKM/web-semantic-project/blob/master/resultats_requetes/catahappiness.txt)

#### Rang et facteur le plus important
*Pur chaque pays, afficher son rang et par ordre d'important les facteurs contribuant au bonheur : le PIB, l'espérance de vie et la famille*
* [Lien code](https://github.com/RoxaneKM/web-semantic-project/blob/master/rank_most_important.rq)
* [Résultat de la requête](https://github.com/RoxaneKM/web-semantic-project/blob/master/resultats_requetes/rank_most_important.txt)

#### Comparaison avec le bonheur moyen
*Pour chaque pays afficher s'il est en dessous ou au dessus de la moyenne de bonheur, le nombre de tsunamis et d'eruptions volcaniques*
* [Lien code](https://github.com/RoxaneKM/web-semantic-project/blob/master/compare_to_avg.rq)
* [Résultat de la requête](https://github.com/RoxaneKM/web-semantic-project/blob/master/resultats_requetes/compare_to_avg.txt)


## Année 2017 (uniquement)
* Le dataset au format CSV, le mapping et les requêtes sont [ici](https://github.com/RoxaneKM/web-semantic-project/tree/master/happiness2017)

## Commande conversion (windows)
* Commande linux : `tarql mapping.rq >happiness.ttl`
* Pour convertir en utf-8 (si besoin): `Get-Content .\rdf.ttl | Set-Content -Encoding utf8 rdf-utf8.ttl`

## Etape 1 

### Requêtes Sparql

#### 1. Top 10 : Pays les plus heureux
*Afficher les 10 premiers pays les plus heureux.*
* [Lien code](https://github.com/RoxaneKM/web-semantic-project/blob/master/happiness2017/top10.rq)
* [Résultat de la requête](https://github.com/RoxaneKM/web-semantic-project/blob/master/happiness2017/resultats_requetes/top10.txt)
* Commande windows : `sparql.bat --query top10.rq >top10.txt`
* Commande linux : `sparql --query top10.rq >top10.txt`

#### 2. Rang et facteurs les plus important
*Pour chaque pays, affiche par order d'importance les facteurs contribuant au bonheur ainsi que leur pourcentage de par rapport au score final : le PIB, l'espérance, et la famille*
* [Lien code](https://github.com/RoxaneKM/web-semantic-project/blob/master/happiness2017/rank_most_important.rq)
* [Résultat de la requête](https://github.com/RoxaneKM/web-semantic-project/blob/master/happiness2017/resultats_requetes/rank_most_important.txt)
* Commande windows : `sparql.bat --query rank_most_important.rq >rank.txt`
* Commande linux : `sparql --query rank_most_important.rq >rank.txt`

## Etape 2

### Liaison avec d'autres datasets des autres groupes

* Lien avec [le dataset tsunamis](https://gitlab.univ-nantes.fr/E149741M/tsunami_web-semantique)
* Lien avec [le dataset eruptions volcanoniques](https://drive.google.com/file/d/1mdwR0lJl0puJw9vYmi_Y2Tal-qZM_Pa5/view)

### Requêtes liant les 3 datasets

#### Le rang des pays ayant eut des tsunamis ou des éruptions volcaniques
*Pour chaque pays afficher le rang des pays pour les années 2015, 2016 et 2017 ainsi que le nombre total de tsunamis et de volcans.*
* [Lien code](https://github.com/RoxaneKM/web-semantic-project/blob/master/happiness2017/catahappiness.rq)
* [Résultat de la requête](https://github.com/RoxaneKM/web-semantic-project/blob/master/happiness2017/resultats_requetes/catahappiness.txt)
* Command windows : `sparql.bat --query catahappiness.rq >catahappiness.txt` 
* Command linux : `sparql --query catahappiness.rq >catahappiness.txt` 

#### Le rang des pays ayant eu des tsunamis ou des volcanos en 2017
*Pour chaque pays afficher le rang des pays ainsi que le nombre total de tsunamis et de volcans en 2017.*
* [Lien code](https://github.com/RoxaneKM/web-semantic-project/blob/master/happiness2017/catahappiness2017.rq)
* [Résultat de la requête](https://github.com/RoxaneKM/web-semantic-project/blob/master/happiness2017/resultats_requetes/catahappiness2017.txt)
* Command windows : `sparql.bat --query catahappiness2017.rq >catahappiness2017.txt` 
* Command linux : `sparql --query catahappiness2017.rq >catahappiness2017.txt` 
 
## Etape 5 
Définition du [VoID.ttl](https://github.com/RoxaneKM/web-semantic-project/blob/master/VoID.ttl) pour décrire le dataset.

## Groupe
* [RoxaneKM](https://github.com/RoxaneKM)
* [Pagotste](https://github.com/Pagotste)
