# 난산증 아동용 적응형 수학 퀴즈

난산증이 있는 아동의 실력을 추정해 알맞은 난이도의 문제를 고르고, LLM으로 새 문제를 만드는 퀴즈 엔진입니다. ICCAS 2025에서 4개 대학 연합팀이 만든 학습 게임 [MathDino](https://github.com/ICCAS-MATH-DINO/MathDino)의 AI 파트이며, 팀은 Grand Award를 받았습니다.

## 어떻게 동작하나

**문제 고르기.** Rasch 모델로 아동의 능력 θ와 문제 난이도 β를 같은 축에 놓고, 정답 확률이 70%에 가장 가까운 문제를 고릅니다. 너무 쉽지도, 연달아 틀리지도 않게 하려는 값입니다.

```text
P(정답) = 1 / (1 + exp(β − θ))
```

**실력 갱신.** 정답 여부와 풀이 시간을 함께 반영해 θ를 조정하고, 화면에는 1~30 레벨로 바꿔 보여줍니다.

```text
r  = 0.85 · 정답 − 0.15 · tanh(시간 / 10)
θ ← θ + 0.4 · (r − P(정답))
```

**문제 만들기.** 기존 문제 20개를 예시로 넣어 Gemini가 새 문제 9개를 만듭니다. 한국어, 영어(미국·영국), 독일어 문장을 함께 생성합니다. 이후 Sentence-BERT 임베딩으로 기존 문제와의 유사도를 계산합니다.

| 문제 영역 | 쉬움 | 보통 | 어려움 |
|---|---:|---:|---:|
| 숫자와 단어 연결 (lexical) | −1.5 | −1.0 | −0.5 |
| 크기 비교와 순서 (practical) | 0.0 | 0.5 | 1.0 |
| 사칙연산 (arithmetic) | 1.5 | 2.0 | 2.5 |

β 값은 실제 응답 데이터로 보정한 것이 아니라 영역별 난이도를 가정해 정한 값입니다.

## 실행

```bash
pip install -r requirements.txt

python set_level.py          # 가상 아동으로 θ 변화 확인 (API 키 불필요)
python debug_cli.py          # 터미널에서 직접 풀어 보기 (API 키 불필요)

echo "GEMINI_API_KEY=발급받은_키" > .env
python make_question.py      # 새 문제 생성 → new_quiz_data.json
python quiz_similarity.py    # 기존 문제와 유사도 계산
```

## 파일 구성

| 파일 | 역할 |
|---|---|
| `set_level.py` | 능력 추정, 문제 선택, 레벨 변환 |
| `debug_cli.py` | 터미널 테스트 |
| `make_question.py` | Gemini 문제 생성 |
| `quiz_similarity.py` | 문장 임베딩 유사도 계산 |
| `quiz_data.json` | 기본 문제 101개 |

코드 구현에는 생성형 AI(Claude)를 활용했습니다. 교육·연구용 프로토타입이며 의료적 진단이나 치료를 대신하지 않습니다.
