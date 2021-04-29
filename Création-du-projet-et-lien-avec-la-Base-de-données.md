en ligne de commande : mysql -p puis entrer le mot de passe root. Vous entrer dans le terminal Maria DB Entrer la commande suivante en modifiant les éléments suivants

GRANT ALL PRIVILEGES ON database_name.* TO 'username'@'localhost' IDENTIFIED BY ‘123’; flush privileges ;

**# Création du projet symfony ** 
_Création du projet symfony :_
symfony new immobilier --full 
_Modification du fichier .env (à la racine) :_ 
DATABASE_URL="mysql://db_user:db_password@127.0.0.1:3306/db_name?serverVersion=5.7" Lien avec la BD :
symfony console doctrine:database:create Démarrer le serveur :
symfony serve -d Test démarrage du serveur :
@IP:n° de port fourni par symfony