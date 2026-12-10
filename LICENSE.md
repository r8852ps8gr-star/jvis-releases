# JVIS v2 — 사용 조건 · License

Copyright © 2026 Kyungjun Seo. All rights reserved.

JVIS v2(앱 · 엔진 · 화면 · 문서 전부)의 저작권은 Kyungjun Seo 에게 있다. 누구나 무료로 받아 자기 일에 쓸 수 있다. 받는 곳은 https://github.com/r8852ps8gr-star/jvis-releases 이다.

허락 없이 하면 안 되는 것:

- 다른 사람에게 넘기기 · 다른 곳에 올리기 · 다시 배포하기 (다른 사람에게는 받는 곳 주소를 알려 준다)
- 복제해서 다른 제품을 만들거나, 일부를 떼어 다른 곳에 쓰기
- 디컴파일 · 역설계 · 난독화 풀기 · 분석해서 소스를 되살리기
- 사본에 들어 있는 저작권 표시나 받은 사람 표시를 지우거나 바꾸기

허락은 Kyungjun Seo 에게 직접 받는다. 이 조건을 어기면 쓸 권리는 바로 끝난다.

---

JVIS v2 (the app, engine, interface and documents) is the property of Kyungjun Seo. Anyone may download it and use it
for their own work, free of charge, from https://github.com/r8852ps8gr-star/jvis-releases.

Without written permission you may not:

- give, upload or redistribute it to anyone (point them to the download page instead)
- copy it to build another product, or reuse any part of it elsewhere
- decompile, reverse engineer, deobfuscate or otherwise analyse it to recover its source
- remove or change the copyright mark, or a recipient mark if a copy has one

Ask Kyungjun Seo for permission. Breaking these terms ends your right to use JVIS v2 immediately.

## 같이 들어 있는 다른 사람의 것 · Third-party components

위 조건은 JVIS 가 만든 것에 대한 것이다. 아래는 각자의 조건을 따른다.

- **PMJV 의 목소리 — Supertonic 3** (© Supertone Inc., BigScience OpenRAIL-M). 앱 안 `voice/` 폴더에 모델 · 목소리 열 개 · 라이선스 전문(`LICENSE`) · 안내(`NOTICE.md`)가 그대로 들어 있다. 이 목소리로 만든 소리는 기계가 만든 것이다. 이 목소리를 `voice/LICENSE` 의 Attachment A 가 금지한 용도(불법, 남을 해치는 거짓 정보, 동의 없는 흉내, 차별, 의료 조언, 사법 · 법 집행 용도 등)로 쓰지 않는다. Supertone 은 JVIS 를 보증하거나 후원하지 않는다.
- **목소리 가리기 — RawNet3** (© 2021 Jee-weon Jung, **MIT**, VoxCeleb 로 학습). 앱 안 `voice/speaker/rawnet3.onnx` — 남이 바꿔 둔 파일을 받지 않고, 저장소의 소스(`tools/speaker`)와 학습된 값으로 직접 만들었다(`tools/build_speaker.sh`). 「내 목소리만 듣기」에서 목소리를 숫자로 바꾸는 데만 쓴다. 출처와 라이선스 전문은 `voice/NOTICE.md`. · The speaker model **RawNet3** (© 2021 Jee-weon Jung, MIT, trained on VoxCeleb) ships as `voice/speaker/rawnet3.onnx`, built by JVIS from the source and the published weights.
- **ONNX Runtime** (© Microsoft Corporation, MIT) — 목소리 모델을 돌린다.

PMJV's voice is **Supertonic 3** (© Supertone Inc., BigScience OpenRAIL-M). The model, its ten voices, the full license (`LICENSE`) and a notice
(`NOTICE.md`) are inside the app's `voice/` folder, unmodified. Speech made with it is machine generated. You may not use this voice for the
uses Attachment A of `voice/LICENSE` prohibits. Supertone does not endorse or sponsor JVIS. The model runs on **ONNX Runtime**
(© Microsoft Corporation, MIT).
