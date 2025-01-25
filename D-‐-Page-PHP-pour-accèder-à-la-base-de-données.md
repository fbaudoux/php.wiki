Il est temps de créer une page PHP qui va accéder à nos données.

* Avec un éditeur de texte ( Visual Studio Code ou un autre de votre choix), créer un fichier qui se nomme "clients.php".
Vous devez enregistrer ce fichier php dans le même répertoire que tous les autres fichiers php que l'on a fait durant ce module.
C'est à dire dans le répertoire "htdocs" qui se trouve dans le répertoire ou vous avez installé XAMPP 

Si depuis le début, vous utiliser un répertoire "isme" que vous avez crée à l'intérieur de "htdocs", vous pouvez utiliser ce répertoire.

* Copier coller le contenu suivant dans votre fichier "clients.php"

```
<html>
<body>

<?php
// Paramètres de connexion à la base de données
// l'adresse du serveur. Comme nous sommes sur notre machine, nous mettons localhost
$host = 'localhost';
// le nom de l'utilisation de la base de données. Par défaut avec XAMMP c'est root
$username = 'root';
// le mot de passe de l'utilisateur. Par défaut avec XAMMP c'est vide
$password = '';
// le nom de la base de données. Nous venons de la crée, c'est isme
$dbname = 'isme';

// Création de la connexion entre PHP et la base de données
$conn = new mysqli($host, $username, $password, $dbname);

// Vérifier la connexion
if ($conn->connect_error) {
    die("Échec de la connexion : " . $conn->connect_error);
}

// Si on arrive jusqu'ici, c'est que la connexion a la base c est bien passée
// On affiche le message mais c'est bien entendu optionnel
echo "Connexion réussie à la base de données !";

// On veut récupérer les utilisateurs dans la base de données
// Donc on a besoin d'une requete SQL.
// Requête SELECT pour récupérer les utilisateurs
$query = "SELECT numero_client, nom, adresse_mail FROM client";

// Exécution de la requête. On demande à notre connexion effectuer la requete SQL que l'on a ecrit.
// Le résultat de la requete est mis dans la variable $result
$result = $conn->query($query);

// On regarde si le résultat comporte des lignes 
if ($result->num_rows > 0) {
    // On cree un tableau HTML pour afficher les resultats
    echo "<table border='1' cellpadding='10'>";
    // c est un tableau a 3 colonne 
    echo "<tr><th>ID</th><th>Nom</th><th>Email</th></tr>";

    // Affichage des résultats sous forme de lignes de tableau
    // C'est la ligne la plus complexe du programme
    // Elle signifie que pour chaque ligne de données de l'on va trouver dans notre résultat
    // on va executer les 5 commandes echo qui suivent
    while ($row = $result->fetch_assoc()) {
        echo "<tr>";
        echo "<td>" . $row['numero_client'] . "</td>";
        echo "<td>" . $row['nom'] . "</td>";
        echo "<td>" . $row['adresse_mail'] . "</td>";
        echo "</tr>";
    }

    // Fin du tableau HTML
    echo "</table>";
}
// Si il n'y avait pas de ligne dans le resultat, on ne crée pas de tableau HTML et on affiche juste une phrase 
else {
    echo "Aucun utilisateur trouvé.";
}

// On ferme la connexion vers la base de données
$conn->close();
?>

</body>
</html>
```


<img width="1178" alt="image" src="https://github.com/user-attachments/assets/007a86e3-55e4-4bf0-95f6-234abae894b8" />


Nous allons regarder ensemble ligne par ligne cette page, mais avant ça, nous pouvons jeter un oeil sur ce qu'elle affiche.
Pour cela , il faut ouvrir un onglet de navigateur à l'adresse  : 

* http://localhost/clients.php

Ceux qui utilisent depuis le début un répertoire "isme" à l'intérieur du répertoire "htdocs" , l'adresse est : 

* http://localhost/isme/clients.php

<img width="652" alt="image" src="https://github.com/user-attachments/assets/8c06a3bf-9372-49d9-a5c7-3173e0245ec7" />







