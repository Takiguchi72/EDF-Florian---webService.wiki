# Fichier BddConnexion.php
Dans ce fichier doivent figurer des fonctions qui contiennent vos données de connexion au serveur PostgreSQL.
  
Voici les fonctions que contient ce fichier :  
  
    /**  
     * Retourne l'adresse du serveur PostgreSQL  
     * @return [String] L'adresse du serveur PostgreSQL
     */
    function getHote()  
    {  
        return "localhost";  
    }  
  
> Retourne le port de connexion du serveur PostgreSQL  
> @return [String] Le port  
function getPort()  
{  
    return "5432";  
}  
  
> Retourne le nom de la base de données  
> @return [String] Le nom de la bdd  
function getBase()  
{  
    return "Ma_base";  
}  
  
> Retourne la login de la base de données  
> @return [String] Le login  
function getLogin()  
{  
    return "Mon_login";  
}  
  
> Retourne le mot de passe de la base de données  
> @return [String] Le mot de passe  
function getMotDePasse()  
{  
    return "Mon_mot_de_passe";  
}  
  
> Établit la connexion au serveur PostgreSQL  
> @return \PDO La connexion établie  
function getConnexion()  
{  
    try {  
        return new PDO("pgsql:host=".getHote().";port=".getPort().";dbname=".getBase().";user=".getLogin().";password=".getMotDePasse());  
    } catch (PDOException $e) {  
        print "Erreur de connexion PDO ".$e->getMessage();  
    }//fin catch  
}  