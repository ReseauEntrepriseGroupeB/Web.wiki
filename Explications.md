# Site Web
## Font-End
Nous avons décidé de réaliser notre site web front-end grâce à Angular. Cela nous permet de réaliser un full-stack en Java-script, afin de garantir la meilleure compatibilité avec le back-end.
## Back-end
Pour notre back-end, nous avons choisis Node.js avec express ainsi que PostgresSql pour la base de données par l'intermédiaire de sequelize comme ORM. Cela nous permettait d'arriver à une solution fonctionnelle le plus rapidement possible au vue des connaissances du groupe.
## Proxy
Notre serveur proxy est géré par notre serveur Node.js de notre back-end. Cela nous permet de ne pas devoir mettre en place tout un serveur proxy étant donnée que nous n'avons qu'un site web externe.
## RGPD
Pour la partie RGPD, nous avons mis en place une page de confidentialité afin de pouvoir informer les utilisateurs sur notre politique de protection des confidentialités des données. Nous avons ensuite mis en place une suppression automatique des données des utilisateurs datant de plus de 3 ans.
## Prévention injection SQL
Dans sequelize, l'utilisation de méthodes pré-construites nous permet de nous protéger des attaques par injection SQL. Effectivement, l'utilisation de ces méthodes permet d'éviter d'exécuter des requêtes SQL depuis les champs d'entrées utilisateurs et ainsi éviter l'altération des données.
Sequelize bloque purement et simplement tous champs dans lesquels une requête qui utilise du SQL est entrée.
## Réplication BDD
En ce qui concerne la réplication, nous avons décidé de mettre en place une infrastructure croisée. Nous avons donc mis en place 2 infrastructures complètes, une pour le site à Bruxelles et l'autre pour le site à Anvers. Nous avons configuré la base de données de Bruxelles comme étant la principale avec une réplication sur celle d'Anvers. Ainsi, si l'une d'elle venait à tomber, la secondaire prendrait le relais pour ne pas risquer la perte de données.
<br>
Concernant le site web en lui-même, le lancement des 2 serveurs Node.js nous permet de garantir la disponibilité des données au cas où l'un de nos 2 sites viendrait a tomber. Le choix du serveur à contacter est géré par un load-balancer automatique au niveau du DNS. <br>
De plus, un backup journalier est effectué sur chacune des bases de données à minuit. Afin d'éviter au mieux la perte de données.
## Guide d'installation
La mise en place de notre système se fait par un pull github et le lancement d'une commande docker compose sur chacun des sites et serveurs.
<br>
Les adresses IP utilisées dans notre réseau pour les bases de données ainsi que les serveurs web :

    -item DB Bruxelles : 172.17.12.6
    -item DB Anvers    : 172.18.12.6
    -item Node Bruxelles : 172.17.11.3
    -item Node Anvers    : 172.18.11.3   

<br>
Pour installer le serveur node sur chaque site

    -item git clone https://github.com/ReseauEntrepriseGroupeB/Web
    -item docker-compose dans le dossier courant:
        ->item docker-compose -f Web/backend/docker-compose-DBBx.yml up -d
        ->item docker-compose -f Web/backend/docker-compose-DBAnv.yml up -d
 

## Pour installer la DB sur chaque site

    -item git clone https://github.com/ReseauEntrepriseGroupeB/Web
    -item docker-compose dans le dossier courant:
        ->item docker-compose -f Web/backend/docker-compose-node-BX.yml up -d
        ->item docker-compose -f Web/backend/docker-compose-node-Anv.yml up -d
