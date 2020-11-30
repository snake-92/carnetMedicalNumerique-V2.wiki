# carnetMedicalNumerique-V2 wiki!

## Commandes Git
#### Pour récupérer le projet
se placer dans un répertoire (créer un nouveau répertoire) de notre machine
- #### git clone cle
- la cle est prise ici : ![](https://sansnom.org/activities/discussions/documentation/free-software/pull-request/clone_https.png)  

- #### git branch
pour voir la liste des branches

- #### git checkout nom_de_la_branche
pour se placer sur une branche

- #### git commit -a -m "commentaire"
pour faire un commit

- #### git pull
pour mettre à jour notre repository. Toujours le faire avant l'instruction qui suit

- #### git push
pour mettre nos modif sur le serveur

## Mettre à jour le dossier de traduction
- sous Qt aller dans le menu Outils -> Externe -> Linguist -> mettre à jour les traductions (lupdate)
- ouvrir l'invite de commande, se rendre dans le répertoire des sources et taper la commande : lrelease hmc.pro
(on peut également lancer lrelease en procédant comme sur le premier tiret)

## icones
- https://icons-for-free.com/

## Doxygen
- install doxygen gui frontend (https://www.doxygen.nl/download.html)

## DLL mingw
- libstdc++-6
- Qt5Core
- Qt5Gui
- Qt5PrintSupport
- Qt5Widgets
- Qt5Xml

## Déploiement
- compiler en release
- se rendre dans le répertoire du compilateur dans l'invite de commande et exécuter le script "qtenv2.bat"
- ensuite se déplacer dans répertoire de compilation release (chez dans bin) et entrer la commande "windeployqt ."
tous les fichiers et dll nécessaires seront copiés à coté du .exe
source : http://www.siloged.fr/cours/QTCreator/DeployeruneapplicationQT.html 
