.. note::

    Hallo und willkommen in der SunFounder Raspberry Pi & Arduino & ESP32 Enthusiasten-Gemeinschaft auf Facebook! Tauchen Sie tiefer ein in die Welt von Raspberry Pi, Arduino und ESP32 mit anderen Enthusiasten.

    **Warum beitreten?**

    - **Expertenunterstützung**: Lösen Sie Nachverkaufsprobleme und technische Herausforderungen mit Hilfe unserer Gemeinschaft und unseres Teams.
    - **Lernen & Teilen**: Tauschen Sie Tipps und Anleitungen aus, um Ihre Fähigkeiten zu verbessern.
    - **Exklusive Vorschauen**: Erhalten Sie frühzeitigen Zugang zu neuen Produktankündigungen und exklusiven Einblicken.
    - **Spezialrabatte**: Genießen Sie exklusive Rabatte auf unsere neuesten Produkte.
    - **Festliche Aktionen und Gewinnspiele**: Nehmen Sie an Gewinnspielen und Feiertagsaktionen teil.

    👉 Sind Sie bereit, mit uns zu erkunden und zu erschaffen? Klicken Sie auf [|link_sf_facebook|] und treten Sie heute bei!

KI-Integration & intelligente Robotikentwicklung
========================================================

Gehe über Bewegung und Sicht hinaus, indem du **Sprache** und **KI** hinzufügst.  
Hier wirst du Text-zu-Sprache (TTS), Sprache-zu-Text (STT) und große Sprachmodelle (LLMs) erkunden, um deinem PiDog Spracheingabe, Sprachausgabe und LLM-basierte Interaktion hinzuzufügen.

KI-Entwicklungsübersicht
------------------------

Dieses Kapitel stellt die Integration von Technologien der künstlichen Intelligenz in eine programmierbare Robotikplattform vor. Die Projekte zeigen, wie Nutzer große Sprachmodelle, Computer Vision, Spracherkennung, Sprachsynthese, Sensoreingaben und robotische Bewegungssteuerung durch Python-Programmierung und konfigurierbare Software-Frameworks kombinieren können.

Je nach ausgewähltem Projekt müssen Nutzer möglicherweise zusätzliche Softwarepakete installieren, lokale KI-Modelle konfigurieren, sich bei Drittanbietern von KI-Diensten registrieren, API-Anmeldedaten beschaffen und Netzwerkverbindungen einrichten.

Die dokumentierten generativen KI-Anwendungen laufen auf einem separat erworbenen Raspberry Pi und kommunizieren, sofern zutreffend, mit externen KI-Diensten.

Diese Projekte sind für KI-Entwicklung, Robotik-Engineering, technische Bildung und Experimente durch Nutzer ab 16 Jahren gedacht.

PiDog KI-Robotik-Systemarchitektur
----------------------------------

.. image:: ../img/pidog_ai_architecture.png
    :width: 820
    :align: center
    :alt: PiDog KI-Robotik-Systemarchitektur

.. note::

    Konzeptionelles technisches Architekturdiagramm. Der genaue Datenfluss und die Modulverbindungen unterliegen der Bestätigung durch das F&E-Team auf Basis der tatsächlichen Softwareimplementierung.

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