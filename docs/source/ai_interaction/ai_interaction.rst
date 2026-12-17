
AI 集成与智能机器人开发
========================================================

在运动与视觉之外，通过加入 **语音** 和 **\ 人工智能**，让 PiDog 更进一步。
你将在这里体验文本转语音（TTS）、语音转文本（STT）以及大语言模型（LLMs），为你的 PiDog 加入语音输入、语音输出和基于 LLM 的交互能力。

AI 开发概述
-----------------------

本章介绍如何将人工智能技术集成到可编程机器人平台中。这些项目演示了如何通过 Python 编程和可配置的软件框架，将大语言模型、计算机视觉、语音识别、语音合成、传感器输入和机器人运动控制结合起来。

根据所选项目，用户可能需要安装额外的软件包、配置本地 AI 模型、在第三方 AI 服务提供商处注册、获取 API 凭据并建立网络连接。

本文档所述的生成式 AI 应用运行在需另行购买的 Raspberry Pi 上，并在适用时与外部 AI 服务通信。

这些项目面向 16 岁及以上用户的 AI 开发、机器人工程、技术教育和实验。

PiDog AI 机器人系统架构
-------------------------------------

.. image:: ../img/pidog_ai_architecture.png
    :width: 820
    :align: center
    :alt: PiDog AI 机器人系统架构

.. note::

    概念性技术架构图。确切的数据流和模块连接关系以研发团队根据实际软件实现确认的结果为准。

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
