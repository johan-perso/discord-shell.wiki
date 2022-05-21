## `help`

Cette commande affiche la liste des autres commandes disponibles, ainsi que leur aliases et une description.

<img src="https://us-east-1.tixte.net/uploads/images.johanstickman.com/DiscordShell-help.png" alt="Capture d'écran" width="1000">


## `exec`

Donne la possibilité d'exécuter du code JS à partir d'un lien ou d'un argument, (voir la page dédiée pour plus d'informations). Exemples :

* `exec https://text.johanstickman.com/raw/152-e6d5f4gVWc244TcR`
* `exec console.log(chalk.yellow('Hello world!'))`


## `exit`

Permet de quitter le shell (de la même façon que le raccourci CTRL+C)


## `clear`

Vide le contenu du terminal (de la même façon que le raccourci CTRL+L)


## `version`

Affiche la version actuellement installée de Discord Shell


## `echo`

Répète le texte que vous voulez, permet aussi de répéter les fichiers du dossier `src/` et `config/`. Exemples :

* `echo Hello!`
* `echo {config/token.txt}`


## `ls`

Affiche les fichiers présents dans le dossier `src/` et dans le [dossier de configuration](https://github.com/johan-perso/discord-shell/wiki#chemin-des-fichiers).

<img src="https://us-east-1.tixte.net/uploads/images.johanstickman.com/DiscordShell-ls.png" alt="Capture d'écran" width="1000">


## `connect`

Permet de se connecter à son compte Discord à l'aide de son token. Pour rappel : Discord Shell supporte les comptes de bot, et les comptes utilisateurs malgré qu'ils soient interdits par Discord. Pour obtenir le token de votre compte utilisateur, suivez ce [tuto](https://text.johanstickman.com/v/153-YS0TSjcT85abfa38).

Votre token sera enregistré dans un fichier sur votre disque (faites `echo {config/token.txt}` pour l'obtenir) afin de vous reconnecter automatiquement à chaque utilisation du shell.


## `disconnect`

Supprime votre token de la configuration, vous ne serez donc pas automatiquement reconnecter au prochain démarrage.


## `account`

Affiche des informations sur votre compte (ptdr j'me suis fait ban un double compte en prenant un screen sur un compte utilisateur faite gaffe les bg)

<img src="https://us-east-1.tixte.net/uploads/images.johanstickman.com/DiscordShell-account.png" alt="Capture d'écran" width="1000">


## `select`

Permet d'ajouter un élément à votre sélection active, celle-ci est utilisée lors d'autre commande (telle que `message`).

Utilisation :
* Sélectionner un utilisateur :  `select user:<id de l'utilisateur>`
* Sélectionner un serveur :  `select guild:<id du serveur>`
* Sélectionner un salon :  `select channel:<id du salon>`
* Sélectionner un groupe (compte utilisateur) :  `select group:<id du groupe>`
* Sélectionner un parent (élément au-dessus de la sélection active, par exemple, créateur d'un serveur) : `select parent`


## `active`

Permet d'afficher des informations sur la sélection active. Vous pouvez également utiliser la commande `exec active_selection` pour afficher plus d'informations.

<img src="https://us-east-1.tixte.net/uploads/images.johanstickman.com/DiscordShell-active.png" alt="Capture d'écran" width="1000">


## `friendlist`

Affiche la liste de vos amis (fonction réservée aux comptes utilisateurs).


## `serverlist`

Affiche la liste des serveurs que vous avez rejoints.

<img src="http://us-east-1.tixte.net/uploads/images.johanstickman.com/DiscordShell-serverlist.png" alt="Capture d'écran" width="1000">


## `memberlist`

Affiche la liste des membres à partir du serveur actuellement sélectionnée.

<img src="https://us-east-1.tixte.net/uploads/images.johanstickman.com/DiscordShell-memberlist.png" alt="Capture d'écran" width="1000">


## `messagelist`

Affiche la liste des messages à partir du salon sélectionnée.


## `message`

Permet d'envoyer un message sur le salon sélectionné.


## `dmlist`

Affiche la liste des messages privés (fonction réservée aux comptes utilisateurs).


## `leave`

Quitte la sélection active (si c'est un serveur, on va quitter le serveur).


## `cli-install`

Permet d'installer des CLIs développés par [le créateur de Discord Shell](https://johanstickman.com/cli) sur son appareil.
