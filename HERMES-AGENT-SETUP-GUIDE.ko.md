# 엄브렐 (Umbrel)을 위한 헤르메스 에이전트 (Hermes Agent) 설정 가이드

> **번역 상태:** 한국어 번역 (2026-04-28) | **원본:** HERMES-AGENT-SETUP-GUIDE.md

**엄브렐 (Umbrel)에서 헤르메스 에이전트 (Hermes Agent)를 위한 완전한 설치 및 구성 가이드**

**버전:** 1.0.0
**최종 업데이트:** 2026-04-21
**대상 플랫폼:** 엄브렐 (Umbrel) (Home/Pro)
**헤르메스 버전:** v0.9.0 (2026.4.13+)
**난이도:** 중급
**소요 시간:** 30-60분

---

## 목차

1. [소개](#introduction)
2. [헤르메스 에이전트 (Hermes Agent)란?](#what-is-hermes-agent)
3. [필수 조건](#prerequisites)
4. [설치](#installation)
5. [초기 구성](#initial-configuration)
6. [모델 구성](#model-configuration)
7. [파일 권한 수정](#file-permission-fix)
8. [검증](#verification)
9. [문제 해결](#troubleshooting)
10. [비용 추정](#cost-estimates)
11. [다음 단계](#next-steps)
12. [보안 고려 사항](#security-considerations)
13. [FAQ](#faq)

---

## 소개

이 가이드는 엄브렐 (Umbrel)에서 헤르메스 에이전트 (Hermes Agent)를 설치하고 구성하기 위한 단계별 지침을 제공합니다. 실제 배포 중 발견된 일반적인 문제에 대한 해결책을 포함하며, 한 시간 이내에 시작할 수 있도록 안내합니다.

**이 가이드를 통해 달성할 수 있는 것:**
- ✅ 엄브렐 (Umbrel) 앱 스토어에서 헤르메스 에이전트 (Hermes Agent) 설치
- ✅ AI 모델 제공자 구성 (Anthropic, OpenRouter, Ollama 등)
- ✅ 일반적인 파일 권한 문제 수정
- ✅ 설치 성공 검증
- ✅ 비용 영향 이해

**이 가이드의 대상:**
- AI 코딩 에이전트를 로컬에서 실행하고자 하는 엄브렐 (Umbrel) 사용자
- 깃허브 (GitHub) Copilot/Cursor의 대안을 찾는 셀프 호스팅 사용자
- AI 지원을 원하는 Bitcoin/Lightning 인프라 기반 개발자
- 개인정보 보호 중심의 AI 도구를 원하는 모든 사람

---

## 헤르메스 에이전트 (Hermes Agent)란?

**헤르메스 에이전트 (Hermes Agent)** 는 Nous Research에서 개발한 오픈 소스 자율 AI 에이전트입니다. 다음을 제공합니다:

- **27개 이상의 도구 카테고리:** 코드 실행, 파일 작업, 웹 브라우징, 자동화, 스마트 홈 제어 등
- **75개 이상의 스킬:** 일반적인 작업을 위한 사전 구축된 기능 (깃허브 (GitHub) 통합, 데이터 과학, 창작 작업 등)
- **지속적인 메모리:** 세션 간 컨텍스트 기억
- **멀티 제공자 지원:** Anthropic, OpenAI, Google, Ollama를 통한 로컬 모델 등과 함께 작동
- **터미널 및 Web UI:** 유연한 상호작용 모드
- **Cron 자동화:** 반복 작업 예약
- **서브에이전트 스폰:** 병렬 작업 실행

**주요 차별점:**
- **개인정보 보호 우선:** 사용자의 하드웨어에서 실행되며, 로컬 모델 사용 시 데이터가 네트워크를 벗어나지 않음
- **높은 확장성:** 사용자 정의 기능을 위한 스킬 시스템
- **비용 제어:** 고비용 클라우드 모델 또는 무료 로컬 모델 중 선택 가능
- **셀프 호스팅:** AI 어시스턴트에 대한 완전한 제어

---

## 필수 조건

### 필수

1. **엄브렐 (Umbrel) 기기**
   - 엄브렐 (Umbrel) Home 또는 엄브렐 (Umbrel) Pro
   - 최소 8 GB RAM (16 GB 권장)
   - 10 GB 이상의 여유 저장 공간

2. **SSH 접근**
   - 엄브렐 (Umbrel) 기기에서 SSH 활성화
   - SSH 클라이언트 (Mac/Linux의 경우 터미널, Windows의 경우 PuTTY)

3. **AI 제공자 계정** (하나 선택)
   - **Anthropic API 키** (품질 면에서 권장)
     - 가입: https://console.anthropic.com
     - $5 이상의 크레딧 잔액 권장
     - 비용: 토큰 백만 개당 약 $3-15
   - **또는 OpenRouter 계정** (100개 이상의 모델)
     - 가입: https://openrouter.ai
     - 사용량에 따른 요금제
   - **또는 Ollama** (로컬, 무료)
     - 먼저 엄브렐 (Umbrel) 앱 스토어에서 Ollama 설치
     - 모델 다운로드 (llama3.2, qwen2.5 등)
     - 비용: $0 (로컬 리소스 사용)

4. **네트워크 접근**
   - 엄브렐 (Umbrel) 웹 UI 접근 가능 여부
   - 안정적인 인터넷 연결 (클라우드 모델 제공자용)

### 선택 사항이지만 권장

- **오픈클로 (OpenClaw) 설치** (멀티 에이전트 워크플로용)
- **기본 명령줄 지식**
- **AI 모델 가격 이해**

---

## 설치

### 1단계: 엄브렐 (Umbrel) 앱 스토어에서 설치

1. 엄브렐 (Umbrel) 대시보드 열기 (예: `http://umbrel.local`)
2. **앱 스토어** 로 이동
3. **"Hermes Agent"** 검색
4. **설치** 클릭
5. 설치 완료까지 2-5분 대기

**예상 결과:**
- 헤르메스 에이전트 (Hermes Agent)가 설치된 앱 목록에 표시됨
- 상태가 "Running"으로 표시됨
- 접근 버튼이 나타남

### 2단계: 설치 확인

헤르메스 (Hermes) 컨테이너가 실행 중인지 확인:

```bash
# SSH to your Umbrel device
ssh umbrel@umbrel.local
# (or umbrel.local, or your Umbrel IP address)

# Check running containers
sudo docker ps | grep hermes
```

**예상 출력:**
```
523d4a8e0f9b   ghcr.io/getumbrel/hermes-agent-umbrel:v2026.4.13   ...   hermes-agent_web_1
59af6d2c96da   getumbrel/app-proxy:1.0.0                          ...   hermes-agent_app_proxy_1
4ee967fe1220   nousresearch/hermes-agent:latest                   ...   hermes-agent_gateway_1
```

✅ **체크포인트:** 헤르메스 (Hermes) 관련 컨테이너 3개가 실행 중이어야 합니다.

---

## 초기 구성

### 3단계: 헤르메스 (Hermes) 웹 UI 접근

1. 엄브렐 (Umbrel) 대시보드에서 헤르메스 에이전트 (Hermes Agent)의 **Open** 클릭
2. `http://umbrel.local:18790` (또는 기기의 호스트명)으로 리디렉션됨
3. 헤르메스 (Hermes) ASCII 아트 로고와 터미널 인터페이스가 표시되어야 함

**다음 메시지가 표시되는 경우:** "No user allowlists configured. All unauthorized users will be denied."

**수정:** 열린 접근 활성화 (로컬 엄브렐 (Umbrel) 배포에서 안전):

```bash
# SSH to Umbrel
ssh umbrel@umbrel.local

# Access Hermes container as correct user
sudo docker exec -u 10000:10000 -it hermes-agent_gateway_1 /bin/sh

# Activate Python environment
. .venv/bin/activate

# Add access control setting
echo 'GATEWAY_ALLOW_ALL_USERS=true' >> /opt/data/.env

# Exit container
exit

# Restart Hermes
sudo docker restart hermes-agent_gateway_1

# Wait 10 seconds
sleep 10
```

**헤르메스 (Hermes) 웹 UI를 새로 고침하세요.** 경고가 사라져야 합니다.

---

## 모델 구성

### 4단계: AI 제공자 선택

헤르메스 (Hermes)는 여러 제공자를 지원합니다. 우선순위에 따라 선택하세요:

| 제공자 | 비용 | 품질 | 개인정보 보호 | 설정 난이도 |
|----------|------|---------|---------|------------------|
| **Anthropic** | $$$ | 우수 | 낮음 | 쉬움 |
| **OpenRouter** | $-$$$ | 다양 | 낮음 | 쉬움 |
| **Ollama (로컬)** | 무료 | 양호 | 높음 | 보통 |
| **OpenAI** | $$$ | 우수 | 낮음 | 쉬움 |
| **Google Gemini** | $-$$ | 양호 | 낮음 | 쉬움 |

**초보자를 위한 권장 사항:** 품질을 위해 Anthropic (Claude)으로 시작한 다음, 익숙해지면 비용 절감을 위해 Ollama로 전환하세요.

---

### 5A단계: Anthropic (Claude) 구성 - 권장

**API 키 획득:**

1. 접속: https://console.anthropic.com/settings/keys
2. **"Create Key"** 클릭
3. 이름 지정: `Hermes-Umbrel`
4. 키 복사 (`***...`로 시작)

**헤르메스 (Hermes)에 API 키 추가:**

```bash
# SSH to Umbrel
ssh umbrel@umbrel.local

# Access container as correct user (IMPORTANT!)
sudo docker exec -u 10000:10000 -it hermes-agent_gateway_1 /bin/sh

# Activate Python environment
. .venv/bin/activate

# Add API key to .env file
echo 'ANTHROPIC_API_KEY=*** >> /opt/data/.env

# Verify it was added
tail -2 /opt/data/.env

# Exit container
exit

# Restart Hermes
sudo docker restart hermes-agent_gateway_1
sleep 10
```

**모델 구성:**

```bash
# Access container as correct user
sudo docker exec -u 10000:10000 -it hermes-agent_gateway_1 /bin/sh

# Activate environment
. .venv/bin/activate

# Run model setup
./hermes setup model
```

**프롬프트를 따르세요:**

1. **제공자 선택:** 아래 화살표로 `Anthropic` 으로 이동, ENTER 누르기
2. **자격 증명:** `1` 선택 (기존 자격 증명 사용)
3. **모델 선택:** 아래 화살표로 `claude-sonnet-4-6` 으로 이동, ENTER 누르기
4. **대체 자격 증명:** `N` 입력, ENTER 누르기
5. **비전 백엔드:** ENTER 누르기 (현재 건너뛰기)
6. **TTS 제공자:** ENTER 누르기 (Edge TTS 기본값 유지)

**예상 출력:**
```
✓ Model & Provider configuration complete!
```

```bash
# Exit container
exit

# Restart Hermes
sudo docker restart hermes-agent_gateway_1
sleep 10
```

---

### 5B단계: Ollama (로컬) 구성 - 무료 대안

**필수 조건:**

1. 엄브렐 (Umbrel) 앱 스토어에서 Ollama 설치
2. Ollama 웹 UI 또는 CLI를 통해 모델 다운로드:

```bash
# Example: Download llama3.2 (3GB)
docker exec -it ollama_server_1 ollama pull llama3.2

# Or download qwen2.5 (4.7GB)
docker exec -it ollama_server_1 ollama pull qwen2.5
```

**Ollama를 사용하도록 헤르메스 (Hermes) 구성:**

```bash
# Access container as correct user
sudo docker exec -u 10000:10000 -it hermes-agent_gateway_1 /bin/sh

# Activate environment
. .venv/bin/activate

# Run model setup
./hermes setup model
```

**프롬프트를 따르세요:**

1. **제공자 선택:** 아래 화살표로 `Ollama` 로 이동, ENTER 누르기
2. **Ollama URL:** ENTER 누르기 (`http://ollama:11434` 자동 감지)
3. **모델 선택:** `llama3.2` 또는 `qwen2.5` 선택, ENTER 누르기
4. **Vision/TTS:** ENTER 누르기로 둘 다 건너뛰기

```bash
# Exit
exit

# Restart
sudo docker restart hermes-agent_gateway_1
```

**Ollama의 장점:**
- ✅ 완전 무료
- ✅ API 키 불필요
- ✅ 개인정보 보호 (데이터가 기기를 벗어나지 않음)
- ✅ 사용 제한 없음

**Ollama의 단점:**
- ❌ Claude/GPT-4보다 낮은 품질
- ❌ 느린 추론 (대부분의 엄브렐 (Umbrel) 기기에서 CPU 기반)
- ❌ 모델당 4-8 GB RAM 필요

---

## 파일 권한 수정

### 6단계: 소유권 문제 수정 (중요!)

**이 문제가 중요한 이유:** 헤르메스 (Hermes)는 사용자 ID 10000으로 실행되지만, 일부 구성 파일이 루트 소유권으로 생성되어 "Permission denied" 오류가 발생할 수 있습니다.

**증상:**
- 반복 경고: `Failed to load config: [Errno 13] Permission denied: /opt/data/config.yaml`
- 재시작 후 모델 구성이 유지되지 않음
- 헤르메스 (Hermes) UI에서 모델이 "unknown"으로 표시됨

**해결책:**

```bash
# SSH to Umbrel
ssh umbrel@umbrel.local

# Fix ownership of ALL Hermes data files
sudo docker exec hermes-agent_gateway_1 chown -R 10000:10000 /opt/data/

# Verify fix
sudo docker exec hermes-agent_gateway_1 ls -la /opt/data/ | head -10

# Restart Hermes
sudo docker restart hermes-agent_gateway_1
```

**`ls` 명령의 예상 출력:**
```
drwx------ 17 10000 10000   33 Apr 21 14:16 .
drwxr-xr-x  1 root  root     3 Apr 15 07:11 ..
-rw-------  1 10000 10000 18384 Apr 21 13:49 .env
-rw-r--r--  1 10000 10000   483 Apr 21 13:41 .hermes_history
...
```

✅ **모든 파일에 `10000 10000` 소유권이 표시되어야 합니다.**

---

## 검증

### 7단계: 헤르메스 (Hermes) 테스트

1. 헤르메스 (Hermes) 웹 UI 열기: `http://umbrel.local:18790/terminal`
2. 테스트 메시지 입력: `Hello! What's your name?`
3. ENTER 누르기

**예상 응답:**
```
─ ⚕ Hermes ─────────────────────────────────────────

Hey there! I'm Hermes, an AI assistant. How can I help you today?

────────────────────────────────────────────────────
⚕ claude-sonnet-4-6 │ 2.3K/1M │ [░░░░░░░░░░] 0% │ 8s
```

✅ **성공 지표:**
- 5-15초 이내에 응답이 나타남
- 하단에 모델 이름이 올바르게 표시됨
- 오류 메시지 없음
- 토큰 사용량 표시됨

### 8단계: 주요 기능 테스트

헤르메스 (Hermes)가 완전히 작동하는지 확인하기 위해 다음 명령을 시도해 보세요:

**파일 작업:**
```
What files are in my current directory?
```

**코드 실행:**
```
Create a Python script that prints "Hello from Hermes!"
```

**웹 검색 (활성화된 경우):**
```
What's the latest Bitcoin price?
```

**도구 목록:**
```
/help
```

---

## 문제 해결

### 일반적인 문제 및 해결책

#### 문제 1: HTTP 401 - "invalid x-api-key"

**증상:**
- 오류: `AuthenticationError [HTTP 401]`
- 메시지: "invalid x-api-key"

**원인:**
- 잘못된 API 키 형식
- `.env`에 키가 제대로 추가되지 않음
- 키에 후행 공백 포함

**해결책:**

```bash
# Check current API key
sudo docker exec hermes-agent_gateway_1 cat /opt/data/.env | grep ANTHROPIC_API_KEY

# If incorrect, fix it:
sudo docker exec -u 10000:10000 -it hermes-agent_gateway_1 /bin/sh
. .venv/bin/activate

# Remove old key and add correct one
sed -i '/^ANTHROPIC_API_KEY=*** /opt/data/.env
echo 'ANTHROPIC_API_KEY=*** >> /opt/data/.env

exit
sudo docker restart hermes-agent_gateway_1
```

---

#### 문제 2: HTTP 404 - "model not found"

**증상:**
- 오류: `NotFoundError [HTTP 404]`
- 메시지: "model: claude-3-haiku-20240307"

**원인:**
- 모델 이름이 존재하지 않음
- API 키가 해당 모델에 접근 권한이 없음

**해결책:**

**유효한 Anthropic 모델 (2026-04-21 기준):**
- `claude-opus-4-6` (가장 강력)
- `claude-sonnet-4-6` (균형 잡힌, 권장)
- `claude-haiku-4-5-20251001` (빠르고 저렴)

**유효한 모델로 재구성:**

```bash
sudo docker exec -u 10000:10000 -it hermes-agent_gateway_1 /bin/sh
. .venv/bin/activate

# Remove broken config
rm /opt/data/config.yaml

# Run setup again
./hermes setup model
# Select valid model from list

exit
sudo docker restart hermes-agent_gateway_1
```

---

#### 문제 3: 권한 거부 오류

**증상:**
- 경고: `Failed to load config: [Errno 13] Permission denied`
- 모든 상호작용마다 반복됨

**원인:**
- 잘못된 소유권으로 생성된 구성 파일 (UID 10000 대신 루트)

**해결책:**

```bash
# Fix all file permissions
sudo docker exec hermes-agent_gateway_1 chown -R 10000:10000 /opt/data/

# Remove broken config
sudo docker exec -u 10000:10000 hermes-agent_gateway_1 rm /opt/data/config.yaml

# Recreate as correct user
sudo docker exec -u 10000:10000 -it hermes-agent_gateway_1 /bin/sh
. .venv/bin/activate
./hermes setup model
# Complete setup prompts
exit

sudo docker restart hermes-agent_gateway_1
```

---

#### 문제 4: "No user allowlists configured"

**증상:**
- 경고: "All unauthorized users will be denied"
- 메시지 전송 불가

**해결책:**

```bash
sudo docker exec -u 10000:10000 -it hermes-agent_gateway_1 /bin/sh
. .venv/bin/activate
echo 'GATEWAY_ALLOW_ALL_USERS=true' >> /opt/data/.env
exit
sudo docker restart hermes-agent_gateway_1
```

---

#### 문제 5: 컨테이너가 시작되지 않음

**로그 확인:**

```bash
sudo docker logs hermes-agent_gateway_1 --tail 50
```

**일반적인 수정:**

```bash
# Restart all Hermes containers
sudo docker restart hermes-agent_gateway_1 hermes-agent_web_1 hermes-agent_app_proxy_1

# If still broken, reinstall from Umbrel App Store
```

---

#### 문제 6: Ollama 사용 시 느린 응답

**원인:**
- CPU 전용 추론 (GPU 없음)
- 사용 가능한 RAM에 비해 너무 큰 모델
- 다른 앱이 리소스를 소비 중

**해결책:**

1. **더 작은 모델 사용:**
   - `llama3.2:8b` 대신 `llama3.2:1b` 시도
   - `qwen2.5:7b` 대신 `qwen2.5:3b` 시도

2. **다른 엄브렐 (Umbrel) 앱 닫기**로 RAM 확보

3. **클라우드 제공자로 전환** (Anthropic/OpenRouter)으로 빠른 응답

---

## 비용 추정

### Anthropic (Claude) 가격

| 모델 | 입력 비용 | 출력 비용 | 사용 사례 | 예상 월 비용 |
|-------|-----------|-------------|----------|-------------------|
| **Claude Opus 4.6** | $15/MTok | $75/MTok | 복잡한 추론 | $50-100 |
| **Claude Sonnet 4.6** | $3/MTok | $15/MTok | 균형 잡힌 (권장) | $10-30 |
| **Claude Haiku 4.5** | $1/MTok | $5/MTok | 빠르고 저렴한 작업 | $3-10 |

**일반적인 사용량:**
- **가벼운 사용** (하루 10-20회 상호작용): $3-10/월
- **보통 사용** (하루 50-100회 상호작용): $10-30/월
- **많은 사용** (하루 200회 이상 상호작용): $30-100/월

**비용 절감 팁:**
- 단순 작업에는 Haiku 사용
- 복잡한 작업에는 Sonnet 사용
- 실험을 위해 Ollama로 전환

---

### OpenRouter 가격

**모델에 따라 다름:**
- **무료 티어 모델:** $0 (Llama 3.2 3B, Mistral 7B)
- **중간 티어:** 토큰 백만 개당 $0.10-1.00 (Gemini, Claude Haiku)
- **프리미엄:** 토큰 백만 개당 $3-15 (Claude Sonnet, GPT-4)

**장점:** 하나의 계정으로 100개 이상의 모델에 접근하며, 사용한 만큼만 지불.

---

### Ollama (로컬) - 무료

**비용:** $0

**트레이드오프:**
- 느린 추론 (CPU 기반)
- Claude/GPT-4보다 낮은 품질의 응답
- 모델당 약 4-8 GB RAM 사용
- 모델 다운로드 필요 (3-7 GB 디스크 공간)

**최적 사용 케이스:**
- 실험
- 개인정보 보호가 필요한 작업
- 비용을 의식하는 사용자
- 오프라인 작업

---

## 다음 단계

### 헤르메스 (Hermes) 기능 탐색

**다음 명령을 시도해 보세요:**

1. **코드 생성:**
   ```
   Write a Python function to calculate Fibonacci numbers
   ```

2. **파일 작업:**
   ```
   Create a README.md file for a Bitcoin wallet project
   ```

3. **웹 리서치:**
   ```
   Find the latest Umbrel app releases
   ```

4. **작업 계획:**
   ```
   Break down the task: "Deploy a Node.js app on Umbrel"
   ```

5. **Cron 자동화:**
   ```
   /help cronjob
   ```

---

### 메시징 플랫폼 구성

헤르메스 (Hermes)를 디스코드 (Discord), 텔레그램 (Telegram) 또는 Slack에 연결:

```bash
sudo docker exec -u 10000:10000 -it hermes-agent_gateway_1 /bin/sh
. .venv/bin/activate

# Run full setup wizard
./hermes setup

# Follow prompts to add messaging platforms
```

**지원 플랫폼:**
- 디스코드 (Discord)
- 텔레그램 (Telegram)
- Slack
- 매트릭스 (Matrix)
- 이메일 (IMAP/SMTP)
- 그 외 다수...

---

### 지속적인 메모리 설정

헤르메스 (Hermes)는 컨텍스트를 기억하기 위한 내장 메모리를 갖추고 있습니다:

```
Remember: I prefer Python over JavaScript for backend work
```

헤르메스 (Hermes)가 기억하는 것 확인:

```
What do you remember about my coding preferences?
```

---

### 스킬 탐색

사용 가능한 스킬 보기:

```
/help skills
```

**유용한 스킬 카테고리:**
- **autonomous-ai-agents:** claude-code, codex, hermes-agent
- **github:** 깃허브 (GitHub) 통합, 코드 리뷰, PR 관리
- **software-development:** 계획, 아키텍처, 코드 생성
- **productivity:** Google Workspace, Notion, Linear
- **media:** 이미지 생성, 비디오 처리, 오디오 전사
- **mlops:** 모델 학습, 파인튜닝, 배포

---

## 보안 고려 사항

### 네트워크 보안

1. **방화벽 규칙:**
   - 헤르메스 (Hermes)는 포트 18790에서 실행됨
   - 기본적으로 로컬 네트워크에서만 접근 가능
   - 인증 없이 포트 18790을 인터넷에 노출하지 마세요

2. **API 키 저장:**
   - API 키는 `/opt/data/.env` 에 저장됨 (도커 (Docker) 컨테이너 내부)
   - 엄브렐 (Umbrel) 대시보드에서 접근 불가
   - 필요한 경우 안전하게 백업: `sudo docker exec hermes-agent_gateway_1 cat /opt/data/.env > hermes-backup-env.txt`

3. **접근 제어:**
   - `GATEWAY_ALLOW_ALL_USERS=true` 는 단일 사용자 엄브렐 (Umbrel) 배포에서 안전
   - 멀티 사용자 설정의 경우, 메시징 플랫폼별로 허용 목록 구성

---

### 데이터 개인정보 보호

**클라우드 제공자 사용 시 (Anthropic, OpenAI 등):**
- ❌ 사용자의 프롬프트와 헤르메스 (Hermes) 응답이 제공자 서버로 전송됨
- ❌ API 제공자가 데이터를 기록/학습에 사용할 수 있음 (개인정보 보호 정책 확인)
- ⚠️ 민감한 개인 정보 전송 금지 (비밀번호, 개인 키 등)

**Ollama (로컬) 사용 시:**
- ✅ 모든 추론이 엄브렐 (Umbrel) 기기에서 진행됨
- ✅ 데이터가 네트워크를 벗어나지 않음
- ✅ 완전한 개인정보 보호 및 제어

**권장 사항:** 민감한 작업에는 Ollama를, 편의성이 필요한 경우 클라우드 모델을 사용하세요.

---

### 백업 및 복구

**백업할 중요 파일:**

```bash
# Backup Hermes config and memory
sudo docker exec hermes-agent_gateway_1 tar -czf /tmp/hermes-backup.tar.gz /opt/data/

# Copy to Umbrel host
sudo docker cp hermes-agent_gateway_1:/tmp/hermes-backup.tar.gz ~/hermes-backup-$(date +%Y%m%d).tar.gz
```

**백업에서 복구:**

```bash
# Copy backup into container
sudo docker cp ~/hermes-backup-20260421.tar.gz hermes-agent_gateway_1:/tmp/

# Extract (WARNING: Overwrites current data!)
sudo docker exec hermes-agent_gateway_1 tar -xzf /tmp/hermes-backup-20260421.tar.gz -C /

# Fix permissions
sudo docker exec hermes-agent_gateway_1 chown -R 10000:10000 /opt/data/

# Restart
sudo docker restart hermes-agent_gateway_1
```

---

## FAQ

### Q: 여러 AI 에이전트를 동시에 실행할 수 있나요?

**A:** 네! 다음을 실행할 수 있습니다:
- **헤르메스 에이전트 (Hermes Agent)** (이 가이드)
- **오픈클로 (OpenClaw)** (npm에서, 다른 컨테이너)
- **Codex** (깃허브 (GitHub)의 코딩 에이전트)
- **기타 에이전트** (다른 포트에서)

서브에이전트 스폰 또는 API 호출을 통해 함께 작동할 수도 있습니다.

---

### Q: 헤르메스 (Hermes)에는 얼마나 많은 RAM이 필요한가요?

**A:** 모델 선택에 따라 다릅니다:
- **클라우드 모델 (Anthropic/OpenAI):** 약 500 MB - 1 GB (헤르메스 (Hermes) 오버헤드만)
- **로컬 모델 (Ollama):** 4-12 GB (모델 크기 + 헤르메스 (Hermes) 오버헤드)

**권장 사항:** 클라우드 모델의 경우 최소 8 GB RAM, 로컬 모델의 경우 최소 16 GB.

---

### Q: 초기 설정 후 모델을 변경할 수 있나요?

**A:** 네! 언제든지 `./hermes setup model` 을 실행하여 제공자 또는 모델을 변경할 수 있습니다.

---

### Q: 헤르메스 (Hermes)가 오프라인으로 작동하나요?

**A:** 부분적으로:
- ✅ Ollama (로컬 모델) 사용 시: 완전 오프라인
- ❌ 클라우드 제공자 사용 시: 인터넷 연결 필요

---

### Q: 헤르메스 (Hermes)를 Bitcoin/Lightning 개발에 사용할 수 있나요?

**A:** 물론입니다! 헤르메스 (Hermes)에는:
- 터미널 접근 (`bitcoin-cli`, `lightning-cli` 등 실행 가능)
- 파일 작업 (지갑 구성, 스크립트 읽기/쓰기)
- 웹 브라우징 (블록체인 데이터, 문서 가져오기)
- 코드 생성 (라이트닝 네트워크 앱, 지갑 통합 작성)

**주의:** 클라우드 기반 AI 모델에 개인 키나 시드 구문을 절대 붙여넣지 마세요!

---

### Q: 헤르메스 (Hermes)를 어떻게 업데이트하나요?

**A:** 엄브렐 (Umbrel)이 자동으로 업데이트를 처리합니다:

1. 엄브렐 (Umbrel) 앱 스토어로 이동
2. 헤르메스 에이전트 (Hermes Agent) 업데이트 확인
3. 업데이트가 있으면 "Update" 클릭

**강제 업데이트:**

```bash
# Stop Hermes
sudo docker stop hermes-agent_gateway_1 hermes-agent_web_1 hermes-agent_app_proxy_1

# Pull latest image
sudo docker pull nousresearch/hermes-agent:latest

# Restart from Umbrel dashboard
```

---

### Q: 헤르메스 (Hermes)를 엄브렐 (Umbrel) Home (Pro 아님)에서 실행할 수 있나요?

**A:** 네, 하지만:
- 엄브렐 (Umbrel) Home은 RAM이 더 적음 (일반적으로 Pro의 16 GB 대비 8 GB)
- 로컬 모델 (Ollama)이 더 느릴 것
- 클라우드 모델 (Anthropic)은 문제없이 작동
- 다른 앱과의 리소스 경쟁이 더 심할 것으로 예상

---

### Q: 헤르메스 (Hermes)가 깃허브 (GitHub) Copilot보다 낫나요?

**A:** 사용 사례가 다릅니다:

| 기능 | 헤르메스 에이전트 (Hermes Agent) | GitHub Copilot |
|---------|--------------|----------------|
| **IDE 통합** | 아니오 | 예 (네이티브) |
| **자율 작업** | 예 | 아니오 |
| **파일 작업** | 예 | 제한적 |
| **웹 브라우징** | 예 | 아니오 |
| **Cron 자동화** | 예 | 아니오 |
| **로컬 추론** | 예 (Ollama) | 아니오 |
| **비용** | $0-30/월 | $10-19/월 |
| **개인정보 보호** | 완전한 제어 | 깃허브 (GitHub) 서버 |

**결론:** 헤르메스 (Hermes)는 더 넓은 자동화 및 자율 작업을 위한 것이고, Copilot은 에디터 내 코드 제안을 위한 것입니다. 둘 다 사용하세요!

---

## 결론

이제 엄브렐 (Umbrel) 기기에 헤르메스 에이전트 (Hermes Agent)가 완전히 작동하도록 설치되었습니다!

**달성한 것:**
- ✅ 엄브렐 (Umbrel) 앱 스토어에서 헤르메스 에이전트 (Hermes Agent) 설치
- ✅ AI 모델 제공자 구성 (클라우드 또는 로컬)
- ✅ 안정적인 작동을 위한 파일 권한 수정
- ✅ 설치 성공 검증
- ✅ 비용 및 보안 영향 이해

**다음 단계:**
1. 예제 프롬프트로 헤르메스 (Hermes) 기능 탐색
2. 메시징 플랫폼 구성 (선택 사항)
3. 반복 작업을 위한 cron 자동화 설정
4. 다른 엄브렐 (Umbrel) 앱과 통합 (Bitcoin, Lightning 등)

---

## 커뮤니티 및 지원

**공식 리소스:**
- 헤르메스 (Hermes) 깃허브 (GitHub): https://github.com/NousResearch/hermes-agent
- Nous Research 디스코드 (Discord): https://discord.gg/nousresearch
- 헤르메스 (Hermes) 문서: https://hermes-agent.nousresearch.com

**엄브렐 (Umbrel) 리소스:**
- 엄브렐 (Umbrel) 커뮤니티: https://community.getumbrel.com
- 엄브렐 (Umbrel) 텔레그램 (Telegram): https://t.me/getumbrel
- 엄브렐 (Umbrel) 깃허브 (GitHub): https://github.com/getumbrel

**질문이나 문제가 있으신가요?**
- 먼저 문제 해결 섹션 확인
- Nous Research 디스코드 (Discord) 검색
- 로그와 함께 깃허브 (GitHub) 이슈 제출

---

## 변경 이력

**v1.0.0 (2026-04-21)**
- 최초 릴리스
- 헤르메스 에이전트 (Hermes Agent) v0.9.0 (2026.4.13) 포함
- 실제 배포에서의 포괄적인 문제 해결 포함
- Anthropic 및 Ollama 제공자와 함께 엄브렐 (Umbrel) Pro에서 테스트됨

---

## 라이선스

이 가이드는 **CC BY-SA 4.0** (크리에이티브 커먼즈 저작자표시-동일조건변경허락 4.0 국제) 하에 제공됩니다.

다음이 허용됩니다:
- **공유** — 어떤 매체나 형식으로도 복사 및 재배포
- **변경** — 자료를 리믹스, 변환, 재제작

다음 조건 하에:
- **저작자표시** — 원저자 표시
- **동일조건변경허락** — 동일한 라이선스 하에 변경 내용 배포

---

## 저자

3시간 이상의 실제 문제 해결 후 셀프 호스팅 열정가가 작성.

**감사의 말:**
- 헤르메스 에이전트 (Hermes Agent)를 위한 Nous Research 팀
- 플랫폼을 위한 엄브렐 (Umbrel) 팀
- Bitcoin/Lightning 셀프 호스팅 커뮤니티

---

**즐거운 헤르메스 코딩! 🚀**
