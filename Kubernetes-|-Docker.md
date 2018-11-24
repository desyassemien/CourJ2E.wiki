GENERALITE SUR LES CONTENEURS

Les conteneurs sont une méthode de virtualisation de système d’exploitation permettant de lancer une application et ses dépendances à travers un ensemble de processus isolés du reste du système. Cette méthode permet d’assurer le déploiement rapide et stable des applications dans n’importe quel environnement informatique.
En plein essor depuis plusieurs années, les containers ont modifié la façon dont nous développons, déployons et maintenons des logiciels. De par leur légèreté et leur flexibilité, ils ont permis l’apparition de nouvelles formes d’architectures d’application, consistant à constituer des applications au sein de containers séparés pour ensuite déployer ces containers sur un cluster de machines virtuelles ou physiques. Les conteneurs sur lesquels porteront notre étude sont : Kunernetes et Dockers.

KUBERNETES

I-PRESENTATION

Kubernetes est un projet Open Source créé par Google en 2015.
C’est en effet un système permettant d’exécuter et de coordonner des applications containerisées sur un cluster de machines. C’est aussi une plateforme conçue pour gérer entièrement le cycle de vie des applications et services containerisés en utilisant des méthodes de prédictibilité, de haute disponibilité.
Compatible avec Docker, Kubernetes fonctionne avec n’importe quel système de container conforme au standard Open Container Initiative en termes de formats d’images et d’environnements d’exécution.
Le principal intérêt de Kubernetes est de permettre aux entreprises de se focaliser sur la façon dont ils veulent que les applications fonctionnent, plutôt que sur des détails spécifiques d’implémentation. 
Kubernetes fournit les outils nécessaires à la création et au déploiement d’applications distribuées fiables et évolutives en réduisant de façon considérable les efforts nécessaires. En effet, il suffit d’indiquer à Kubernetes comment composer une application à partir d’un ensemble de containers, et la plateforme prend en charge le déploiement et assure la synchronisation des composants entre eux. La plateforme sert aussi au déploiement continu de nouvelles versions d’applications, éliminant les temps de maintenance. Ses mécanismes permettent de mettre à jour les images de containers et même de revenir en arrière en cas de problème.

II- AVANTAGES

	Rapidité

Kubernetes permet de mettre à jour l'application sans interruption à très grande vitesse se sorte à ce qu’il n’y est pas de temps mort et que l’application soit disponible de manière constante.

	Immutabilité

Kubernetes encouragent les développeurs à construire des systèmes distribués respectant les principes d'infrastructure immuable. Dans une infrastructure immuable, un artefact créé ne sera pas modifié lors des modifications apportées par l'utilisateur.
Dans une infrastructure immuable, si vous souhaitez mettre à jour votre application, vous créez simplement une nouvelle image de conteneur avec une nouvelle balise et vous la déployez, ce qui tue l'ancien conteneur avec l'ancienne version d'image. De cette façon, vous avez toujours un enregistrement d'artefact de ce que vous avez fait et s'il y avait une erreur dans votre nouvelle image, vous pouvez facilement revenir à l'image précédente.

	Configuration déclarative

Tout dans kubernetes est un objet de configuration déclaratif qui représente l'état souhaité du système. C'est une alternative à la configuration impérative traditionnelle, où l'état du système est défini par l'exécution d'une série d'instructions plutôt que par une déclaration de l'état souhaité du système.
La configuration déclarative permet à l'utilisateur de décrire exactement l'état du système et est beaucoup moins sujet aux erreurs. 

	Systèmes d'auto-guérison

Lorsque kubernetes reçoit une configuration d'état souhaitée, il ne prend pas simplement des actions pour faire en sorte que l'état actuel corresponde à l'état souhaité en une seule fois, mais il effectue en permanence des actions pour s'assurer qu'il le reste au fil du temps.
Par exemple, si vous affirmez l’état souhaité de 3 répliques d’une application donnée, kubernetes ne créera pas seulement 3 répliques, mais garantira en permanence l’existence de 3 répliques exactement. Si vous en détruisez manuellement un, kubernetes en remettra un pour qu'il corresponde à l'état souhaité.

	Découplage

Dans une architecture découplée, chaque composant est séparé des autres composants par des API définies et des équilibreurs de charge de service. Les API fournissent un tampon entre l'implémenteur et le consommateur, et les équilibreurs de charge fournissent un tampon entre les instances en cours d'exécution de chaque service. Le découplage des composants via des équilibreurs de charge facilite la mise à l'échelle des programmes composant votre service, car il est possible d'augmenter la taille du programme sans ajuster ni reconfigurer les autres couches de votre service.

	Mise à l'échelle d'applications et de clusters

La mise à l'échelle est assez facile en raison de la nature déclarable et immuable des kubernetes.  Cependant, avec la mise à l'échelle automatique, cela suppose qu'il y a suffisamment de ressources disponibles. Sinon, vous devrez redimensionner le cluster lui-même. Kubernetes facilite également cette tâche car chaque machine du cluster est identique à toute autre machine et que les applications elles-mêmes sont découplées de la machine par conteneurs. 

	Construction d'architectures de microservice découplées

Lors de la création d'architectures de microservices, plusieurs équipes travaillent sur un service unique, ce qui serait utilisé par d'autres équipes pour la mise en œuvre de leurs services. L'agrégation de tous ces services fournit finalement la mise en œuvre de la surface totale du produit.
Kubernetes fournit de nombreuses abstractions et API pour l'activer.
Les services Kubernetes fournissent l’équilibrage de la charge, le nommage et la découverte permettant d’isoler un microservice d’un autre.


	Séparation des préoccupations

Pour expliquer cela simplement, le développeur d’applications s’appuie sur le SLA (Service Level Agreement) fourni par l’API d’orchestration du conteneur, sans se soucier de la manière dont il est réalisé. De même, l’ingénieur de la fiabilité des API d’orchestration se concentre sur la fourniture du SLA de l’API d’orchestration sans se soucier des les applications qui fonctionnent dessus.
Cette séparation des préoccupations ou ce découplage signifie qu'une petite équipe exécutant un cluster Kubernetes peut être chargée de prendre en charge des milliers d'équipes exécutant leurs applications au sein de ce cluster.


	Abstraction de l'infrastructure

Kubernetes sépare les développeurs de machines spécifiques. Dans le contexte du cloud, cela permet une grande portabilité, car les développeurs utilisent une API de niveau supérieur, implémentée en termes d'API d'infrastructure cloud spécifiques.
Cela permet aux développeurs de transférer leurs applications entre environnements, ce qui revient à envoyer la configuration déclarative au nouveau cluster. Kubernetes a un certain nombre de plugins qui peuvent vous abstenir d'un nuage particulier. 
Efficacité
Dans Kubernetes, les applications peuvent être co-localisées sur les mêmes machines sans se toucher. Cela signifie que les tâches de plusieurs utilisateurs peuvent être regroupées sur moins de machines. Ceci, à son tour, offre une plus grande efficacité et réduit également les coûts en matériel, car moins de machines sont utilisées.


III-INCONVENIENTS

	Incompatibilité avec certaines tâches

Thomas Bittman fait remarquer que les conteneurs, bien que polyvalents, sont loin de pouvoir remplacer tous les déploiements de machines virtuelles (VM) existants. En effet, tout comme d'anciennes applications se prêtaient mieux à des déploiements physiques aux premiers temps de la virtualisation, certaines applications ne conviennent pas du tout à une virtualisation en conteneurs.


	roblème des dépendances

Les VM classiques sont extrêmement autonomes, chacune comprenant un système d'exploitation (OS) unique, des pilotes et des composants d'application. Elles peuvent également migrer vers n'importe quel autre système du moment qu'un hyperviseur approprié est disponible.
De leur côté, les conteneurs s'exécutent sur un OS et partagent la majeure partie du noyau sous-jacent ainsi qu'un grand nombre de fichiers binaires et de bibliothèques. D'après Bittman, les dépendances imposées aux conteneurs peuvent limiter la portabilité entre serveurs.


	Faiblesse relative de l'isolement

Les VM reposant sur un hyperviseur offrent un degré élevé d'isolement les unes des autres, car les ressources matérielles du système sont toutes virtualisées et présentées aux VM par le biais de l'hyperviseur.
Autrement dit, une bogue, un virus ou une intrusion peut porter atteinte à une VM sans se propager aux autres.


DOCKER

I-PRESENTATION

La philosophie de Docker est "Build, Ship, and Run Any App, Anywhere", cette phrase résume à elle seule tout l'intérêt et le fonctionnement de Docker. Via cette technologie , vous allez pouvoir développer votre application dans un conteneur Docker en utilisant la distribution et les outils de votre choix. Par la suite, vous allez pouvoir envoyer votre conteneur où vous le souhaitez que ce soit une personne ou une entité physique ou bien un cloud. Par la suite, vous allez pouvoir lancer votre application avec une certaine liberté d'action (gestion jusqu'à 1000 noeuds, update rapide sans latence...).
Docker est donc ce que l'on va appeler un "Hyperviseur" de conteneurs, grâce à lui vous allez pouvoir gérer et déployer facilement vos conteneurs, mais il ne s'arrête pas là.
L'architecture de Docker est divisée en trois parties :
•	Docker_Client
•	Docker_Host
•	Registry


Le Docker_Host contient le Daemon (processus) de Docker. C'est via celui-ci que nous allons pouvoir instancier un conteneur à partir d'une image système (de type Ubuntu par exemple).
Docker_Client est une application en lignes de commande qui vont permettre une communication entre l'utilisateur et le daemon présent dans le Docker_Host.
Registry est un serveur permettant l'envoi, le stockage, et la récuperation de vos images Docker stockées dans un registre privé. Nous y trouvons aussi le Docker hub, qui met à disposition des images prêtes à l'emploi, qu'elles soient vierges ou pour une utilisation spécifique dans un registre public.



II-AVANTAGES


	Normalisation et productivité

Les conteneurs Docker garantissent la cohérence sur plusieurs cycles de développement et de publication, normalisant votre environnement. L'un des principaux avantages d'une architecture basée sur Docker est en réalité la normalisation. Docker fournit des environnements de développement, de construction, de test et de production reproductibles.
Docker permet de valider vos images Docker et de les contrôler par la version, il  est rapide, ce qui vous permet d’effectuer rapidement des réplications et d’obtenir une redondance. 


	Efficacité CI

Docker vous permet de créer une image de conteneur et d'utiliser cette même image à chaque étape du processus de déploiement. Un avantage énorme de ceci est la possibilité de séparer des étapes non dépendantes et de les exécuter en parallèle. Le temps nécessaire pour passer de la construction à la production peut être considérablement accéléré. 

	Compatibilité et maintenabilité

L'un des avantages que toute l'équipe appréciera est la parité. La parité, en termes de Docker, signifie que vos images fonctionnent de la même manière, quel que soit le serveur ou l'ordinateur portable sur lequel elles fonctionnent


	Simplicité et configurations plus rapides

L'un des principaux avantages de Docker est sa simplicité. Les utilisateurs peuvent prendre leur propre configuration, la mettre en code et la déployer sans aucun problème. Comme Docker peut être utilisé dans une grande variété d’environnements, les exigences de l’infrastructure ne sont plus liées à l’environnement de l’application.


	Déploiement rapide

Docker parvient à réduire le déploiement à quelques secondes. Cela est dû au fait qu'il crée un conteneur pour chaque processus et ne démarre pas un système d'exploitation. Les données peuvent être créées et détruites sans crainte que le coût pour les récupérer soit supérieur à ce qui est abordable.


	Déploiement et test continus

Docker garantit des environnements cohérents du développement à la production. Les conteneurs Docker sont configurés pour gérer toutes les configurations et dépendances en interne.
Docker vous permet vraiment de créer, tester et publier des images pouvant être déployées sur plusieurs serveurs. Même si un nouveau correctif de sécurité est disponible, le processus reste le même. Vous pouvez appliquer le correctif, le tester et le diffuser en production.

	Plateformes multi-cloud

L'un des plus grands avantages de Docker est la portabilité. Au cours des dernières années, tous les principaux fournisseurs d'informatique en nuage, y compris Amazon Web Services (AWS) et la plate-forme Google Compute (GCP), ont adopté la disponibilité de Docker et ajouté une assistance individuelle.

	Isolement

Docker veille à ce que vos applications et vos ressources soient isolées et séparées. Docker s'assure que chaque conteneur dispose de ses propres ressources, isolées des autres conteneurs. Vous pouvez avoir différents conteneurs pour des applications distinctes exécutant des piles complètement différentes. Docker vous aide à assurer la suppression des applications propres, car chaque application s'exécute sur son propre conteneur. Si vous n'avez plus besoin d'une application, vous pouvez simplement supprimer son conteneur. Il ne laissera aucun fichier temporaire ou de configuration sur votre système d'exploitation hôte. 
En plus de ces avantages, Docker veille également à ce que chaque application utilise uniquement les ressources qui lui ont été attribuées. 


	Sécurité

Le dernier de ces avantages à utiliser Docker est la sécurité. Du point de vue de la sécurité, Docker veille à ce que les applications qui s'exécutent sur des conteneurs soient complètement séparées et isolées les unes des autres, vous permettant ainsi de contrôler entièrement les flux et la gestion du trafic. Aucun conteneur Docker ne peut examiner les processus s'exécutant dans un autre conteneur. D'un point de vue architectural, chaque conteneur dispose de son propre ensemble de ressources, allant du traitement aux piles réseau.


III-INCONVENIENTS

	Les conteneurs ne fonctionnent pas à des vitesses nues 

 Les conteneurs consomment des ressources plus efficacement que les machines virtuelles. Toutefois, les conteneurs restent soumis à une surcharge de performances en raison de la superposition de réseaux, de l’interfaçage entre les conteneurs et le système hôte, etc. Si vous voulez une performance 100% métal nu, vous devez utiliser du métal nu, pas des conteneurs.

	L'écosystème des conteneurs est fracturé 

Bien que la plate-forme principale de Docker soit open source, certains produits de conteneur ne fonctionnent pas avec d'autres, généralement en raison de la concurrence entre les entreprises qui les soutiennent. Par exemple, OpenShift, la plate-forme de conteneur en tant que service de Red Hat, fonctionne uniquement avec l'orchestrateur Kubernetes.

	Le stockage de données persistant est compliqué

De par leur conception, toutes les données contenues dans un conteneur disparaissent pour toujours lorsque le conteneur s'arrête, à moins que vous ne les sauvegardiez ailleurs auparavant. Il existe des moyens de sauvegarder des données de manière permanente dans Docker, tels que Docker Data Volumes, mais il s'agit sans doute d'un défi qui n'a toujours pas été résolu de manière transparente.


	Les applications graphiques ne fonctionnent pas bien

 Docker a été conçu comme une solution permettant de déployer des applications serveur ne nécessitant pas d'interface graphique. Bien qu'il existe certaines stratégies créatives (telles que le transfert de vidéo X11) que vous pouvez utiliser pour exécuter une application graphique dans un conteneur, ces solutions sont au mieux encombrantes.


	Toutes les applications ne bénéficient pas des conteneurs 

En général, seules les applications conçues pour s'exécuter sous la forme d'un ensemble de microservices discrets peuvent tirer le meilleur parti des conteneurs. Sinon, le seul avantage réel de Docker est qu’il peut simplifier la livraison des applications en offrant un mécanisme d’emballage simple.


