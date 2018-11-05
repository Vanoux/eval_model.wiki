## Choix techniques / technologies utilisées :

- MySql
- Gearhost
- PHP Symphony
- PHP Unit
- Twig
- Bootstrap css

En ce qui concerne le choix de PHP, c'est un langage très répandu. De plus, L’architecture MVC(Modèle Vue Contrôleur) que propose le Framework Symfony, permet de découper le code représentant la logique métier de l’application et le code de présentation des vues. Ainsi, un autre développeur web voir même un un intégrateur web n’aura aucun mal à intervenir sur la partie présentation (vues) du projet, sans avoir à intervenir sur des fichiers PHP plus complexes. Symfony favorise aussi la création de tests automatisés (tests unitaires avec phpUnit). IL intègre des mesures de sécurité préventives pour lutter contre les failles et attaques XSS, CSRF et injection SQL. On  renforcera ces mesures en utilisant une solution de template personnalisée comme par exemple Twig. Twig utilise sa propre syntaxe de modèle qui sert de défense contre les injections de code dans du HTML.
Pour le Css, on utilisera Bootstrap, toujours dans l'idée d'utiliser des langages répandu et facilement maintenable.



