# Welcome to the Souslesens wiki!
## Toutlesens# 



### Introduction 
Les graphes sont le meilleur moyen de structurer les données complexes et fortement liées. Le problème est que lorsqu'un graphe contient plus de quelques noeuds et relations il devient vite incompréhensible visuellement. Le graphe est alors un trou noir informationnel. 
Afin de résoudre ce problème, Souslesens en s'appuyant sur la très puissante  librairie d3.Js propose des visualisations variées et des requêtes de toutes sortes pour exploiter la richesse informationnelle de n'importe quel graphe (pour l'instant stocké dans Neo4j)


exemples de graphes dans Souslesens(ces visualisations sont affichées à l'ouverture de Souslesens avant toute sélection)


![exemple de graphe 1](https://github.com/claudefauconnet/souslesens/blob/master/wikiImages/brocolis.png)

![exemple de graphe 2](https://github.com/claudefauconnet/souslesens/blob/master/wikiImages/brocolisAntiq.png)

_Remarques:_ les couleurs représentent le label principal de chaque noeud. Les relations, bien que prises en compte dans le calcul du ForceGraph ne sont pas représentées.
L'analyse visuelle renseignent sur la structure du graphe : soit un graphe compact avec beaucoup de relations croisées, soit un grpahe avec des planètes relativement isolées entourées de sattelites est des planètes isolées ou avec très peu de satellites.
Ce graphe global est explorable plus profondément (voir advanced search -> find patterns)


![exemple de graphe pattern](https://github.com/claudefauconnet/souslesens/blob/master/wikiImages/graphPattern.PNG)




**-------------------------------EN TRAVAUX---------------------------------------**
### Explore the graph from a specific node

### Query graph : advanced queries and graph traversal

### Show properties on the visualisation (graph BI)

### create and modify nodes and relations without any cypher code

##Admin

### import form MongoDB collection to Neo4j (nodes and relations)
### import and export nodes and relations from a Neo4j DB to another
