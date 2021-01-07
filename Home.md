Welcome to the UdemyJDBCUI wiki!

echo "# UdemyJDBCUI" >> README.md

git init

git add README.md

git commit -m "first commit"

git branch -M main

git remote add origin https://github.com/Mouchy/UdemyJDBCUI.git

git push -u origin main


# Java et les bases de données avec JDBC, Hibernate et JPA
## Section 2: Mise en place de l'environnement
### 4 - Installer le serveur de base de données
On va utiliser une base **MySQL**

A l'installation de MySQL un utilisateur root est créé automatiquement et on nous demande de choisir un mot de passe.
Lors de l'installation on nous propose aussi de créer un utilisateur ce que j'ai fait bien qu'on puisse le créer plus tard à la main avec une requête SQL.

Sous mac j'ai eu un problème de TimeZone 

Pour l'instant j'ai résolu le problème en positionnant la variable time_zone avant chaque démarrage de mysql 
Ouvrir un invité de commande puis Aller dans le répertoire /usr/local/mysql/bin 
se connecter à la base 

`mysql -u root -p `

ou

`./mysql -u root -p `

Puis 

`SET GLOBAL time_zone =  '+03:00'; `

### 5 - Installer le client DBeaver et se connecter à MySQL

On va aussi utiliser **DBeaver** pour l'interface graphique avec Mysql. Il en existe d'autre comme TOAD ou SQuirrel.

### 6 - Créer la base de données tennis

Pour créer la base TENNIS:
Demarrer Mysql si ce n'est pas fait automatiquement

Se connecter avec un client type DBeaver en root
Ouvrir un editeur SQL et executer les commandes suivantes :

CREATE DATABASE TENNIS DEFAULT CHARACTER SET utf8 COLLATE utf8_general_ci;

Puis créer les tables

USE TENNIS;

CREATE TABLE JOUEUR(
ID BIGINT NOT NULL AUTO_INCREMENT,
NOM VARCHAR(20) NOT NULL,
PRENOM VARCHAR(20),
SEXE CHAR(1) NOT NULL,/*H, F*/
PRIMARY KEY(ID)
) ENGINE=InnoDB;


CREATE TABLE TOURNOI(
ID BIGINT NOT NULL AUTO_INCREMENT,
NOM VARCHAR(20) NOT NULL,
CODE VARCHAR(2) NOT NULL,
PRIMARY KEY(ID)
) ENGINE=InnoDB;


CREATE TABLE EPREUVE(
ID BIGINT NOT NULL AUTO_INCREMENT,
ANNEE SMALLINT NOT NULL,
TYPE_EPREUVE CHAR(1) NOT NULL,/*H, F*/
ID_TOURNOI BIGINT NOT NULL,
PRIMARY KEY(ID),
FOREIGN KEY(ID_TOURNOI) REFERENCES TOURNOI(ID)
) ENGINE=InnoDB;


CREATE TABLE MATCH_TENNIS(
ID BIGINT NOT NULL AUTO_INCREMENT,
ID_EPREUVE BIGINT NOT NULL,
ID_VAINQUEUR BIGINT NOT NULL,
ID_FINALISTE BIGINT NOT NULL,
PRIMARY KEY(ID),
FOREIGN KEY(ID_VAINQUEUR) REFERENCES JOUEUR(ID),
FOREIGN KEY(ID_FINALISTE) REFERENCES JOUEUR(ID),
FOREIGN KEY(ID_EPREUVE) REFERENCES EPREUVE(ID)
) ENGINE=InnoDB;

CREATE TABLE SCORE_VAINQUEUR(
ID BIGINT NOT NULL AUTO_INCREMENT,
ID_MATCH BIGINT NOT NULL,
SET_1 TINYINT NULL,/*normalement NOT NULL sauf si abandon*/
SET_2 TINYINT NULL,/*normalement NOT NULL sauf si abandon*/
SET_3 TINYINT NULL,
SET_4 TINYINT NULL,
SET_5 TINYINT NULL,
PRIMARY KEY(ID),
FOREIGN KEY(ID_MATCH) REFERENCES MATCH_TENNIS(ID)
) ENGINE=InnoDB;

## Section 3 - Opérations de base en JDBC
### 7 - première connexion

Créer un projet avec maeven et ajouter les lignes ci-dessous dans le fichier pom.xml.

`<dependencies> 
   <dependency> 
       <groupId>mysql</groupId>
       <artifactId>mysql-connector-java</artifactId>
       <version>8.0.13</version>
   </dependency>
</dependencies> `

On peut aussi ajouter dans le fichier pom.xml les lignes ci-dessous pour indiquer à maeven que l’on est en java 11 en tout cas à l’instant ou j’écris ça. Plus tard il faudra surement l’adapter…

`<properties> 
   <maven.compiler.source>11</maven.compiler.source> 
   <maven.compiler.target>11</maven.compiler.target> 
</properties> `

On va créer une classe TestDeConnection pour tester notre connection avec la ligne 

`conn = DriverManager.getConnection("jdbc:mysql://localhost:3306/tennis?, "DBCOURS","DBCOURS");`

### 8 - Lire une ou plusieurs lignes d’une table

On obtient un objet ResultSet de résultat. 

Mais le serveur de base de données à stocké le résultat de la requête dans la mémoire du serveur sans le retourner. En effet si la table contient des milliards d’enregistrement on sera bien content que le serveur ne renvoie pas tout au risque de saturer le réseau. On va donc devoir demander au serveur qu’il nous retourne les résultats de la requête ligne par ligne. 

On va utiliser la méthode **rs.next()** pour récupérer la prochaine ligne de résultat. Mais rs.next va retourner un boolean pour indiquer si la requête à ramener des données et si il y a des données qui suivent on a donc boolean **b = rs.next();**

`public class TestDeConnection {
    public static void main(String... args){
        Connection conn = null;
        try {
            //MySQL driver MySQL Connector
            conn = DriverManager.getConnection("jdbc:mysql://localhost:3306/tennis?, "DBCOURS","DBCOURS");
            Statement statement = conn.createStatement() ;
            ResultSet rs = statement.executeQuery(« SELECT NOM , PRENOM, ID FROM JOUEUR ») ;

            while (rs.next()) {
                String nom = rs.getString(« NOM ») ;
                Int id = rs.getInt(« ID ») ;
            }
            System.out.println("success");
        } catch (SQLException e) {
            e.printStackTrace();
        }
        finally {
            try {
                if (conn!=null) {
                    conn.close();
                }
            } catch (SQLException e) {
                e.printStackTrace();
            }
        }
    }
}`


### 9 - Terminer proprement la requête
La fermeture de la connexion avec con.close() effectuera la fermeture de tous les statement créé et de tous les resultSet du coup le rs.close() et statement.close() ci-dessous ne sont pas nécessaire, 

public class TestDeConnection {
    public static void main(String... args){
        Connection conn = null;
        try {
            //MySQL driver MySQL Connector
            conn = DriverManager.getConnection("jdbc:mysql://localhost:3306/tennis?, "manu","xevrod2x");
            Statement statement = conn.createStatement() ;
            ResultSet rs = statement.executeQuery(« SELECT NOM , PRENOM, ID FROM JOUEUR ») ;

            while (rs.next()) {
                String nom = rs.getString(« NOM ») ;
                Int id = rs.getInt(« ID ») ;
            }
            rs.close() ;
            statement.close() ;
            System.out.println("success");
        } catch (SQLException e) {
            e.printStackTrace();
        }
        finally {
            try {
                if (conn!=null) {
                    conn.close();
                }
            } catch (SQLException e) {
                e.printStackTrace();
            }
        }
    }
}


### 10 - Requêtes paramétrées : PreparedStatement
public class TestDeConnection {
    public static void main(String... args){
        Connection conn = null;
        try {
            //MySQL driver MySQL Connector
           conn = DriverManager.getConnection("jdbc:mysql://localhost:3306/tennis?, "manu","xevrod2x");
           PreparedStatement preparedStatement = conn.preparedStatement(« SELECT NOM , PRENOM, ID FROM JOUEUR where id= ? ») ;
            long identifiant = 128L ;
            preparedStatement.setLong(1,  identifiant) ;
           ResultSet rs = preparedStatement.executeQuery() ;

            while (rs.next()) {
                String nom = rs.getString(« NOM ») ;
                Long id = rs.getLong(« ID ») ;
            }
           
            System.out.println("success");
        } catch (SQLException e) {
            e.printStackTrace();
        }
        finally {
            try {
                if (conn!=null) {
                    conn.close();
                }
            } catch (SQLException e) {
                e.printStackTrace();
            }
        }

## Section 4 JDBC dans les applications
### 12 - La classe Datasource
Pour se connecter à la base on a utilisé la classe DriverManager dans les exemples précédents mais depuis JDBC 2+ il existe une autre manière de se connecter qui est d’utiliser l’interface DataSource.
Mysql fourni une classe qui implémente cette interface qui est MySQLDataSource

### 13 - Le pool de connexion
L’ouverture d’une connexion avec une base de données est un processus lent. On ne peut pas ouvrir une connexion à chaque fois que l’on veut lire ou écrire dans la base cela rendrait l’application inutilisable. C’est pour cela qu’on était créé les pools de connexions. C’est un ensemble de connexions à la base déjà ouverte.
On utilise pour cela des librairies qui vont nous fournir ces pools de connexions :
On a commons DBCP (DataBase Connexion Pools) de la fondation Apache
On a C3P0
On a aussi HikariCP qui est recommandé par le formateur

Dans nos exemples on va utiliser commons DBCP on va pour cela l’ajouter dans pom.xml en faisant une recherche avec commons dbcp.
Et a partir de là on ne va plus utiliser une classe MysqlDataSource mais une classe générique BasicDatasource.

Au démarrage de l’application on peut ouvrir automatiquement un certain nombre de connexions avec la commande  datasource.setInitialSize(5) ;
5 connexions vont etre ouverte est mise à disposition dans le pool de connexions.
Dans mysql on peut utiliser la commande SHOW PROCESSLIST pour voir les nombre de connexions ouvertes.

### 14 - Le repository
Il y a un standard qui consiste à créer une couche logiciel dite couche **repository** ou **DAO (Data access Object)** ce sont des composants qui vont avoir pour prérogative de gérer toute opération de lecture et d’écriture vers une source de données d’une entité. Ce sont les **opération CRUD (create, Read, update, Delete)**.
Le package contenant cette classe ce nomme souvent Repository ou DAO et on appelera la classe nomclasseRepositoryImpl qui va manipuler les données d’une classe dans le package Entity.

Exemple :
Entity→joueur.java
Repository →joueurRepositoryImpl.java ou on aure nos opérations de CRUD

### 15 - Première implémentation du repository
Dans notre repository on va créer une classe JoueurRepositoryImpl dans laquelle on va créer les méthodes CRUD create, update, delete etc. Mais dans chacune de ces méthodes cela va nécessiter l’instanciation d’une DataSource. On va donc dans le chapitre d’aprés essayer de centraliser cette instanciation. Je n’ai pas écrit les autres méthodes mais la partie en gras serait identique pour toutes les méthodes.

### 17 - Partage de la DataSource
Avec le code ci-dessus on va initialiser 5 connections à chaque méthode plutôt que d’utiliser les 5 connections déjà ouverte 
datasource.setInitialSize(5) ;

Pour cela il existe plusieurs solutions.
    • La première est d’utiliser un JNDI (Java Naming and Directory Interface) On parlera de cette méthode lors du chapitre sur l’intégration à une application Web.
    • La seconde méthode serait d’utiliser un contexte applicatif, c’est une technologie Java EE qui est CDI (Context and Dependency Injection) ou d’utiliser Spring.
    • Troisième solution que l’on va utiliser on va créer une instance de DataSource au premier besoin que l’on va stocker dans une propriété static d’une nouvelle classe. Et on réutilisera a chaque fois cette instance lorsque l’on aura besoin d’une connexion. C’est inspiré de deux design pattern le Singleton et Factory

On va donc créer une nouvelle classe DataSourceProvider

### 18 - Auto-incréments

Pour récupérer les informations qui sont auto-incrémenté dans la base comme une clé d’identifiant il existe une méthode avec JDBC dans la classe statement et  aussi preparedStatement qui bénéficie d’une méthode spécifique qui s’appel getGeneratedKeys. Par contre on doit activer cette méthode au niveau de la requête pour indiquer que l’on veut ces valeurs auto-généré avec le mot clé Statement.RETURN_GENERATES_KEYS  . En retour d’un insert dans la table correspondante on peut avoir plusieurs colonnes avec une valeur auto-généré. On va donc récupérer ces valeurs dans un ResultSet.

## Section 5 Interaction avec la logique métier
### 22 La couche de contrôle

La couche de contrôle est la couche qui va accéder à nos service. Cela peut être une simple interface de saisie en ligne de commande, un automate etc.

La plupart du temps on va créer cette classe dans un package indépendant du package du service

## Section6 : Introduction aux framework ORM 
### Les limites de JDBC (23)

### 24 Qu’est qu’un framework ORM

La fonction d’un ORM consiste à effectuer de maniére transparente et automatique la convertion d’un objet en donné relationnel et inversement. Mais l’ORM ne peut pas deviner tout seul les conversion qu’il doit faire, le developpeur va devoir l’aider.
Le problème de granularité, on n’a pas forcément de relation 1 pour 1 entre une table relationnel et un objet du modèle métier.
Le problème d’identité il est impossible d’identifier que 2 instances d’un objet sont les mêmes.

### 26 Configurer Hibernate ORM
On peut configurer Hibernate de deux façons soit dans le code soit avec un fichier de configuration que l’on place dans le répertoire resources de notre application et que l’on nomme hibernate.cfg.xml

### 27 Mapping rapide d’une entité
On ajoute dans le fichier hibernate.cfg.xml la déclaration de nos tables
Pour faire le mapping entre notre classe java et la table base de données correspondante on va devoir annoter notre code.

Dans le package entity contenant les classes en relation avec la base de donnée on va devoir annoter  les classes avec l’annotation **@Entity** du package **javax.persistence** et non pas du package Hibernate. Hibernate va considérer que la table joueur est associé à une table du même nom. La casse n’a pas d’importance classe Joueur et table joueur.

@Entity
public class Joueur {
}

Si le nom de la table n’est identique a celui de la classe il faut rajouter une annotation **@Table(mame= »nom _de_la_table »**)

@Entity
**@Table(name= »MATCH_TENNIS »)**
public class Match{
}

L’annotation **@Id** est obligatoire elle indique qu’elle propriété ou quelle combinaison de propriété constitue l’identifiant unique d’un objet qui correspond en général aux colonnes qui constituent la clé primaire de l’enregistrement en base de données

@Entity
public class Joueur {
    **@Id**
    private Long Id ;
}

On va devoir indiquer à Hibernate qui incrémente cette identifiant, dans notre exemple il s’agit de mySQL via l’annotation **@GeneratedValue(strategy = GenereationType.IDENTITY**).

On devrait aussi d’ecrire chaque propriété de notre classe avec chaque colonne de la table correspondant. Si on ne le fait pas Hibernate considére qu’il doit associé chaque propriété de la classe avec la table avec la correspondance des noms.

### 28 Session et lecture d’un enregistrement
On va devoir obtenir un objet **SessionFactory** on ne va en instancier que un seul car cela prend un peu de temps. En general on va créer une classe dédié pour conserver cette information de session de base de données. Et cette classe s’appel en général HibernateUtil. En général on met cette classe dans le package core à la racine du package.
