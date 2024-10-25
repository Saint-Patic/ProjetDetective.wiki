# Graphique de classe UML : ProjetDetective
## Texte explicatif du graphique de classe UML


Le cœur de notre diagramme est l'Enquête(classe). Elle est au cœur du diagramme car elle représente ce que le client veut traiter principalement et ce à quoi tous les autres éléments sont liés directement ou non. C'est notre sujet principal.
Les Evènements(classe) composent les différentes enquêtes. Ils reprennent tous les évènements qui se sont passés à partir de l'évènement 0, qui correspond à l'ouverture de l'enquête.


Une enquête, en plus de ses attributs, a des Personne(classe) qui lui sont liées.
Parmi les Personnes(classe), nous avons les Criminels(classe), les Employés(classe), les Suspects(classe) et les Témoins(classe). Chacune de ses classes hérite des attributs de la classe mère Personne(classe) en plus de spécifier ses propres attributs plus relatifs a l'enquête (Comme le grade des employés, la fiabilité d'un témoin, ...).


Une enquête a également des Preuves(classe) qui lui sont associées. Elles sont identifiée par un ID en plus de leur nom afin d'être retrouvable dans n'importe quelle enquête et pour pouvoir faire des liens entre plusieurs crimes.