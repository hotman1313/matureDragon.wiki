## Prérequis

* Nodejs (dernière version)
* Gradle

Installer electron : `npm install electron -g`

## Client

Télécharger le client : `git clone https://github.com/hotman1313/matureDragon -b client`

Se placer à la racine de dossier client.
Lancer : `electron .`


## Serveur

Télécharger le serveur : `git clone https://github.com/hotman1313/matureDragon -b server`

Se placer à la racine du dossier serveur.

Lancer d'abord : `gradle build`

Puis : `gradle tomcatRunWar`