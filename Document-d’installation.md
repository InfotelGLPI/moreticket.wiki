## 1. Installation du plugin 

Le plugin est contenu dans un dossier intitulé « moreticket». L’installation sur GLPI se fait en copiant ce dossier dans le répertoire « plugins » de GLPI.

Il faut ensuite se connecter sur l’interface de GLPI et aller dans l’interface des plugins « configuration > Plugins ».

![](https://github.com/InfotelGLPI/moreticket/blob/master/screenshots/installation.PNG)

Ensuite appuyer sur le bouton « Installer » près du nom du plugin, puis « activer ».

Le plugin est alors en état de fonctionner sur GLPI et est disponible dans le menu « Plugins ».


## 2. Gestion des droits

Il est possible de refuser l'accès au plugin ou de l'autoriser en précisant l'option lecture ou mise à jour.

Il suffit pour cela, d'aller dans le menu "Administration" > "Profils", de sélectionner le profil que l'on souhaite modifier, puis dans l'onglet "More Ticket" définir les options suivantes :
* _Lecture_ : Aperçu des historiques des mises en attente sur un ticket.
* _Mise à jour_ : Ajout de la mise en attente et clôture sur le ticket. 

![](https://github.com/InfotelGLPI/moreticket/blob/master/screenshots/profil.PNG)

## 3. Configuration du plugin

Configuration de la mise en attente et de la solution avec le paramétrage des différents champs obligatoires.

![](https://github.com/InfotelGLPI/moreticket/blob/master/screenshots/config.PNG)

## 4. Désinstallation du plugin 

Dans l’interface des plugins « Configuration > Plugins », appuyer sur le bouton « Désinstaller »

![](https://github.com/InfotelGLPI/moreticket/blob/master/screenshots/desinstallation.PNG)

Cela a pour effet de supprimer toutes les données du plugin et de le désactiver.

