# En cas d'erreurs

Lors de l'exécution de Discord Shell, des erreurs peuvent apparaitre, dans ce cas, tenter ces potentielles solutions ou signaler le problème en créant une Issue.

* Mettez à jour NodeJS vers la version 15 (ou +)
> Vous pouvez obtenir votre version actuelle de NodeJS en écrivant la commande `node -v` dans un terminal normal.
> Le fait d'utiliser une trop vieille version peut afficher ce genre d'erreurs :
> - `SyntaxError: Unexpected token '.'` (NodeJS v12)
> - `SyntaxError: Unexpected token (` (NodeJS v4)
> - `SyntaxError: Unexpected token =>` (NodeJS v0.12.18)

* Activer les intents (pour un bot)
> Si vous recevez une erreur "Members didn't arrive in time", c'est peut-être lié à ça.
> Comment les activer --> https://docs.zeltux.net/tutorials/installation/privileged-intents

* Réinstaller le shell
> Vous pouvez tenter une réinstallation du shell, au cas où certains fichiers internes se seraient cassés.
> Notez que votre token Discord est dans un [dossier séparé](https://github.com/johan-perso/discord-shell/wiki#chemin-des-fichiers), il ne sera pas supprimé pendant la désinstallation.
> Pour désinstaller et réinstaller le shell, effectuer ces deux commandes dans un terminal :
> - `npm uninstall shelldiscord -g`
> - `npm install shelldiscord@latest -g`

* Des fichiers peuvent être manquants
> Si vous rencontrer ce genres d'erreurs, vous devrez potentiellement réinstaller le shell :
> - `Error: Cannot find module '*\discordshell\index.js'`
> - `Error: Cannot find module '*'`

