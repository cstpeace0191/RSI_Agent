# Lean 4 기반 검증형 자기개선 에이전트 조사

작성일: 2026-12-11 · 관련 문서: [RSI_연구논문_코드사례_정리.md](RSI_연구논문_코드사례_정리.md)

## 1. 한눈에 보기

- **Lean 4 언어 자체로 작성된 범용 코딩 에이전트 프레임워크는 아직 없습니다.** Lean 4 안에서 실행되는 LLM 도구(LLMLean, Lean Copilot)는 있지만, 이들은 증명 보조 tactic이지 자율 에이전트는 아닙니다.
- 2026년의 흐름은 **"에이전트는 Python·Claude Code 등으로 만들고, Lean 4 커널을 신뢰할 수 있는 검증기(verifier)로 쓴다"**입니다. Leanstral, Numina-Lean-Agent, OpenProver, MerLean-Prover가 이 구조입니다.
- 원래 Gödel Machine("자기 수정이 이득임을 **증명**한 뒤에만 적용")을 Lean으로 되살리는 연구는 **부분적으로** 등장했습니다.
  - **Self-Modifying Lean Proof Agents (2026.07)**: 에이전트가 자기 워크플로·프롬프트·도구를 고치되, 성공 판정은 고정된 Lean 커널만 내립니다. "수정 자체의 증명"이 아니라 "수정된 에이전트의 산출물을 Lean이 검증"하는 방식입니다.
  - **Agentic Verified Optimization (AWS·UC Berkeley, 2026)**: 에이전트가 기존 Lean 함수를 더 빠르게 다시 쓰고, 원본과 **모든 입력에서 같다는 증명**까지 함께 내야 적용됩니다. 자기 코드에 적용하면 Gödel Machine의 "증명된 자기 수정"에 가장 가깝습니다.
  - **Relative-Computability Theory of Self-Improving Agents (2026)**: 자기개선 에이전트가 교사 없이도 올바른지 인증하는 조건을 이론화하고, 일부를 Lean 4로 형식화했습니다.
- 반대 방향의 이론 결과도 있습니다. 자기 수정 이후에도 안전성이 유지되는지를 일반적으로 판정하는 알고리즘은 존재할 수 없다는 주장(Rice 정리의 확장)입니다. 그래서 실용 연구는 **좁고 결정 가능한 속성(동치성, 명세 충족)**만 증명하는 쪽으로 가고 있습니다.

## 2. 왜 Lean 4가 RSI에 중요한가

| 원래 Gödel Machine (Schmidhuber, 2003) | Darwin Gödel Machine 계열 (2025) | Lean 4 기반 접근 (2026) |
|---|---|---|
| 수정이 이득임을 **형식 증명**한 뒤 적용 | 증명 대신 **벤치마크 점수**로 수정 채택 | 수정의 **산출물** 또는 **동치성**을 Lean 커널로 증명 |
| 현실적으로 증명 탐색이 불가능 | 실용적이지만 reward hacking·벤치마크 과적합 위험 | 판정자가 위조 불가능한 커널이라 reward hacking이 어려움 |

핵심 아이디어는 **"에이전트가 자기를 아무리 바꿔도 고칠 수 없는 작은 신뢰 기반(trusted kernel)을 둔다"**는 것입니다. Lean 4 커널과 SafeVerify 같은 검사기가 그 역할을 합니다.

## 3. 검증형 자기개선 (Gödel Machine 부활 방향)

### 3.1 Self-Modifying Lean Proof Agents with Verifier-Grounded Benchmark Coevolution
- 논문: [arXiv:2607.17352](https://arxiv.org/abs/2607.17352) (Li, Wu, Gan, Liu, 2026.07)
- 구조: 작은 **고정·신뢰 런타임** 위에, 증명 워크플로·프롬프트·도구가 담긴 **완전히 수정 가능한 작업공간**을 둡니다. 세대마다 챔피언 에이전트가 자신과 **벤치마크(과제 분포)를 함께 진화**시켜, 현재 난이도를 넘으면 더 어려운 증명 과제를 추가합니다.
- 검증: 에이전트가 자신을 어떻게 다시 쓰든 **신뢰 스냅샷의 Lean이 증명을 검증해야만** 성공으로 인정합니다.
- 결과: miniF2F 홀드아웃 해결률이 시드 12.7%, 고정 벤치마크 최고 32.0%에서 **공진화 45.1%**로 올라갔습니다.
- 코드: 논문 페이지에는 공개 저장소 링크가 없습니다.
- 의의: DGM식 자기 수정과 Lean의 위조 불가능한 판정을 결합한 사례로, 본 강의의 "self-modifying harness" 주제와 직접 연결됩니다.

### 3.2 Agentic Verified Optimization of Real-World Software
- 논문: [arXiv:2610.30188](https://arxiv.org/pdf/2610.30188) (Zhe Ye, Udaya Ghai, Zhizhen Qin, Dawn Song, Soonho Kong · UC Berkeley·AWS, 2026)
- 구조: 기존 Lean 4 함수를 **참조 명세**로 삼아, 에이전트가 더 빠른 버전과 함께 **"모든 입력에서 원본과 같다"는 기계 검증 증명**을 제출합니다. 별도 명세가 필요 없습니다. 함께 만든 **AQUEDUCT**는 C·C++·Go·Rust 프로그램을 Lean으로 옮기고 차등 테스트로 원본과 비교합니다.
- 결과: Verina 189개 함수 중 156개에서 검증된 고속 버전을 만들었고(기하평균 1.85배), 실제 저장소 17개에서 증명된 재작성 92건(기하평균 1.86배)을 얻었습니다.
- 의의: "**증명된 동치 변환만 적용한다**"는 규칙은 Gödel Machine의 안전한 자기 수정 조건을 실용적으로 줄인 형태입니다. 에이전트 하네스를 Lean으로 작성하면 같은 방식으로 자기 코드를 최적화할 수 있습니다.

### 3.3 자기개선의 이론적 한계와 Lean 형식화
- [A Relative-Computability Theory of Self-Improving Agents](https://arxiv.org/pdf/2605.27381) (Chien-Ping Lu, 2026): 자기개선 에이전트가 교사를 제거하고도 이후 모든 입력에서 올바른지 **인증**할 수 있는 조건을 다룹니다. 결과 일부는 **Lean 4(Mathlib 고정 커밋)로 형식화**했습니다.
- [Verification and Self-Improvement in Agentic AI: Foundations and Limits](https://arxiv.org/pdf/2610.10611) (Chien-Ping Lu, 2026): 자기개선은 검증기가 받아들이는 과제 집합을 넓히지 않고도 성공률만 높일 수 있다는 점을 보이고, 후속 에이전트가 진짜 능력을 넓혔는지 판단하는 기준을 제시합니다. 평가기의 일부 속성은 Lean으로 증명했습니다.
- [The Unverifiability of AGI Alignment, Static and Dynamic](https://arxiv.org/pdf/2606.28639) (Gumbau Mezquita, 2026): 다음 자기 수정 이후에도 안전성이 유지되는지 판정하는 일반 알고리즘은 없다고 주장합니다(Lean 형식화는 없음). 검증형 RSI가 **좁은 속성만 증명**해야 하는 이유를 설명해 줍니다.

### 3.4 검증기를 이용한 자기개선 데이터 생성 (전 단계 연구)
- [AlphaVerus](https://arxiv.org/abs/2412.06176) (CMU, ICML 2025) · 코드 [cmu-l3/alphaverus](https://github.com/cmu-l3/alphaverus): 검증기(Verus) 피드백으로 번역·수정(Treefinement)을 반복하며 **스스로 학습 데이터를 키우는** 검증 코드 생성. 대상은 Rust/Verus지만 Lean으로 옮기기 쉬운 구조입니다.
- [LeanAgent](https://github.com/lean-dojo/LeanAgent): Lean 저장소를 순서대로 학습하는 **평생학습(lifelong learning)** 증명 에이전트입니다.

## 4. Lean 4 에이전트·하네스 (오픈소스)

| 이름 | 형태 | 구현 | 핵심 | 링크 |
|---|---|---|---|---|
| **Leanstral / Leanstral 1.5** (Mistral) | 오픈 가중치 모델 + 에이전트 모드 | 모델(Apache-2.0), Mistral Vibe `--agent lean` | "Lean 4용 최초 오픈소스 코드 에이전트". 1.5에서 miniF2F 100%, PutnamBench 587/672 | [발표](https://mistral.ai/news/leanstral) · [1.5 발표](https://mistral.ai/news/leanstral-1-5/) · [FLTEval](https://github.com/mistralai/FLTEval) · [LeanstralSafeVerify](https://github.com/mistralai/LeanstralSafeVerify) |
| **Numina-Lean-Agent** | 범용 코딩 에이전트 + Lean MCP | Claude Code + Numina-Lean-MCP | 전용 prover 학습 없이 Putnam 2025 12/12, 8,000줄 Lean 형식화 지원 | [arXiv:2601.14027](https://arxiv.org/abs/2601.14027) · [GitHub](https://github.com/project-numina/numina-lean-agent) |
| **OpenProver** | Planner-Worker-Verifier 하네스 | Python, Lean 4 검증 | ProofNet에서 단순 CoT 대비 큰 개선(Kimi-K2.5 36.8%→57.3%) | [arXiv:2607.09217](https://arxiv.org/abs/2607.09217) · [GitHub](https://github.com/kripner/OpenProver) |
| **MerLean-Prover** | 재귀 루프 하네스 | Planning·Check·Lean 3역할 | 증명 계획을 수정 단위로 반복. Putnam 2025 12/12 | [arXiv:2605.26959](https://arxiv.org/abs/2605.26959) (코드 미공개) |
| **AI4Math** | 방법론 비교용 에이전트 프레임워크 | Python + Lean 4.24 | 같은 가중치에서 20개 프로필(검증-수정 루프, 지식 축적 등) 비교 | [GitHub](https://github.com/Hytn/AI4Math) |
| **Gödel's Poetry** | 재귀 분해 증명 에이전트 | Python (PyPI `goedels-poetry`) | 정리를 재귀적으로 쪼개 Lean 4로 증명 | [arXiv:2512.14252](https://arxiv.org/abs/2512.14252) · [GitHub](https://github.com/kellyjdavis/goedels-poetry) |
| **LeanTool** | LLM용 Lean "코드 인터프리터" | Python (LiteLLM, Pantograph) | 오류 피드백 루프로 LLM이 스스로 수정 | [GitHub](https://github.com/typednotes/LeanTool) |
| **lean-lsp-mcp** | MCP 서버 | Python | 에이전트가 Lean LSP(목표 상태, 진단, 검색)를 도구로 사용 | [GitHub](https://github.com/oOo0oOo/lean-lsp-mcp) |
| **lean4-skills** | Claude Code 스킬/플러그인 | Markdown 스킬 | LSP 우선 워크플로, 가드레일 | [GitHub](https://github.com/cameronfreer/lean4-skills) |
| **LeanDojo / LeanDojo-v2** | 연구 라이브러리 | Python | 데이터 추출·학습·증명 탐색 통합. v2는 LeanAgent 학습 파이프라인, GRPO/PPO 포함 | [LeanDojo](https://github.com/lean-dojo/LeanDojo) · [LeanDojo-v2](https://github.com/lean-dojo/LeanDojo-v2) · [논문](https://arxiv.org/abs/2611.09048) |

### Lean 4 언어로 작성된 LLM 도구 (참고)
- [LLMLean](https://github.com/cmu-l3/llmlean) (CMU L3): **Lean 4로 작성**. Lean 편집기 안에서 로컬·클라우드 LLM을 불러 tactic 제안과 증명 완성·최적화를 하고, 결과를 Lean이 검사합니다(MIT).
- [Lean Copilot](https://github.com/lean-dojo/LeanCopilot): Lean 4 + C++. Lean 안에서 LLM 추론을 실행해 tactic 제안과 증명 탐색을 합니다. [논문](https://arxiv.org/abs/2404.12534)
- [Aesop](https://github.com/leanprover-community/aesop): Lean 4로 작성된 규칙 기반 증명 탐색 tactic(LLM 미사용).

## 5. 오픈 증명 모델

| 모델 | 링크 |
|---|---|
| DeepSeek-Prover-V2 | [GitHub](https://github.com/deepseek-ai/DeepSeek-Prover-V2) |
| Goedel-Prover-V2 | [GitHub](https://github.com/Goedel-LM/Goedel-Prover-V2) |
| Kimina-Prover | [GitHub](https://github.com/MoonshotAI/Kimina-Prover-Preview) |
| Leanstral 1.5 (119B, 활성 6B) | [Hugging Face](https://huggingface.co/mistralai/Leanstral-1.5-119B-A6B) |

## 6. 검증형 코드 생성 벤치마크 (Lean 4)

- **Verina**: 명세·구현·증명을 함께 평가. [arXiv:2505.23135](https://arxiv.org/abs/2505.23135) · [GitHub](https://github.com/sunblaze-ucb/verina)
- **CLEVER**: HumanEval 기반 161문제, Lean 4 명세·구현·증명. [arXiv:2505.13938](https://arxiv.org/abs/2505.13938) · [GitHub](https://github.com/trishullab/clever)
  - 후속 [Agentic Proving for Program Verification](https://arxiv.org/abs/2605.23772) (Aarhus, 2026.05): Claude Code 기반 에이전트가 CLEVER 명세 98.8%, 정답 명세 대비 구현 인증 87.5%를 달성했고, 벤치마크 자체의 버그도 다수 찾았습니다.
- **Vericoding Benchmark**: Lean·Dafny·Verus 세 언어로 검증형 프로그램 합성을 평가. [arXiv:2509.22908](https://arxiv.org/abs/2509.22908) · [GitHub](https://github.com/Beneficial-AI-Foundation/vericoding)
- **FLTEval** (Mistral): 페르마의 마지막 정리(FLT) 프로젝트의 실제 PR을 완성하는 과제. [GitHub](https://github.com/mistralai/FLTEval)

## 7. RSI 강의·연구 관점의 시사점

1. **신뢰 기반 분리**: 3.1처럼 "수정 가능한 작업공간 + 고정된 Lean 검증기" 구조는 DGM의 reward hacking 문제에 대한 실용적 해답입니다.
2. **증명 가능한 것만 증명**: 3.2의 "동치성 증명"처럼 좁은 속성은 지금도 자동 증명이 됩니다. 반면 "이 수정이 장기적으로 이득"이라는 원래 Gödel Machine 조건은 3.3의 이론적 한계 때문에 여전히 어렵습니다.
3. **하네스가 모델만큼 중요**: Numina-Lean-Agent, OpenProver, MerLean-Prover는 전용 학습 없이 하네스 설계만으로 최고 수준에 도달했습니다. 하네스 자체를 자기 수정 대상으로 삼는 연구(3.1)가 자연스러운 다음 단계입니다.
4. **실습 아이디어**: Claude Code + [lean-lsp-mcp](https://github.com/oOo0oOo/lean-lsp-mcp) + [lean4-skills](https://github.com/cameronfreer/lean4-skills)로 작은 Lean 함수를 최적화하고, 동치성 증명이 통과할 때만 적용하는 "미니 검증형 자기 수정" 루프를 만들 수 있습니다.

## 8. 확인 방법과 한계

- 위 GitHub 저장소는 2026-12-11에 모두 `git ls-remote`로 실존을 확인했습니다.
- 3.1, 3.2, MerLean-Prover 논문은 페이지에 공개 코드 링크가 없었습니다.
- "ASGM: Agent System Gödel Machine"([arXiv:2612.12732](https://arxiv.org/html/2612.12732))은 검색에서 발견했으나, 조회 서비스 제한으로 본문을 읽지 못해 내용을 정리하지 않았습니다.
