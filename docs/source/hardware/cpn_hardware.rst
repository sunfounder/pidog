.. note::

    こんにちは、SunFounderのRaspberry Pi & Arduino & ESP32愛好家コミュニティへようこそ！Facebook上でRaspberry Pi、Arduino、ESP32についてもっと深く掘り下げ、他の愛好家と交流しましょう。

    **参加する理由は？**

    - **エキスパートサポート**：コミュニティやチームの助けを借りて、販売後の問題や技術的な課題を解決します。
    - **学び＆共有**：ヒントやチュートリアルを交換してスキルを向上させましょう。
    - **独占的なプレビュー**：新製品の発表や先行プレビューに早期アクセスしましょう。
    - **特別割引**：最新製品の独占割引をお楽しみください。
    - **祭りのプロモーションとギフト**：ギフトや祝日のプロモーションに参加しましょう。

    👉 私たちと一緒に探索し、創造する準備はできていますか？[|link_sf_facebook|]をクリックして今すぐ参加しましょう！

ハードウェア構成と技術仕様
====================================================

コードを書いているとき、各モジュールの動作方法や各ピンの役割を知る必要があるかもしれません。この章では、各モジュールの機能、技術的なパラメーター、動作原理について説明します。

PiDogは **SF006PRO** デジタルサーボを使用しています。サーボの説明とパラメータについては :ref:`cpn_sf006pro_servo` を、メーカーの完全な仕様書については :download:`SF006PROサーボ データシート <files/sf006pro-datasheet.pdf>` をご参照ください。

.. toctree::
    :maxdepth: 1

    cpn_robot_hat
    ../_shared/component/cpn_servo_sf006pro
    ../_shared/component/cpn_camera_module
    cpn_sound_direction
    cpn_6dof_imu
    cpn_dual_touch
    cpn_rgb_board
    ../_shared/component/cpn_ultrasonic_module