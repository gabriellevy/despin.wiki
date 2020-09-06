[A faire](A-faire)

## Organisation des classes

Le moteur est séparé en 3 grandes groupes distincts : les classes de génération, les classes de structure, et les classes d'exécution.

### Classe de génération

Ces classes concernent la création de la structure complète du jeu. Elles sont donc exécutées en tout début de partie lors du chargement. Elles ne sont ensuite plus nécessaires et peuvent (doivent?) être supprimées.

La classe GenHistoire doit systématiquement être surclassée pour chaque histoire car c'est elle qui génère tous les évenments et effets c'est à dire tout le level design spécifique au jeu.


### Classe de structure

Groupe de classe principal qui contient toute la structure générée en début de partie puis peut varier si l'histoire a des événements dynamiques. 

Certaines de ses classes peuvent être surclassées pour des comportements spécifiques mais cela reste minoritaire.

### Classes d'exécution et d'affichage

Toutes les classes qui commencent par 'Exec'.

Elles prennent l'histoire générée puis l'exécutent et gèrent l'affichage.

Ces classes ne doivent pas être surclassées pour créer une nouvelle histoire mais elles peuvent l'être si on veut changer l'affichage.
