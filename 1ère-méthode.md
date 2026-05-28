Dans ce projet, j’ai préparé une machine Linux Ubuntu afin d’installer un environnement SAP ABAP Trial avec Docker. J’ai commencé par créer un dossier `/data/sap` pour stocker les fichiers nécessaires au projet et j’ai modifié les permissions pour pouvoir y accéder facilement avec mon utilisateur.

Ensuite, j’ai vérifié les ressources de la machine avec les commandes `free -h`, `df -h` et `nproc`. Cela m’a permis de confirmer que l’ordinateur avait assez de mémoire, d’espace disque et de puissance processeur pour faire fonctionner SAP dans un conteneur Docker.

Après cela, j’ai installé Docker avec les commandes `apt install docker.io`, puis j’ai activé et démarré le service Docker. J’ai aussi ajouté mon utilisateur au groupe Docker pour éviter d’utiliser `sudo` à chaque commande.

Pendant les tests, j’ai rencontré plusieurs problèmes. Lors d’une connexion SSH, j’ai d’abord utilisé une mauvaise syntaxe dans la commande, puis j’ai obtenu une erreur “Connection refused”, ce qui signifiait que le service SSH n’était pas accessible sur la machine distante.

J’ai également eu un problème de permissions avec Docker lors du téléchargement de l’image SAP. Le message “permission denied while trying to connect to the Docker daemon socket” indiquait que mon utilisateur n’avait pas encore les droits nécessaires. Pour corriger cela, il fallait redémarrer la session utilisateur ou utiliser temporairement `sudo`.

(Les images qui ont été testées sont `sapse/abap-platform-trial` et `weidongshen/abap-platform-trial:1909_SP01`).

Enfin, lors du téléchargement d’une autre image Docker SAP, le téléchargement s’est arrêté à cause d’un problème réseau lié au DNS (“i/o timeout”). Cette erreur venait probablement d’une connexion Internet instable ou d’un problème de configuration réseau.

Ce projet m’a permis de découvrir l’installation de Docker, la gestion des permissions Linux, l’utilisation du SSH et les difficultés possibles lors du déploiement d’un environnement SAP sur Linux.

