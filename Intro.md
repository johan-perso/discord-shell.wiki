# Discord Shell

Discord Shell est un client Discord fait pour être utilisable depuis son terminal sous la forme d'un shell. Le but est de pouvoir entrer des commandes pour se connecter, envoyer des messages, etc.


### Installation

Exécuter la commande `npm i shelldiscord@latest -g` pour installer le shell sur votre appareil. Vous pourrez ensuite le démarrer en faisant la commande `discordshell` (ou simplement `ds`). Si vous souhaitez le désinstaller plus tard, vous n'avez qu'à faire `npm uninstall shelldiscord -g`.


### Précaution

Discord Shell est fait pour être utilisés à partir d'un compte de bot (que vous pourrez obtenir depuis [Discord Developers](https://discord.com/developers/applications)), cependant, il est possible d'utiliser un compte utilisateur, malgré que Discord interdise ce genre de choses. Plus d'informations sur la connexion avec un compte utilisateur sur la page de la commande `login`.


### Premier démarrage

Afin de rendre le développement plus simple, une librairie (Discord.js) est utilisé. Au cours du premier démarrage, son code sera légèrement modifié pour rendre le support des comptes utilisateur meilleur.

Le fichier modifié par le shell se situe à : `node_modules/discord.js/src/client/actions/MessageCreate.js`.


### Chemin des fichiers

Discord Shell enregistre certains fichiers sur votre disque afin d'enregistrer certaines configurations. Le chemin utilisé pour enregistrer ces dossiers est différent en fonction du système que vous utiliser :

* Windows : ~\AppData\Roaming\johanstickman-cli\discordshell
* macOS : ~\library\Preferences\johanstickman-cli\discordshell
* Linux : ~\.config\johanstickman-cli\discordshell

Vous pouvez aussi exécuter la commande `exec getConfigPath()` dans le shell pour obtenir ce chemin.