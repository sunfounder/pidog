.. note::

    Bonjour, bienvenue dans la communauté SunFounder Raspberry Pi & Arduino & ESP32 Enthusiasts sur Facebook ! Plongez plus profondément dans l'univers de Raspberry Pi, Arduino et ESP32 avec d'autres passionnés.

    **Pourquoi rejoindre ?**

    - **Support d'experts** : Résolvez les problèmes après-vente et relevez les défis techniques avec l'aide de notre communauté et de notre équipe.
    - **Apprendre et partager** : Échangez des astuces et des tutoriels pour améliorer vos compétences.
    - **Aperçus exclusifs** : Bénéficiez d'un accès anticipé aux annonces de nouveaux produits et à des avant-premières.
    - **Réductions spéciales** : Profitez de remises exclusives sur nos produits les plus récents.
    - **Promotions festives et concours** : Participez à des concours et à des promotions spéciales lors des fêtes.

    👉 Prêt à explorer et à créer avec nous ? Cliquez sur [|link_sf_facebook|] et rejoignez-nous dès aujourd'hui !

Intégration de l'IA et développement robotique intelligent
============================================================

Allez au-delà du mouvement et de la vision en ajoutant **la parole** et **l'IA**.
Vous explorerez ici la synthèse vocale (TTS), la reconnaissance vocale (STT) et les grands modèles de langage (LLMs) afin d'ajouter l'entrée vocale, la sortie vocale et les interactions basées sur les LLM à votre PiDog.

Vue d'ensemble du développement IA
----------------------------------

Ce chapitre présente l'intégration des technologies d'intelligence artificielle dans une plateforme robotique programmable. Les projets montrent comment les utilisateurs peuvent combiner grands modèles de langage, vision par ordinateur, reconnaissance vocale, synthèse vocale, entrées de capteurs et contrôle du mouvement robotique grâce à la programmation Python et à des frameworks logiciels configurables.

Selon le projet choisi, les utilisateurs peuvent avoir besoin d'installer des paquets logiciels supplémentaires, de configurer des modèles d'IA locaux, de s'inscrire auprès de fournisseurs de services d'IA tiers, d'obtenir des identifiants API et d'établir une connexion réseau.

Les applications d'IA générative décrites s'exécutent sur un Raspberry Pi acheté séparément et, le cas échéant, communiquent avec des services d'IA externes.

Ces projets sont destinés au développement IA, à l'ingénierie robotique, à l'éducation technique et à l'expérimentation par des utilisateurs âgés de 16 ans et plus.

Architecture du système robotique IA PiDog
------------------------------------------

.. image:: ../img/pidog_ai_architecture.png
    :width: 820
    :align: center
    :alt: Architecture du système robotique IA PiDog

.. note::

    Schéma d'architecture technique conceptuel. Le flux de données exact et les connexions entre modules restent à confirmer par l'équipe R&D en fonction de l'implémentation logicielle réelle.

.. toctree::
    :maxdepth: 1

    python_tts_espeak_pico2wave
    python_tts_piper_openai
    python_stt_vosk
    python_llm_ollama
    python_online_llms
    python_local_chatbot
    python_ai_robot
    ../openclaw
