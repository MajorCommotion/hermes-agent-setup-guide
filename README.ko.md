     1|# Umbrel용 Hermes Agent 설치 가이드
     2|
     3|**Languages:** [English](README.md) | [한국어 (Korean)](README.ko.md)
     4|
     5|---
     6|
     7|> **번역 상태:** English README.md 기준 (2026-04-28)  
     8|> **Translation Status:** Based on English README.md (2026-04-28)
     9|
    10|**Umbrel에서 Hermes Agent 설치 및 구성을 위한 완벽한 가이드**
    11|
    12|[![License: CC BY-SA 4.0](https://img.shields.io/badge/License-CC%20BY--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-sa/4.0/)
    13|[![Hermes Agent](https://img.shields.io/badge/Hermes-v0.9.0-blue.svg)](https://github.com/NousResearch/hermes-agent)
    14|[![Platform: Umbrel](https://img.shields.io/badge/Platform-Umbrel-orange.svg)](https://getumbrel.com)
    15|
    16|## 📖 개요
    17|
    18|이 가이드는 Umbrel에서 **Hermes Agent**를 설치하고 구성하기 위한 **단계별 지침**을 제공합니다. 실제 배포 중 발견된 **일반적인 문제에 대한 솔루션**을 포함하며, **1시간 이내에** 실행할 수 있도록 돕습니다.
    19|
    20|### Hermes Agent란?
    21|
    22|**Hermes Agent**는 **Nous Research**에서 개발한 오픈 소스 자율 AI 에이전트입니다. 다음 기능을 제공합니다:
    23|
    24|- **27개 이상의 도구 카테고리**: 코드 실행, 파일 작업, 웹 브라우징, 자동화, 스마트 홈 제어
    25|- **75개 이상의 스킬**: 사전 구축된 기능 (GitHub 통합, 데이터 과학, 창작 작업 등)
    26|- **영구 메모리**: 세션 간 컨텍스트 기억
    27|- **다중 제공자 지원**: Anthropic, OpenAI, Google, Ollama (로컬) 등
    28|- **터미널 및 웹 UI**: 유연한 상호작용 모드
    29|- **Cron 자동화**: 반복 작업 스케줄링
    30|- **서브에이전트 생성**: 병렬 작업 실행
    31|
    32|---
    33|
    34|## 🎯 대상 독자
    35|
    36|- **Umbrel 사용자**: 로컬에서 AI 코딩 에이전트를 실행하려는 사용자
    37|- **셀프 호스팅 사용자**: GitHub Copilot/Cursor의 대안을 찾는 사용자
    38|- **개인정보 보호에 민감한 개발자**: 클라우드 AI 서비스를 신뢰하지 않는 사용자
    39|- **비트코인/라이트닝 운영자**: AI 자동화를 노드 관리와 통합하려는 사용자
    40|
    41|---
    42|
    43|## 📚 목차
    44|
    45|_[번역 진행 중 - Translation in progress]_
    46|
    47|이 문서는 Hermes Agent를 통해 번역되며, 현재 번역 작업이 진행 중입니다.
    48|
    49|---
    50|
    51|## 📄 라이선스
    52|
    53|이 가이드는 [Creative Commons Attribution-ShareAlike 4.0 International License (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/)에 따라 라이선스가 부여됩니다.
    54|
    55|**요약:**
    56|- ✅ 자유롭게 공유하고 수정 가능
    57|- ✅ 상업적 사용 가능
    58|- ⚠️ 출처를 명시해야 함
    59|- ⚠️ 동일한 라이선스로 배포해야 함
    60|
    61|---
    62|
    63|## 🙏 기여
    64|
    65|개선 사항이나 오류를 발견하셨나요? 이슈를 열거나 풀 리퀘스트를 제출해 주세요!
    66|
    67|**GitHub:** [MajorCommotion/hermes-agent-setup-guide](https://github.com/MajorCommotion/hermes-agent-setup-guide)
    68|
    69|---
    70|
    71|**만든 이:** [MajorCommotion](https://github.com/MajorCommotion)  
    72|**번역:** Hermes Agent (AI 번역) + 인간 검토  
    73|**마지막 업데이트:** 2026-04-28
    74|