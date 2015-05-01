Vous devez créer un fichier nommé "BddConnexion.php".  
  
Ce fichier doit figurer à la racine du projet, et doit contenir des fonctions retournant les données de connexion au serveur PostgreSQL.
  
Voici le contenu générique de ce fichier :  
  
    /**
     * Retourne l'adresse du serveur PostgreSQL
     * @return [String] L'adresse du serveur PostgreSQL
     */
    function getHote()
    {
        return "localhost";
    }//fin getHote

    /**
     * Retourne le port de connexion du serveur PostgreSQL
     * @return [String] Le port
     */
    function getPort()
    {
        return "5432";
    }//fin getPort

    /**
     * Retourne le nom de la base de données
     * @return [String] Le nom de la bdd
     */
    function getBase()
    {
        return "maBase";
    }//fin getBase

    /**
     * Retourne la login de la base de données
     * @return [String] Le login
     */
    function getLogin()
    {
        return "monLogin";
    }//fin getLogin

    /**
     * Retourne le mot de passe de la base de données
     * @return [String] Le mot de passe
     */
    function getMotDePasse()
    {
        return "monMotDePasse";
    }//fin getMotDePasse

    /**
     * Établit la connexion au serveur PostgreSQL
     * @return \PDO La connexion établie
     */
    function getConnexion()
    {
        try {
            return new PDO("pgsql:host=".getHote().";port=".getPort().";dbname=".getBase().";user=".getLogin().";password=".getMotDePasse());
        } catch (PDOException $e) {
            print "Erreur de connexion PDO ".$e->getMessage();
        }//fin catch
    }//fin getConnexion
