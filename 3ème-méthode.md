<div align="center">
Pour installer le serveur <strong>SAP NetWeaver AS ABAP Developer Edition (7.52 SP04)</strong>, j’ai commencé par préparer mon système Ubuntu. J’ai d’abord lancé <i>sudo apt update</i> pour actualiser mes paquets, ce qui m'a permis de réaliser que ma version d’Ubuntu n'était plus supportée. Pour débloquer la situation et pouvoir installer les dépendances nécessaires, j'ai ouvert le fichier de configuration avec <i>sudo nano /etc/apt/sources.list</i> afin de rediriger manuellement les dépôts vers les serveurs d'archives <strong>(old-releases.ubuntu.com)</strong>.<br>
<img width="600" height="600" alt="Image" src="https://github.com/user-attachments/assets/419bbe06-03fe-45c4-9c6e-9828fb1ec9f9" />
<img width="600" height="300" alt="Image" src="https://github.com/user-attachments/assets/310efcf1-116c-45a8-8a39-d5c05ddc544e" /><br>
Une fois le gestionnaire de paquets opérationnel, j'ai exécuté la commande <i>sudo apt-get install openssh-server / gcc / make / perl / csh / libaio1 / unrar</i> pour installer tous les prérequis essentiels. <i>openssh-server</i> et la modification de <i>/etc/ssh/sshd_config</i> m'ont permis de sécuriser et d'autoriser les accès distants en mode <strong>root</strong>, nécessaires à l'installateur. J'ai inclus <i>gcc, make, perl</i> et <i>csh</i> car l'installateur et l'environnement SAP s'appuient sur de nombreux scripts internes basés sur ces technologies. Enfin, <i>libaio1</i> est indispensable pour optimiser les entrées/sorties de la base de données Sybase, et unrar sert à extraire les médias d'installation. Pour finaliser la configuration réseau et système, j’ai tapé <i>sudo ufw disable</i> afin de couper le pare-feu et éviter le blocage des nombreux ports de communication de SAP. 
<img width="600" height="600" alt="Image" src="https://github.com/user-attachments/assets/2dca6461-8528-4a77-adc9-41d17e9adf10" />
<img width="600" height="600" alt="Image" src="https://github.com/user-attachments/assets/c3f59fff-dfd3-47f2-a2ea-3a0661833fc6" />
<img width="600" height="600" alt="Image" src="https://github.com/user-attachments/assets/764423e0-85e5-4c78-9c87-ebf6ad62204d" />
<img width="600" height="300" alt="Image" src="https://github.com/user-attachments/assets/d70b83fa-b0cb-47f5-b845-b129a0780efa" /><br>
J'ai ensuite modifié le fichier <i>/etc/hosts</i> pour associer mon adresse <strong>IP 192.168.0.160</strong> au nom d'hôte obligatoire <i>vhcalnplci.dummy.nodomain</i>. J'ai également activé et vérifié le service d'identifiants uniques avec <i>sudo systemctl start uuidd</i> et <i>status uuidd</i>, car SAP l'utilise en arrière-plan pour garantir l'unicité de ses données.
<img width="600" height="300" alt="Image" src="https://github.com/user-attachments/assets/234e9120-aba4-497e-9981-954e04561556" />
<img width="600" height="300" alt="Image" src="https://github.com/user-attachments/assets/5d896694-c833-4862-a104-bb231ae6bf27" /><br>
Pour stocker les fichiers d’installation et la licence, j’ai créé un dossier avec <i>sudo mkdir /sapsetup</i> et ouvert ses droits avec <i>sudo chmod 777 /sapsetup</i> pour éviter tout conflit de permissions. Après avoir crée le sous-dossier requis pour la licence <i>(mkdir -p License/SYBASE_ASE_TestDrive)</i> et y avoir déplacé la licence, j'ai lancé l’extraction avec <i>sudo unrar x TD752SP04part11.rar</i> et <i>sudo unrar x SYBASE_ASE_TestDrive_2027_Mar_31.rar</i>, l'utilitaire se chargeant de recoller automatiquement toutes les parties de l'archive.<br>
<img width="600" height="600" alt="Image" src="https://github.com/user-attachments/assets/18084609-6d44-4ed8-9f57-3c22c0ddceed" />
<img width="600" height="300" alt="Image" src="https://github.com/user-attachments/assets/8a7d10a5-a6af-46ad-9288-efe7d0040230" /><br>
Je me suis enfin connecté en <strong>root</strong> pour lancer l'installation via <i>./install.sh -s</i>, choisissant l'option <i>-s</i> pour exécuter le processus sans vérification du hostname. J'ai validé la reprise du programme, accepté la licence et défini un mot de passe. Malheureusement, l'installation a échoué  me renvoyant vers le fichier <strong>/sapsetup/install_2026-06-08_11-38-54.log</strong> pour analyser les causes potentielles de l’erreur.
<img width="600" height="300" alt="Image" src="https://github.com/user-attachments/assets/df68d6c0-e782-4aac-9c60-e1cc995265f7" />
<img width="600" height="600" alt="Image" src="https://github.com/user-attachments/assets/c2dea2aa-a180-4d01-9cab-3e5dd97cc08c" />
<img width="600" height="600" alt="Image" src="https://github.com/user-attachments/assets/611088d7-5e7f-4c47-95b0-861ba7f41957" />
<img width="600" height="600" alt="Image" src="https://github.com/user-attachments/assets/7f96c446-94a6-4df4-86dd-8c6028b27498" />
<img width="600" height="600" alt="Image" src="https://github.com/user-attachments/assets/c3711221-36d2-4ca5-8d38-96db06eb27a4" />
</div>






