Dans ce projet, j’ai préparé une machine Linux Ubuntu afin d’installer un environnement SAP ABAP Trial avec Docker. J’ai commencé par créer un dossier `/data/sap` pour stocker les fichiers nécessaires au projet et j’ai modifié les permissions pour pouvoir y accéder facilement avec mon utilisateur.<br>
<img width="600" height="300" alt="Image" src="https://github.com/user-attachments/assets/6688fb8a-0b50-4f10-b79c-d36d3f09002d" /><br>
Ensuite, j’ai vérifié les ressources de la machine avec les commandes `free -h`, `df -h` et `nproc`. Cela m’a permis de confirmer que l’ordinateur avait assez de mémoire, d’espace disque et de puissance processeur pour faire fonctionner SAP dans un conteneur Docker.

Après cela, j’ai installé Docker avec les commandes `apt install docker.io`, puis j’ai activé et démarré le service Docker. J’ai aussi ajouté mon utilisateur au groupe Docker pour éviter d’utiliser `sudo` à chaque commande.<br>
<img width="600" height="600" alt="Image" src="https://github.com/user-attachments/assets/fd4c9efa-ea94-4839-aa56-3a72509c7d21" /><br>
(Les images qui ont été testées sont `sapse/abap-platform-trial` et `weidongshen/abap-platform-trial:1909_SP01`).

Le lancement du conteneur a révélé plusieurs blocages liés à la configuration de SAP.

D'abord, le démarrage a échoué à cause des limites du noyau Linux. Le paramètre kernel.shmmni était à 4096 alors que SAP exige 32768. J'ai dû modifier le fichier /etc/sysctl.conf pour augmenter cette valeur et l'appliquer de façon permanente.

Ensuite, il y a eu une erreur de hostname. SAP ne fonctionne qu'avec le nom d'hôte vhcala4hci. Pour corriger cela, j'ai ajouté l'option `-h vhcala4hci` à ma commande `Docker run` pour que le conteneur utilise le nom attendu par le logiciel.

Enfin, j'ai eu un problème de licence avec la base de données HANA. Les logs indiquaient que la licence était expirée (« HDB license has expired »). Cela a empêché le lancement du Dispatcher et des processus de travail (Worker Processes).

Cela m'a appris qu'installer SAP sur Docker demande une configuration précise du système Linux (kernel, réseau et licences). Ce n'est pas une simple installation automatisée, cela nécessite de savoir analyser les logs pour corriger les erreurs de démarrage une par une.

<img width="1715" height="1978" alt="Image" src="https://github.com/user-attachments/assets/b8e83711-5412-488b-947f-c0c31e1d9353" />
<img width="1837" height="818" alt="Image" src="https://github.com/user-attachments/assets/2aa9d758-bce3-4ec3-843d-b209d497e5ee" />
<img width="1773" height="975" alt="Image" src="https://github.com/user-attachments/assets/9aa30272-1323-40da-a05c-ebb16a981612" />
<img width="1768" height="624" alt="Image" src="https://github.com/user-attachments/assets/0dad01cd-8dbe-436f-b7e7-2881bcc33796" />
<img width="1737" height="1088" alt="Image" src="https://github.com/user-attachments/assets/4eb59705-e77e-4eb8-be78-d505c32a3beb" />
<img width="1730" height="1392" alt="Image" src="https://github.com/user-attachments/assets/563939c4-fc26-49af-b3f2-a9357bf4279e" />
<img width="1840" height="759" alt="Image" src="https://github.com/user-attachments/assets/4af40c6b-6aa3-45aa-b039-e3d5f6f14e34" />