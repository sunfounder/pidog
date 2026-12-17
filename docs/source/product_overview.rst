.. note::

    Bonjour, bienvenue dans la communauté SunFounder Raspberry Pi & Arduino & ESP32 Enthusiasts sur Facebook ! Plongez plus profondément dans l'univers du Raspberry Pi, Arduino et ESP32 avec d'autres passionnés.

    **Pourquoi nous rejoindre ?**

    - **Support d'experts** : Résolvez les problèmes après-vente et les défis techniques avec l'aide de notre communauté et de notre équipe.
    - **Apprendre & Partager** : Échangez des astuces et des tutoriels pour améliorer vos compétences.
    - **Aperçus exclusifs** : Bénéficiez d'un accès anticipé aux annonces de nouveaux produits et aux avant-premières.
    - **Réductions spéciales** : Profitez de réductions exclusives sur nos nouveaux produits.
    - **Promotions festives et concours** : Participez à des concours et à des promotions spéciales pendant les fêtes.

    👉 Prêt à explorer et à créer avec nous ? Cliquez sur [|link_sf_facebook|] et rejoignez-nous dès aujourd'hui !

.. _product_overview:

Présentation du produit
=======================

Description du produit
----------------------

PiDog est un kit de développement robotique IA quadrupède programmable basé sur la plateforme Raspberry Pi, conçu pour les makers, développeurs, ingénieurs, enseignants et apprenants avancés en technologies âgés de 16 ans et plus.

Doté d'une structure mécanique en alliage d'aluminium, de 12 servomoteurs à engrenages métalliques, d'une carte d'extension Robot HAT, d'un module caméra, d'un capteur de distance ultrasonique, d'un capteur de direction sonore, d'une IMU à 6 DOF, de deux capteurs tactiles et d'une carte lumineuse RGB programmable, PiDog offre une plateforme extensible pour l'ingénierie robotique et le développement de systèmes embarqués.


.. image:: img/pidog_intro.png
   :width: 700
   :align: center
   :alt: Composants PiDog légendés : capteur de télémétrie ultrasonique, module caméra 5 MP, 12 servomoteurs à engrenages métalliques, carte lumineuse RGB 11 canaux, Robot HAT et châssis en alliage d'aluminium.

Grâce à la programmation Python et à des bibliothèques logicielles configurables, les utilisateurs peuvent explorer le contrôle du mouvement quadrupède, la vision par ordinateur, l'intégration de capteurs, la reconnaissance vocale, la synthèse vocale, l'intégration de grands modèles de langage et le développement d'agents IA. PiDog prend également en charge l'interaction vocale programmable et les comportements robotiques biomimétiques.

Les utilisateurs doivent assembler la structure mécanique, installer un Raspberry Pi acheté séparément, configurer le système d'exploitation, calibrer les servomoteurs et mettre en place l'environnement de développement logiciel nécessaire avant la mise en service.

PiDog est destiné au développement robotique, à l'éducation technique, à l'expérimentation en IA et aux applications d'ingénierie. Pour obtenir une assistance technique, veuillez contacter service@sunfounder.com.

Utilisateurs cibles et utilisation prévue
------------------------------------------

**Âge recommandé : 16 ans et plus**

PiDog est destiné aux makers, développeurs, ingénieurs, enseignants, passionnés de robotique et apprenants avancés en technologies âgés de 16 ans et plus.

Il est conçu pour :

* L'ingénierie robotique et le contrôle du mouvement
* La programmation Python et le développement logiciel
* Les systèmes embarqués et l'intégration matérielle électronique
* La vision par ordinateur et le traitement des données de capteurs
* L'intelligence artificielle et l'intégration de grands modèles de langage
* Le développement d'agents IA et le contrôle robotique intelligent
* L'éducation technique avancée et l'expérimentation

Le kit nécessite un assemblage mécanique, des connexions électroniques, l'installation du système d'exploitation, la configuration logicielle et le calibrage du matériel.

Un ordinateur monocarte Raspberry Pi est requis et n'est pas inclus.

PiDog n'est pas destiné à être utilisé par des enfants de moins de 14 ans.


Configuration du produit telle que fournie
------------------------------------------

PiDog est fourni sous la forme d'un kit de développement robotique non assemblé comprenant des composants mécaniques, des modules électroniques, des servomoteurs, des capteurs, des câbles et des accessoires de montage.

L'ordinateur monocarte Raspberry Pi, la carte microSD et l'adaptateur secteur externe doivent être préparés séparément.

Les utilisateurs doivent réaliser l'assemblage mécanique, l'installation du matériel, la configuration du système d'exploitation, l'installation des logiciels et les procédures de calibrage des servomoteurs applicables avant d'utiliser le robot.

Les applications d'IA nécessitent des logiciels supplémentaires et la configuration d'un modèle ou d'un service, selon le projet choisi.


.. image:: img/pidog_package.jpg
   :width: 700
   :align: center
   :alt: Contenu du kit PiDog non assemblé : pièces en alliage d'aluminium, servomoteurs, modules électroniques, câbles et accessoires de montage.

Spécifications techniques du produit
------------------------------------

.. list-table::
    :header-rows: 1
    :widths: 35 65

    * - Paramètre
      - Spécification
    * - Type de produit
      - Kit de développement robotique IA programmable
    * - Âge recommandé
      - 16 ans et plus
    * - Structure mécanique
      - Alliage d'aluminium
    * - Configuration du robot
      - Plateforme robotique quadrupède
    * - Actionneurs
      - 12 servomoteurs à engrenages métalliques
    * - Plateforme de calcul
      - Raspberry Pi (non inclus)
    * - Carte d'extension
      - SunFounder Robot HAT
    * - Langage de programmation
      - Python
    * - Système d'exploitation
      - Raspberry Pi OS (64 bits)
    * - Vision par ordinateur
      - Traitement d'images par caméra
    * - Détection de mouvement
      - IMU à 6 DOF
    * - Détection de distance
      - Capteur ultrasonique
    * - Détection acoustique
      - Capteur de direction sonore
    * - Entrée tactile
      - Double capteur tactile
    * - Intégration IA
      - LLM locaux et en ligne configurables
    * - Intégration d'agent IA
      - OpenClaw
    * - Assemblage requis
      - Oui
    * - Configuration logicielle requise
      - Oui



Flux de travail de développement robotique
------------------------------------------

Le flux de travail suivant résume le processus de développement pour la plateforme PiDog.

.. image:: img/pidog_development_workflow.png
    :width: 760
    :align: center
    :alt: Flux de travail de développement robotique PiDog : assemblage mécanique, installation du Raspberry Pi, configuration de Linux et du réseau, installation des logiciels et bibliothèques, calibrage des servomoteurs et tests matériels, puis développement d'applications robotiques et IA.

#. **Assemblage mécanique** — Assemblez la structure mécanique et installez les modules électroniques.
#. **Installation du Raspberry Pi** — Installez la carte Raspberry Pi achetée séparément.
#. **Configuration de Linux et du réseau** — Installez le système d'exploitation et configurez la connectivité réseau.
#. **Installation des logiciels et des bibliothèques** — Mettez en place l'environnement de développement Python et installez les bibliothèques requises.
#. **Calibrage des servomoteurs et tests matériels** — Calibrez les servomoteurs et vérifiez les fonctions matérielles.
#. **Développement d'applications robotiques et IA** — Développez des programmes robotiques, de la vision par ordinateur, des applications LLM et d'agents IA.

L'ordre exact d'assemblage et de calibrage suit le flux de travail réel des versions V1/V2.
