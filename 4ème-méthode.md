<div align="center">
J’ai installé <strong>SAP HANA Express Edition</strong> sur une <strong>machine Ubuntu</strong>, en suivant une démarche progressive et en résolvant plusieurs problèmes liés aux prérequis système.<br>

Dans un premier temps, j’ai vérifié que ma machine disposait des ressources nécessaires (mémoire, espace disque et architecture 64 bits). J’ai utilisé des commandes comme <i>free -h</i>, <i>df -h</i> et <i>uname -a</i> afin de confirmer que l’environnement était compatible avec l’installation de HANA. Ensuite, j’ai mis à jour le système avec <i>sudo apt update</i> et <i>sudo apt upgrade -y</i> pour m’assurer que tous les paquets étaient à jour et éviter des conflits de dépendances pendant l’installation.

J’ai ensuite installé les dépendances requises par <strong>SAP HANA Express</strong> comme <i>wget, curl, unzip, libaio1</i> et <i>libstdc++6</i> avec la commande <i>sudo apt install -y</i> .... Ces paquets sont nécessaires pour garantir le bon fonctionnement de l’installeur et des services <strong>SAP</strong>.

Par la suite, j’ai désactivé le <strong>swap</strong> avec <i>sudo swapoff -a</i> et en commentant la ligne correspondante dans /etc/fstab. Cette étape est essentielle car SAP HANA ne supporte pas l’utilisation du swap, celui-ci pouvant dégrader fortement les performances et provoquer des comportements instables du moteur en mémoire.

Ensuite, j’ai rencontré un premier problème lors de l’exécution du gestionnaire de téléchargement SAP <strong>(HXEDownloadManager_linux.bin)</strong>. L’erreur indiquait l’absence de Java ou une mauvaise version. J’ai vérifié les versions disponibles avec <i>update-java-alternatives -l</i>, puis j’ai sélectionné Java 8 via <i>sudo update-java-alternatives --config java</i> afin de respecter les exigences de SAP. J’ai également défini <i>JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64</i> pour garantir que les outils SAP utilisent la bonne version de Java.

Une fois Java corrigé, j’ai pu lancer l’installateur <strong>HXE</strong>, mais j’ai rencontré un problème de dépendance avec le paquet <strong>libstdc++6-6.2</strong>, <strong>qui n’existe pas sur Ubuntu 20.04</strong>. J’ai identifié que <strong>ce n’était pas un véritable manque de bibliothèque, mais un contrôle de version obsolète dans l’installateur SAP</strong>. J’ai vérifié la version installée avec <i>dpkg -l | grep libstdc++6</i> et confirmé que libstdc++6 version 10 était déjà présent, ce qui était suffisant pour le système.

J’ai également essayé de relancer l’installation depuis le répertoire <strong>HANA_EXPRESS_20</strong>, mais j’ai dû corriger plusieurs erreurs liées au chemin du script <strong>setup_hxe.sh</strong>, en utilisant des commandes comme <i>find ~/hana_install -type f -name "*.sh"</i> pour localiser correctement les fichiers d’installation. Cela m’a permis de comprendre que je n’étais pas toujours dans le bon répertoire d’exécution.

Enfin, j’ai été confronté à une erreur APT indiquant des paquets “garder en l’état”, ce qui signifiait que le gestionnaire de paquets était bloqué par des dépendances cassées. J’ai utilisé <i>sudo dpkg --configure -a</i> et <i>sudo apt --fix-broken install</i> pour réparer l’état du système avant de continuer l’installation.

Cette installation m’a permis de comprendre que <strong>SAP HANA Express Edition</strong> repose sur un écosystème ancien, avec des vérifications de dépendances parfois obsolètes, et qu’il est souvent nécessaire d’adapter ou de contourner certains prérequis sur des distributions Linux modernes comme Ubuntu.
</div>