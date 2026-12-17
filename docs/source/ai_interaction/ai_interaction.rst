.. note::

    Ciao! Benvenuto nella Community di appassionati di Raspberry Pi, Arduino e ESP32 di SunFounder su Facebook! Approfondisci il mondo di Raspberry Pi, Arduino ed ESP32 insieme ad altri entusiasti.

    **Perché unirti?**

    - **Supporto Esperto**: Risolvi problemi post-vendita e supera le sfide tecniche con l'aiuto del nostro team e della comunità.
    - **Impara e Condividi**: Scambia suggerimenti e tutorial per migliorare le tue competenze.
    - **Anteprime Esclusive**: Accedi in anticipo agli annunci dei nuovi prodotti e scopri in anteprima le novità.
    - **Sconti Speciali**: Approfitta di sconti esclusivi sui nostri prodotti più recenti.
    - **Promozioni e Concorsi Festivi**: Partecipa a concorsi e promozioni speciali durante le festività.

    👉 Sei pronto a esplorare e creare con noi? Clicca su [|link_sf_facebook|] e unisciti oggi stesso!

Integrazione dell'IA e sviluppo della robotica intelligente
==============================================================

Vai oltre il movimento e la visione aggiungendo **voce** e **intelligenza artificiale**.  
Qui esplorerai la sintesi vocale (TTS), il riconoscimento vocale (STT) e i modelli linguistici di grandi dimensioni (LLM) per aggiungere input vocale, output vocale e interazione basata su LLM al tuo PiDog.

Panoramica dello Sviluppo di IA
-------------------------------

Questo capitolo introduce l'integrazione delle tecnologie di intelligenza artificiale in una piattaforma robotica programmabile. I progetti mostrano come gli utenti possano combinare modelli linguistici di grandi dimensioni, visione artificiale, riconoscimento vocale, sintesi vocale, input dei sensori e controllo del movimento robotico tramite la programmazione in Python e framework software configurabili.

A seconda del progetto scelto, gli utenti potrebbero dover installare pacchetti software aggiuntivi, configurare modelli AI locali, registrarsi presso provider di servizi AI di terze parti, ottenere credenziali API e stabilire la connettività di rete.

Le applicazioni di IA generativa documentate vengono eseguite su un Raspberry Pi acquistato separatamente e, ove applicabile, comunicano con servizi AI esterni.

Questi progetti sono destinati allo sviluppo di IA, all'ingegneria robotica, all'istruzione tecnica e alla sperimentazione da parte di utenti di età pari o superiore ai 16 anni.

Architettura del Sistema Robotico IA di PiDog
---------------------------------------------

.. image:: ../img/pidog_ai_architecture.png
    :width: 820
    :align: center
    :alt: Architettura del sistema robotico IA di PiDog

.. note::

    Diagramma concettuale dell'architettura tecnica. Il flusso di dati e le connessioni esatte tra i moduli sono soggetti a conferma da parte del team di R&D in base all'implementazione software effettiva.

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
