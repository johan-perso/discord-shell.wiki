La commande `exec` permet l'utilisation de script JS, qui seront ""évalué"" dans le shell.

Cette commande peut s'utiliser de 3 manières :

* `exec`
> Vous emmène dans un "environnement" d'exécution, vous pourrez en sortir en utilisant `exit()`.

* `exec <code JS>`
> Permet d'exécuter du code JS à partir des arguments, vous renvoie à la zone d'écriture de commande lorsque l'exécution a terminé (si code non asynchrone).

* `exec <lien>`
> Permet d'exécuter du code JS à partir d'un lien.
> Exemple : `exec https://text.johanstickman.com/raw/178-eWP0W15PZ7eY6T7j`


## Exécution à partir d'un lien

L'exécution à partir d'un lien peut être TRÈS dangereuse, puisqu'en l'utilisant, vous acceptez qu'un script écrit par quelqu'un dans le monde fasse ce qu'il veuille : cela peut être de bonnes, comme de mauvaises choses (virus, token grabber, ...)


### Vérification du code

Avant d'exécuter le code, Discord Shell fait une vérification du code (bon elle sert quasi à rien vu que c'est plutôt simple de passer outre).

En cas de code "malveillants", vous en serez d'abord alertéet le shell vous demandera une confirmation.


### Retour à la demande de commande

Lors de l'exécution de ce genre de script, le shell **ne va pas** retourner automatiquement à l'accueil. Il est donc (très fortement) recommandé d'appeler la fonction `finishCommand` au moment où votre script est censé s'arrêter (voir la fonction interne associée pour plus d'info).


## Fonctions internes

Discord Shell dispose de quelques fonctions dans son code que vous pouvez utiliser dans le vôtre :

* ⚠️ `finishCommand(<retourner au menu d'accueil ?>)`
> Finaliser une commande ou un script, cette fonction **DOIT** être exécutée à la fin d'un script.

> Noter que lorsqu'une commande est exécuté depuis les arguments Discord Shell, celle-ci ne devrait pas retourner au menu d'accueil.

> Vous devrez être able à utiliser la variable `reAsk` (exemple, `finishCommand(reAsk)`) pour laisser le shell juger de s'il faudrait retourner à l'accueil ou non.

* `setTerminalTitle(<titre>)`
> Change le titre (ne fonctionne pas dans tous les terminaux).

* `getConfigPath()`
> Affiche le [chemin de la configuration](https://github.com/johan-perso/discord-shell/wiki#chemin-des-fichiers) (différent selon l'OS utilisé).

* `runCommand(<commande>)`
> Effectue une commande du shell, notez que toutes les commandes sont faites pour retourner au menu principal à leur fin d'exécution.

* (async) `getDiscordAccountInfo_fromAPI(<token>)`
> Obtient des informations sur un compte Discord à partir d'un token.

* (async) `getFriends(<token>)`
> Obtient la liste d'amis d'un compte Discord à partir de son token.

* (async) `getDms(<token>)`
> Obtient la liste des dms et groupe à partir d'un token Discord.

* (async) `getFromId(<id>, <type>)`
> Obtient des informations sur un identifiant, le type doit faire partie de cette liste : "user", "guild", "channel", "group".

* (async) `confirm(<message>, <valeur par défaut>)`
> Effectue une demande de confirmation, la valeur par défaut doit être "true" ou "false".
> La fonction retournera "true" si confirmé, et "false" si annulé.


## Modules internes

Pour l'utilisation de Discord Shell, quelques libraires sont utilisés (voir le fichier package.json qui les liste). Vous pouvez également utiliser ce genre de librairie dans vos exécutions.

Exemples :

* (utilisation de [Chalk](https://github.com/chalk/chalk/tree/v4.1.2)) `exec console.log(chalk.blue('■■■') + '\n' + chalk.yellow('■■■'))`
* (utilisation de [Moment.js](https://momentjs.com)) `exec console.log(moment().format('[Il est] HH[h]mm'))`
* (utilisation de [node-fetch](https://github.com/node-fetch/node-fetch/tree/v2.6.7)) `exec fetch('http://api.ipify.org/?format=text').then(res => res.text()).then(ip => console.log("Votre adresse IP est : " + ip))`