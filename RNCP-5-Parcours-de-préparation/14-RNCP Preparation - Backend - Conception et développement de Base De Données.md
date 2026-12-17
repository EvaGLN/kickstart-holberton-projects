<div align="center"><img src="https://github.com/ksyv/holbertonschool-web_front_end/blob/main/baniere_holberton.png"></div>

# RNCP Preparation - Backend - Conception et développement de Base De Données

## Table of Contents :

  - [0. Quiz Validé !](#subparagraph0)
# RNCP Preparation - Backend - Conception et développement de Base De Données
<br>

#### Clarification
* Selon la spécialisation choisie, vous allez soit découvrir de nouvelles choses dans **tout le parcours** de la préparation au passage de titre RNCP,  soit revoir des éléments que vous connaissez déjà.
* **Très important**
	* La série des projets de préparation au titre RNCP est constituée principalement d'une liste de ressources, des documentations, des rappels et de quizzes Et non pas des tâches.
	* L'objectif est de mieux vous préparer à ce qui est attendu **d'un point de vue technique** dans le rapport et **à l'entretien technique auprès des jurés**.
	* Les questions des quizzes couvrent des questions types que nombreux candidats ont eu mais ça reste toujours une liste non-exhaustive OU **des questions qui vous rapprochent des questions sur des sujets qu'on peut vous poser** !

<br>

#### Introduction
* Ce projet constitue un des piliers du titre RNCP, surtout le **RNCP 6**.
* Vous devez avoir des connaissances sur les bases de données SQL (MySQL  ou autre SGBD..) et les BDD NoSQL (surtout MongoDB).
* **Il est fortement préconisé d'utiliser une BDD SQL pour le titre RNCP au lieu d'une BDD NoSQL**.
* Une BDD NoSQL est acceptée mais dans ce cas là, les jurés vous poseront beaucoup plus de questions sur la conception et le développement d'une BDD SQL.
* Pour **cette partie** là qui **constitue tout un bloc** dans le titre **RNCP 6 - CDA**, assez souvent les jurés posent des questions de type / demandent de savoir:
	* Expliquer la différence entre SQL et NoSQL
	* Expliquer et parler des jointures dans les BDD SQL.
	* Demander au candidat de dessiner une BDD en lui donnant un exemple et d'écrire une requête SQL sur le tableau blanc (d'habitude pour faire des jointures) OU on peut prendre votre schéma de BDD et vous demander de faire une requête où vous devrez faire des jointures.
	* Poser des questions sur des décisions techniques prises sur la conception de votre BDD.
	* Poser des questions sur les failles de sécurité communes qu'on peut trouver et comment se protéger d'eux, notamment:
		* Les injections SQL (il vaut mieux présenter comment vous avez fait pour protéger votre application contre cette faille OU comment votre framework protège contre cette faille).
		* L'intérêt de faire une BDD de backup (pourquoi et comment). Être capable de l'expliquer sans le faire est suffisant.
		* La protection de données (qui sera évoquée dans un autre project).
		* L'intérêt d'ajouter un système de monitoring pour surveiller l'état de l'application etc... Être capable de l'expliquer sans le faire est suffisant.
		* Et bien plus d'autres failles (si vous voulez aller plus loin)...

<br>

#### Concepts et notions
* SQL
* NoSQL
* SGBD (DBMS en Anglais)
* Différence entre Langage et SGBD
* Conception de la BDD
* **Méthode Merise**
* UML - Entity Relationship Diagram (Diagramme Entité - Association)
* Les propriétés ACID

<br>

#### Les objectifs
* Pour compléter à ce qui est noté dans l'introduction, vous devez :
	* Avoir des bonnes bases en SQL et MySQL.
	* Connaître la différence entre SQL (Langage) et MySQL (SGBD).
	* Avoir des connaissances en NoSQL (au moins un système comme MongoDB).
	* Savoir faire une conception de BDD en faisant un ERD (Entity-Relationship Diagram) en UML avant de faire du code !
	* **Savoir ce que c'est la méthode MERISE et ses différents modèles de conception de BDD, pour le RNCP 6 . Sans cela le bloc de compétence Base de données ne sera pas validé !!**
	* Etre capable d'expliquer et de justifier ses choix techniques de conception de BDD.
	* Etre capable de faire un MCD, un MLD et un MPD propres (méthode merise) surtout pour le RNCP 6 - CDA.
	* Maitriser les associations, les entités, les cardinalités et savoir les définir correctement.
* Le MCD est le premier modèle que vous devez conceptualiser et c'est vraiment la base pour les deux autres modèles. Donc faites attention quand à la création de ce modèle, parce que c'est la partie sur laquelle est basée tout le reste et les jurés ont tendance à poser plus de questions sur les décisions techniques prises sur ce modèle (MCD).
* Il est **très très important** de penser à la conception de la BDD avant de faire du code !! (il y a des outils qui transforment les diagrammes en code déjà).
* Connaître quelques failles de sécurité, notamment les injections SQL, ce qu'elles sont, comment s'en prémunir ... est vraiment le minimum que vous devez savoir !
* Vous devez soit héberger vos BDD, soit savoir **au moins** où les héberger et compléter ça avec un diagramme de déploiement pour toute l'application si possible !
* Savoir comment rendre sa BDD évolutive (scalability (EN) - évolutivité (FR))

<br>

#### Les ressources
* [Live Coding (1 heure) -Méthode MERISE et conception de BDD complète avec un vrai exemple](/rltoken/UW_fORC4HhxDoAcrD0hylA) (NB: contrairement à ce qui est indiqué dans la vidéo, il ne faut pas mettre les ID dans le MCD !!).
* [Présentation utiliser pour le Live coding sur la méthode MERISE](/rltoken/34fhAK6A1i0gYv2zg8L-Zg).
* [Modélisation de MCD avec la méthode Merise](/rltoken/b-ObvIQXeT1Nd1XRxzPjjg)
* [Playlist complète (formation) sur la méthode Merise](/rltoken/U285oqwthqqs6yjLxiySHA)
* [(vidéo 4 minutes) - Un exemple d'une injection SQL et comment se prémunir d'elle - avec SQLMap](/rltoken/hrlouP2kLuV78-cjl_EPVA)
* [Les différents types d'injections SQL et comment les trouver](/rltoken/VdAUehFYTmrYuEwP3b866w)
* [SQL injection with an example in 2 minutes](/rltoken/XXYzyJI4YMZaXV253T0drw)
* [Comment faire un diagramme EA - Tutoriel](/rltoken/IGjZVoKWZp8JV2AMuAWchg)
* [Jointures SQL : 12 questions pratiques avec des réponses détaillées](/rltoken/fTF6YwevW6oAbcEp3Jpz8g)
* [Les propriétés ACID](/rltoken/TUChW-tCM3O-HLRDMfYsww)
* [Scalabilité horizontale vs scalabilité verticale](/rltoken/u0C5gwpGS_fCqudLV5cfqg)
* [SQL.SH - Site pour apprendre et faire des exercices SQL](/rltoken/HAD1LiILsI3hsJ3He8q1PA)
* [Présentation - Scalabilité / Scalability](/rltoken/yHoG6EN68nKVaiAkIDncoA)

<br>

#### Exemple de sites pour l'hébergement de BDD
* [MongoDB Atlas - pour héberger une BDD MongoDB - gratuit à une certaine limite](/rltoken/XSo7RnadFKBXYHmZmuS3Iw)
* [GoogieHost - Pour héberger une BDD SQL avec des panneaux de configuration intégrés](/rltoken/xGdQWDq3nSuYqIumjdx2Dw)
* [000webHost - Pour héberger des application MySQL PHP gratuitement](/rltoken/8FbjSRoJvsjm4BLLDHkDHQ)
* Il y a aussi les fameux sites d'hébergement sur le cloud (**n'hésitez pas à voir le github students pack pour utiliser des outils gratuitement**) comme:
	* DigitalOcean
	* AWS
	* Google Cloud
	* Azure
	* Heroku

<br>

#### Suggestions des projets (à faire / refaire / revisiter, en cas de besoin)
* [SQL - Introduction](/rltoken/9wejdrUafd69eSR400ZECQ)
* [SQL - More queries](/rltoken/2VKsxIotLwG3HgcPIfB_uA)
* [NoSQL](/rltoken/wlprTA7WTZhO8mSPx0qqhQ)
* [MySQL advanced](/rltoken/DKcHB413nNTsuNpKQSmEkg)
* **==> Si vous n'avez pas accès à ces projets n'hésitez pas à demander à votre SWE ou à la personne qui le / la remplace s'il / elle est absent(e).**


<br>

#### Les outils qu'on peut utiliser pour la conception
* [DBdiagram.io - outil pour faire un ERD qui permet de l'exporter en code par la suite](/rltoken/IpQwT-Hr-5gDpqM6QZcWpA)
* [Miro](/rltoken/WSbk9uiNCg0ih3ir9-fVCQ)
* [Lucidchart](/rltoken/K77h3SFtgm-DkQBSYMKUfQ)
* [Draw.io](/rltoken/5uaMLe4ADtyy7RwK65M1FA)

<br>


## Task
### 0. Quiz Validé ! <a name='subparagraph0'></a>

* C'est fini, il n'y a plus rien à faire dans ce projet.
* Sinon n'hésitez pas à revoir les questions du Quiz et les ressources en cas de besoin.

---


## Authors
Ksyv - [GitHub Profile](https://github.com/ksyv)
