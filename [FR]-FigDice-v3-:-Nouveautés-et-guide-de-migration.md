10 mars 2017 - https://figdice.github.io/
*par Gabriel*

# Passage en v3
FigDice, le moteur de *templating* en PHP, était actif en version 2 depuis plusieurs années, avec seulement des évolutions mineures.

Le projet a livré tout récemment une version 3.0, dont la principale avancée est la possibilité de pré-compiler (manuellement ou à la volée) les feuilles de *templates*. Le gain en performance est important puisque la phase d'analyse du fichier source n'est effectuée qu'une seule fois, et le moteur peut ensuite directement rejouer le *template* pré-compilé pour servir chaque visite.


# Modifications dans l'API

La grammaire des *templates* est restée la même.

L'API a été modifiée comme suit :

- Les Filtres s'enregistrent au moyen d'une Factory, sur le même mode que les Feeds ou les Functions auparavant (en remplacement de la simple spécification du répertoire contenant tous les fichiers de filtres).

- La classe `View` possède désormais une methode `setCachePath` en remplacement de l'ancienne `setTempPath`. Cette dernière n'était utile que pour la pré-compilation des dictionnaires de phrases pour l'internationalisation. La nouvelle méthode sert ce même but, mais permet en plus de gérer la mise en cache des *templates* analysés, après construction de leur arbre de directives. Il suffit de spécifier le répértoire de stockage des *templates* pré-compilés, et le répertoire racine de tous les fichiers sources de *templates* de votre application de façon à ce que les inclusions d'un *template* pré-compilé dans un autre fonctionnent.

- Enfin, toutes les classes de *Functions* programmées changent de signature. Elles s'appuient désormais sur la nouvelle classe `Context` en remplacement de l'objet `ViewElementTag` précédemment. Ce `Context` est une nouvelle notion qui permet une meilleure abstraction lors de la phase de production du résultat du *template*, en supprimant les références croisées d'un nœud à l'autre.


# Conclusion

Le moteur FigDice, puissant et résilient, était apprécié pour sa syntaxe expressive et agréable.

Cette nouvelle série 3.x ouvre la porte à de nouvelles améliorations, y compris concernant les performances, avec son arbre abstrait repensé. En particulier, l'analyseur syntaxique pourra maintenant être détaché comme un module séparé et laisser la possibilité d'analyser des *template* en HTML sans exiger la rigueur actuelle dans les fermeture propre des balises.

