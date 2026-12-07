Pour l'injection de dépendances, quand une classe crée elle-même ce dont elle a besoin avec new, par exemple un accès à une base de données ou un service de notifications, elle est trop collée à une implémentation précise.

Tout d’abord, si on veut changer de mécanisme, il faut modifier la classe cliente, et les tests deviennent vite galère parce qu’on ne peut pas facilement mettre une fausse implémentation à la place de la vraie.

L’injection de dépendances règle ça en laissant un élément extérieur donner les dépendances à l’objet au lieu qu’il les fabrique lui-même. Ensuite, en Java, on fait souvent ça par le constructeur pour que les dépendances soient obligatoires dès le début, ou par un setter si on peut les changer après, en passant de préférence par des interfaces. Par exemple, un service de commande reçoit un service de notification dans son constructeur, comme ça il envoie de vrais mails en vrai usage et utilise une version de test quand on teste le code.

Un de ses plus grands points forts, c’est que ça réduit le couplage, ça facilite les tests et on voit tout de suite de quoi la classe a besoin. Par contre, quand le projet grossit avec plein de classes et de dépendances, assembler tout à la main peut vite devenir lourd si on n’a pas une bonne organisation ou un outil dédié.

