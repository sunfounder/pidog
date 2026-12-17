.. note::

    Hello, welcome to the SunFounder Raspberry Pi & Arduino & ESP32 Enthusiasts Community on Facebook! Dive deeper into Raspberry Pi, Arduino, and ESP32 with fellow enthusiasts.
.. note::

    こんにちは、SunFounderのRaspberry Pi & Arduino & ESP32愛好家コミュニティへようこそ！Facebook上でRaspberry Pi、Arduino、ESP32についてもっと深く掘り下げ、他の愛好家と交流しましょう。

    **参加する理由は？**

    - **エキスパートサポート**：コミュニティやチームの助けを借りて、販売後の問題や技術的な課題を解決します。
    - **学び＆共有**：ヒントやチュートリアルを交換してスキルを向上させましょう。
    - **独占的なプレビュー**：新製品の発表や先行プレビューに早期アクセスしましょう。
    - **特別割引**：最新製品の独占割引をお楽しみください。
    - **祭りのプロモーションとギフト**：ギフトや祝日のプロモーションに参加しましょう。

    👉 私たちと一緒に探索し、創造する準備はできていますか？[|link_sf_facebook|]をクリックして今すぐ参加しましょう！

AI統合とインテリジェントロボティクス開発
========================================================

動きと視覚を超えて、 **音声** と **AI** を追加しよう。  
ここでは、テキスト読み上げ（TTS）、音声認識（STT）、大規模言語モデル（LLM）を活用して、PiDogに音声入力、音声出力、LLMベースのインタラクションを追加する方法を学びます。

AI開発の概要
-----------------------

この章では、プログラム可能なロボティクスプラットフォームに人工知能技術を統合する方法を紹介します。各プロジェクトでは、Pythonプログラミングと設定可能なソフトウェアフレームワークを通じて、大規模言語モデル、コンピュータビジョン、音声認識、音声合成、センサー入力、ロボットの動作制御を組み合わせる方法を実演します。

選択したプロジェクトに応じて、追加のソフトウェアパッケージのインストール、ローカルAIモデルの設定、サードパーティAIサービスプロバイダーへの登録、API認証情報の取得、ネットワーク接続の確立が必要になる場合があります。

ここで紹介する生成AIアプリケーションは、別途購入したRaspberry Pi上で動作し、該当する場合は外部AIサービスと通信します。

これらのプロジェクトは、16歳以上のユーザーによるAI開発、ロボティクス工学、技術教育、実験を目的としています。

PiDog AIロボティクスシステムアーキテクチャ
----------------------------------------------

.. image:: ../img/pidog_ai_architecture.png
    :width: 820
    :align: center
    :alt: PiDog AIロボティクスシステムアーキテクチャ

.. note::

    技術アーキテクチャの概念図です。実際のデータフローとモジュールの接続は、実際のソフトウェア実装に基づいてR&Dチームが確認する必要があります。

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