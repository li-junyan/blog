---
title: "开源TTS"
date: 2023-01-17
tags: ["tts", "模型"]
---

# zhtts

## 安装

> pip3 install zhtts

## 使用

```python
import zhtts
text = "这是一个开源的端到端中文语音合成系统"
tts = zhtts.TTS() # use fastspeech2 by default
tts.text2wav(text, "demo.mp3") # 保存到本地
tts.frontend(text)
tts.synthesis(text)
```

# PaddleSpeech

PaddleSpeech 是由百度开发的一个开源的语音技术工具集，基于 PaddlePaddle 深度学习框架。它旨在提供一套完整的、易于使用的语音处理模块，支持语音识别、语音合成、声音分类和其他语音相关任务。

## 安装

github：https://github.com/PaddlePaddle/PaddleSpeech.git

## 使用

```bash
paddlespeech tts --input "这是一个开源的端到端中文语音合成系统" --output paddlespeech.mp3
```