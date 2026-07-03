# 로컬 LLM 위임 환경 재구성 가이드

다른 PC에서 이 프로젝트와 동일한 "로컬 LLM 위임" 환경을 구성하는 절차.
(작성 기준: 2026-07-03, Windows 11 / 원 구성 PC)

## 구성 요소 개요

```
Claude Code (세션)
  └─ .mcp.json ──────────── local-llm MCP 서버 등록 (프로젝트 스코프)
       └─ mcp-local-llm ─── Node.js MCP 서버 (Ollama 호출 브릿지)
            └─ Ollama ───── gemma4:e4b-32k (32k 컨텍스트 커스텀 모델)
  └─ CLAUDE.md ──────────── 위임 판단 규칙 (언제/어떻게 위임할지)
```

## 새 PC로 가져가야 할 파일 (이 폴더에서)

| 파일 | 용도 |
|---|---|
| `CLAUDE.md` | 위임 규칙 (그대로 복사) |
| `.mcp.json` | MCP 서버 등록 (경로만 수정) |
| `mcp-local-llm-local-changes.patch` | 서버 로컬 수정분 — **없으면 핵심 기능(file_path, spot-check) 동작 안 함** |
| `SETUP.md` | 이 가이드 |

## 1. 사전 준비

- **Node.js 18 이상** + git
- **Ollama** 설치 (https://ollama.com) 후 실행 상태 확인: `ollama --version`

## 2. Ollama 모델 구성

베이스 모델을 받고, 컨텍스트를 32k로 늘린 파생 모델을 만든다.

```powershell
ollama pull gemma4:e4b
```

임의 위치에 `Modelfile` 생성:

```
FROM gemma4:e4b
PARAMETER num_ctx 32768
```

```powershell
ollama create gemma4:e4b-32k -f Modelfile
ollama run gemma4:e4b-32k "안녕"   # 응답 나오면 OK
```

> num_ctx를 32768로 올리는 이유: 기본 컨텍스트(보통 4k~8k)로는 긴 문서 위임 시
> 뒷부분이 잘린다. CLAUDE.md의 "30,000자 초과 시 청크 분할" 규칙은 이 32k를 전제로 한다.

## 3. MCP 서버 설치 (mcp-local-llm + 로컬 패치)

```powershell
cd D:\claude   # 원하는 상위 폴더
git clone https://github.com/aplaceforallmystuff/mcp-local-llm.git
cd mcp-local-llm
git checkout 0843ee4   # 패치 기준 커밋 (main이 이후 바뀌었을 경우 대비)
git apply <경로>\mcp-local-llm-local-changes.patch
npm install
npm run build          # dist/index.js 생성 확인
```

### 패치가 추가하는 기능 (업스트림에 없음)

- **`file_path` 입력**: 모든 도구가 `text` 대신 절대 경로를 받아 서버가 직접 파일을 읽음
  → 원문이 Claude 컨텍스트를 통과하지 않아 토큰 절약. 파일 입력은 `LOCAL_LLM_MAX_FILE_CHARS`(기본 80,000자)에서 잘림.
- **spot-check 발췌**: `file_path` 입력 시 결과 하단에 원문 앞/중간/끝 발췌
  (`source excerpts for spot-check verification`)를 붙여 검증 근거 제공
- **Ollama 네이티브 API 사용**: `/api/chat`에 `think:false`로 호출 — thinking 모델이
  OpenAI 호환 엔드포인트에서 빈 응답을 반환하는 문제 회피 (BASE_URL이 11434일 때 자동 활성화)

## 4. 프로젝트 구성

작업 프로젝트 폴더를 만들고 `CLAUDE.md`를 복사한 뒤, `.mcp.json` 작성:

```json
{
  "mcpServers": {
    "local-llm": {
      "command": "node",
      "args": ["D:\\claude\\mcp-local-llm\\dist\\index.js"],
      "env": {
        "LOCAL_LLM_MODEL": "gemma4:e4b-32k",
        "LOCAL_LLM_MAX_TOKENS": "4096"
      }
    }
  }
}
```

> `args`의 경로는 새 PC의 실제 clone 위치로 수정할 것.
> 여러 프로젝트에서 쓰려면 `.mcp.json` 대신 user 스코프로 등록:
> `claude mcp add --scope user local-llm -e LOCAL_LLM_MODEL=gemma4:e4b-32k -e LOCAL_LLM_MAX_TOKENS=4096 -- node <경로>\dist\index.js`
> 이 경우 CLAUDE.md 규칙도 `~/.claude/CLAUDE.md`로 옮겨야 전역 적용된다.

## 5. 동작 확인

프로젝트 폴더에서 Claude Code 실행 → MCP 서버 승인 → 확인:

1. `local_status` 도구 호출 → 모델/엔드포인트 정상 응답 확인
2. 2,000자 이상 텍스트 파일 하나로 `local_summarize`에 `file_path` 전달
   → 요약 + 하단에 `source excerpts ...` 섹션이 붙으면 패치까지 정상 동작

## 환경변수 레퍼런스

| 변수 | 기본값 | 설명 |
|---|---|---|
| `LOCAL_LLM_BASE_URL` | `http://localhost:11434/v1` | Ollama 엔드포인트 |
| `LOCAL_LLM_MODEL` | (서버 기본) → `gemma4:e4b-32k` 지정 | 사용 모델 |
| `LOCAL_LLM_MAX_TOKENS` | → `4096` 지정 | 응답 최대 토큰 |
| `LOCAL_LLM_TEMPERATURE` | (서버 기본) | 생성 온도 |
| `LOCAL_LLM_NATIVE` | 자동 (11434 포트면 on) | `false`로 두면 OpenAI 호환 경로 강제 |
| `LOCAL_LLM_MAX_FILE_CHARS` | `80000` | `file_path` 읽기 상한 (초과분 절단) |
