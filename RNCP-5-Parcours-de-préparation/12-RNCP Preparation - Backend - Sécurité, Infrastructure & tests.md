<div align="center"><img src="https://github.com/ksyv/holbertonschool-web_front_end/blob/main/baniere_holberton.png"></div>

# RNCP Preparation - Backend - Sécurité, Infrastructure & tests

## Table of Contents :

  - [0. Quiz Validé !](#subparagraph0)
# RNCP Preparation - Backend - Sécurité, Infrastructure & tests

<br>

#### Clarification
* Selon la spécialisation choisie, vous allez soit découvrir de nouvelles choses dans **tout le parcours** de la préparation au passage de titre RNCP,  soit revoir des éléments que vous connaissez déjà.
* **Très important**
	* La série des projets de préparation au titre RNCP est constituée principalement d'une liste de ressources, des documentations, des rappels et de quizzes Et non pas des tâches.
	* L'objectif est de mieux vous préparer à ce qui est attendu **d'un point de vue technique** dans le rapport et **à l'entretien technique auprès des jurés**.
	* Les questions des quizzes couvrent des questions types que nombreux candidats ont eu mais ça reste toujours une liste non-exhaustive OU **des questions qui vous rapprochent des questions sur des sujets qu'on peut vous poser** !

<br>

#### Introduction
* La sécurité informatique est un point primordial dans le développement d'applications.
* Pour la réussite du titre RNCP, il est important de connaître au moins quelques types de failles de sécurité, savoir les définir, d'où elles viennent et comment se protéger d'elles ! Il faut avoir plus de détails et de connaissances pour le RNCP 6 que le RNCP 5
* Vous n'êtes pas obligé de maîtriser le sujet mais vous devez au moins avoir des connaissances générales et être capable de répondre à des questions sur les failles de sécurité : comment s'en prémunir et mettre certaines mesures de sécurité dans l'application.
* Vous devez savoir expliquer et mettre en place des stratégies de sécurité telle que le hachage, le chiffrement etc...
* Vous devez connaître les différents types d'architecture d'application web, pour le RNCP 6.
* **Faites attention :**
	* Ne partagez pas des données de configurations sensibles et ne les mettez pas sur github, gitlab ou autre..
	* Pensez au hachage et au chiffrement de data.
	* etc..

<br>

#### Concepts et notions
* Application monolithe (Monolithic application) **==> Puisque vous travaillez sur des projets perso (des prototype) vous allez naturellement faire une application monolithe !**
* Microservices Architecture
* Le modèle MVC
* Injections SQL
* CSRF
* XSS
* Monitoring
* Hachage (Hashing)
* Chiffrement (Encryption)
* Backup de BDD
* HTTPS
* SSL / TLS
* **PoLP** The principle of least privilege (EN) - Principe de moindre privilège (FR)
* Et bien plus d'autres vulnérabilités (cette liste n'est pas exhaustive).

<br>

#### Les objectifs
###### Vous devez être capable de :
* Mettre en place ou au moins de savoir comment mettre en place des mesures de sécurité.
* Savoir expliquer et définir les failles.
* Maîtriser au moins quelques points tels que : hashing, encryption et SQL injection.
* Comprendre la différence entre le hachage et le chiffrement.
* Les concepts et notions mentionnés
* De nombreuses autres vulnérabilités existantes…

<br>

#### Les ressources - Infrastructure et architecture d'application
* [Architecture en couches](/rltoken/njY8wEKZVjmTv8IKdFKWJw)
* [Qu’est-ce Qu’une APPLICATION MULTI-COUCHES En Développement](/rltoken/19F6XWJpj9j74iZvoELUTg)
* [MVC - wiki](/rltoken/aq1xPr5b_g2xV2m6kxQbIg)
*  [Qu'est-ce que l'architecture MVC](/rltoken/nudGKvoI0h-PXRQBDVS4Zw)
*  [Application monolithe](/rltoken/MvMEb21DfcxXuS_EEcHAoA)
*  [Comprendre les microservices en 6 minutes](/rltoken/UKTxEwyZdXLp-nxYHQyPdg)

<br>

#### Les ressources - Sécurité
* [Présentation courte - Le Hachage](/rltoken/as4iWuG_tro3k7aWNeTc5g)
* [Présentation courte - Le chiffrement](/rltoken/5nmF-pjJDDlMPDW1hduOGw)
* [Présentation - Scalabilité / Scalability](/rltoken/X6fR6uhmM9jqsyNWiIw4mQ)
*  [PoLP - Principe de moindre privilège](/rltoken/kWcpyLiW-xy2RuYjcl7mqw)
* [50 minutes - 6 vidéos - Injections SQL, CSRF, XSS ...](/rltoken/cjuFPXAUnlUva_piNUW3oQ)
* [SSL et HTTPS](/rltoken/J9Lwpgq9LdwLKhQwlIJzPQ)
* [Injections SQL (SQLi) : principes, impacts, exploitations et bonnes pratiques de sécurité](/rltoken/I2AySc2NvuRF3NlEWRxiHw)
* [ Tout ce qu'il faut savoir sur les failles CSRF en 5 minutes](/rltoken/HMidFMyTqIaRilSv-e4QAg)
* [Tout ce qu'il faut savoir sur les failles XSS en 5 minutes](/rltoken/GRbB565hLWi6AWQSvj4TOQ)
* [Découverte de MySQL : Sauvegarde ses bases avec mysqldump](/rltoken/xmtVQjR8Ph_U7RlecshA0w)
* [OWASP](/rltoken/fKgOdWpZs5ODK1mT7wWl4w)

<br>

#### Suggestions des projets (à faire / refaire / revisiter, en cas de besoin)
* [Web infrastructure design](/rltoken/Q_LMZgma9psHRxlIHj8Ugw)
* **==> Si vous n'avez pas accès à ces projets n'hésitez pas à demander à votre SWE ou à la personne qui le / la remplace s'il / elle est absent(e).**


#### Testing
##### Pour RNCP 5 seulement. Pour le RNCP 6 il y a un projet sur le DevOps et le testing donc pas besoin de consulter cette partie
* Pensez à préparer un jeu de test,  comment vous avez effectuer les tests ?
	* Des tests manuels avec Postman ?
	* Des test unitaires ?
	* etc...
* Pensez à prendre des captures d'écrans des tests effectués pour les ajouter dans le rapport du titre RNCP
* Pensez à bien organiser et planifier les scénarios de tests avant de passer à l'action
* Pensez à ajouter des jeux de tests effectuer dans le rapport.
* **Ressources sur les tests :**
	* [Comment faire des tests unitaires ?](/rltoken/eMQMg6vzLIzEYIUI2JizKg)
	* [Tests d'intégration](/rltoken/OfbZnEQJE2zkIxwtMoxb1Q)
	* [Vidéo - tester son API avec Postman](/rltoken/0KO5AK0on-CBPBSwdNvRTw)

<br>


## Task
### 0. Quiz Validé ! <a name='subparagraph0'></a>

* C'est fini, il n'y a plus rien à faire dans ce projet.
* Sinon n'hésitez pas à revoir les questions du Quiz et les ressources en cas de besoin.

---


## Authors
Ksyv - [GitHub Profile](https://github.com/ksyv)
