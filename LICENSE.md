# Ohrae — 사용 조건 · License

Copyright © 2026 Kyungjun Seo. All rights reserved.

Ohrae(앱 · 엔진 · 화면 · 문서 전부)의 저작권은 Kyungjun Seo 에게 있다. 누구나 무료로 받아 자기 일에 쓸 수 있다. 받는 곳은 https://github.com/r8852ps8gr-star/jvis-releases 이다.

허락 없이 하면 안 되는 것:

- 다른 사람에게 넘기기 · 다른 곳에 올리기 · 다시 배포하기 (다른 사람에게는 받는 곳 주소를 알려 준다)
- 복제해서 다른 제품을 만들거나, 일부를 떼어 다른 곳에 쓰기
- 디컴파일 · 역설계 · 난독화 풀기 · 분석해서 소스를 되살리기
- 사본에 들어 있는 저작권 표시나 받은 사람 표시를 지우거나 바꾸기

허락은 Kyungjun Seo 에게 직접 받는다. 이 조건을 어기면 쓸 권리는 바로 끝난다.

---

Ohrae (the app, engine, interface and documents) is the property of Kyungjun Seo. Anyone may download it and use it
for their own work, free of charge, from https://github.com/r8852ps8gr-star/jvis-releases.

Without written permission you may not:

- give, upload or redistribute it to anyone (point them to the download page instead)
- copy it to build another product, or reuse any part of it elsewhere
- decompile, reverse engineer, deobfuscate or otherwise analyse it to recover its source
- remove or change the copyright mark, or a recipient mark if a copy has one

Ask Kyungjun Seo for permission. Breaking these terms ends your right to use Ohrae immediately.

## 같이 들어 있는 다른 사람의 것 · Third-party components

위 조건은 Ohrae 가 만든 것에 대한 것이다. 아래는 각자의 조건을 따른다.

- **말 끝 가리기 — Smart Turn v3.2** (© 2024–2025 Daily, **BSD 2-Clause**). 앱 안 `voice/turn/smart-turn.onnx` — 만든 쪽이 올린 파일을 판과 sha256 을 고정해 받아 그대로 넣었다(`tools/fetch_voice.sh`). 음성 모드에서 말이 끝났는지를 소리로 가리는 데만 쓴다. 라이선스 전문은 `voice/turn/LICENSE`. · The end-of-turn model **Smart Turn v3.2** (© 2024–2025 Daily, BSD 2-Clause) ships unmodified as `voice/turn/smart-turn.onnx`.
- **ONNX Runtime** (© Microsoft Corporation, MIT) — 말 끝 가리는 모델을 돌린다. 사용 통계 코드 없이 직접 빌드한 것이다(`tools/build_ort.sh`). · Runs the end-of-turn model; our own build without the usage-reporting code.

JVIS 라는 이름으로 나온 릴리스(2.0.261217-2350 까지)의 Mac 앱에는 Supertonic 3(© Supertone Inc., BigScience OpenRAIL-M)와 RawNet3(© 2021 Jee-weon Jung, MIT)도 들어 있다. 그 앱의 `voice/` 폴더에 있는 라이선스와 안내가 그대로 적용된다.
· The Mac app of the releases named JVIS (up to 2.0.261217-2350) also contains Supertonic 3 (© Supertone Inc., BigScience OpenRAIL-M) and RawNet3
(© 2021 Jee-weon Jung, MIT). The licenses and notice in that app's `voice/` folder apply to them.
