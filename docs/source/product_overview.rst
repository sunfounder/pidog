.. note::

    Ciao, benvenuto nella Community SunFounder su Facebook per gli appassionati di Raspberry Pi, Arduino ed ESP32! Approfondisci le tue conoscenze su Raspberry Pi, Arduino ed ESP32 insieme ad altri appassionati.

    **Perché Unirsi a Noi?**

    - **Supporto Esperto**: Risolvi i problemi post-vendita e affronta le sfide tecniche con l'aiuto della nostra community e del nostro team.
    - **Impara e Condividi**: Scambia suggerimenti e tutorial per migliorare le tue competenze.
    - **Anteprime Esclusive**: Ottieni l'accesso anticipato agli annunci dei nuovi prodotti e alle anteprime.
    - **Sconti Esclusivi**: Approfitta di sconti esclusivi sui nostri prodotti più recenti.
    - **Promozioni Festive e Giveaway**: Partecipa a concorsi e promozioni speciali durante le festività.

    👉 Pronto a esplorare e creare con noi? Clicca su [|link_sf_facebook|] e unisciti a noi oggi stesso!

.. _product_overview:

Panoramica del Prodotto
========================

Descrizione del Prodotto
------------------------

PiDog è un kit programmabile di sviluppo robotico quadrupede basato su intelligenza artificiale e sulla piattaforma Raspberry Pi, pensato per maker, sviluppatori, ingegneri, educatori e studenti di tecnologie avanzate di età pari o superiore ai 16 anni.

Con una struttura meccanica in lega di alluminio, 12 servomotori con ingranaggi metallici, una scheda di espansione Robot HAT, un modulo fotocamera, un sensore di distanza a ultrasuoni, un sensore di direzione del suono, un IMU a 6 gradi di libertà, due sensori touch e una scheda luminosa RGB programmabile, PiDog offre una piattaforma espandibile per l'ingegneria robotica e lo sviluppo di sistemi embedded.


.. image:: img/pidog_intro.png
   :width: 700
   :align: center
   :alt: Componenti PiDog con etichette: sensore di distanza a ultrasuoni, modulo fotocamera da 5 MP, 12 servo con ingranaggi metallici, scheda luminosa RGB a 11 canali, Robot HAT e telaio in lega di alluminio.

Attraverso la programmazione in Python e librerie software configurabili, gli utenti possono esplorare il controllo del movimento quadrupede, la visione artificiale, l'integrazione dei sensori, il riconoscimento vocale, la sintesi vocale, l'integrazione di modelli linguistici di grandi dimensioni e lo sviluppo di agenti AI. PiDog supporta inoltre l'interazione vocale programmabile e comportamenti robotici biomimetici.

Prima di mettere in funzione il robot, è necessario assemblare la struttura meccanica, installare un Raspberry Pi acquistato separatamente, configurare il sistema operativo, calibrare i servomotori e predisporre l'ambiente di sviluppo software necessario.

PiDog è destinato allo sviluppo robotico, all'istruzione tecnica, alla sperimentazione con l'IA e alle applicazioni di ingegneria. Per assistenza tecnica, contatta service@sunfounder.com.

Utenti Previsti e Uso Previsto
------------------------------

**Età consigliata: 16 anni e oltre**

PiDog è pensato per maker, sviluppatori, ingegneri, educatori, appassionati di robotica e studenti di tecnologie avanzate di età pari o superiore ai 16 anni.

È progettato per:

* Ingegneria robotica e controllo del movimento
* Programmazione in Python e sviluppo software
* Sistemi embedded e integrazione di hardware elettronico
* Visione artificiale ed elaborazione dei dati dei sensori
* Intelligenza artificiale e integrazione di modelli linguistici di grandi dimensioni
* Sviluppo di agenti AI e controllo robotico intelligente
* Istruzione tecnica avanzata e sperimentazione

Il kit richiede assemblaggio meccanico, collegamenti elettronici, installazione del sistema operativo, configurazione software e calibrazione dell'hardware.

È necessario un computer a scheda singola Raspberry Pi, che non è incluso.

PiDog non è destinato all'uso da parte di bambini di età inferiore ai 14 anni.


Configurazione del Prodotto come Fornito
-----------------------------------------

PiDog viene fornito come kit di sviluppo robotico da assemblare, contenente componenti meccanici, moduli elettronici, servomotori, sensori, cavi e accessori per il montaggio.

Il computer a scheda singola Raspberry Pi, la scheda microSD e l'alimentatore esterno devono essere preparati separatamente.

Prima di mettere in funzione il robot, gli utenti devono completare l'assemblaggio meccanico, l'installazione dell'hardware, la configurazione del sistema operativo, l'installazione del software e le procedure di calibrazione dei servomotori applicabili.

Le applicazioni di IA richiedono software aggiuntivi e la configurazione di modelli o servizi, a seconda del progetto scelto.


.. image:: img/pidog_package.jpg
   :width: 700
   :align: center
   :alt: Contenuto del kit PiDog non assemblato: parti in lega di alluminio, servomotori, moduli elettronici, cavi e accessori per il montaggio.

Specifiche Tecniche del Prodotto
--------------------------------

.. list-table::
    :header-rows: 1
    :widths: 35 65

    * - Parametro
      - Specifica
    * - Tipo di prodotto
      - Kit programmabile di sviluppo robotico con IA
    * - Età consigliata
      - 16+
    * - Struttura meccanica
      - Lega di alluminio
    * - Configurazione del robot
      - Piattaforma robotica quadrupede
    * - Attuatori
      - 12 servomotori con ingranaggi metallici
    * - Piattaforma di calcolo
      - Raspberry Pi (non inclusa)
    * - Scheda di espansione
      - SunFounder Robot HAT
    * - Linguaggio di programmazione
      - Python
    * - Sistema operativo
      - Raspberry Pi OS (64 bit)
    * - Visione artificiale
      - Elaborazione delle immagini tramite fotocamera
    * - Rilevamento del movimento
      - IMU a 6 gradi di libertà
    * - Rilevamento della distanza
      - Sensore a ultrasuoni
    * - Rilevamento acustico
      - Sensore di direzione del suono
    * - Input tattile
      - Due sensori touch
    * - Integrazione IA
      - LLM locali e online configurabili
    * - Integrazione di agenti AI
      - OpenClaw
    * - Assemblaggio richiesto
      - Sì
    * - Configurazione software richiesta
      - Sì



Flusso di Lavoro per lo Sviluppo Robotico
-----------------------------------------

Il flusso di lavoro seguente riassume il processo di sviluppo per la piattaforma PiDog.

.. image:: img/pidog_development_workflow.png
    :width: 760
    :align: center
    :alt: Flusso di lavoro per lo sviluppo robotico di PiDog: assemblaggio meccanico, installazione del Raspberry Pi, configurazione di Linux e della rete, installazione di software e librerie, calibrazione dei servo e verifica dell'hardware, sviluppo di applicazioni robotiche e di IA.

#. **Assemblaggio meccanico** — Assembla la struttura meccanica e installa i moduli elettronici.
#. **Installazione del Raspberry Pi** — Installa la scheda Raspberry Pi acquistata separatamente.
#. **Configurazione di Linux e della rete** — Installa il sistema operativo e configura la connettività di rete.
#. **Installazione di software e librerie** — Prepara l'ambiente di sviluppo Python e installa le librerie necessarie.
#. **Calibrazione dei servo e verifica dell'hardware** — Calibra i servomotori e verifica le funzionalità dell'hardware.
#. **Sviluppo di applicazioni robotiche e di IA** — Sviluppa programmi robotici, applicazioni di visione artificiale, LLM e agenti AI.

La sequenza esatta di assemblaggio e calibrazione segue il flusso di lavoro effettivo della V1/V2.
