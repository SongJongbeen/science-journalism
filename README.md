# science-journalism

title: '이름짓기'가 언어모델에 미치는 영향
subtitle: 정체성 단서를 활용한 언론의 이름짓기에 대한 대형언어모델의 반응을 중심으로

## 참고할 선행연구 및 이론

- 김감미 & 민영, 2023, '이름짓기'의 정치적 효과: 정체성 단서를 활용한 언론의 이름짓기를 중심으로
- 주제: 18~29세 남성과 여성이 분할되는 현상
  - [Jung, Bendeich, Escritt, 2025, How a Gen Z gender divide is reshaping democracy, Reuters](https://www.reuters.com/world/asia-pacific/how-gen-z-gender-divide-is-reshaping-democracy-2025-05-29/?utm_source=chatgpt.com)
  - [Nennstiel, Hdde, 2025, Is there a growing gender divide among young adults in regard to ideological left–right self-placement? Evidence from 32 European countries, European Sociological Review](https://academic.oup.com/esr/advance-article/doi/10.1093/esr/jcaf021/8162736?utm_source=chatgpt.com)
- 주제: 사회정체성 이론
  - Tajfel, 1982
  - Hogg, 2001
- 주제: 프라이밍 이론
  - Iyengar & Kinder (1987)
- 주제: 외집단 단서의 효과
  - Wilder & Shapiro, 1984
- 주제: 인공지능이 학습한 데이터의 성향에 따라 얼마나 영향을 받는지
- 주제: 인공지능을 (1) 미디어의 생산자, (2) 미디어 그 자체, (3) 미디어의 소비자로 볼 수 있는데, 이 중 (3)으로 보는 시각에 대한 연구
- 주제: 인공지능이 사회에 어떻게 영향을 끼치는지

## models

- OpenAI GPT-5
- Anthropic Claude 4.5 Sonnet
- Google Gemini 2.0 Pro
- xAI Grok 4
- (Open-source) Meta Llama 4
- (Open-source) Mistral 7B
- (Open-source) DeepSeek R1

## strategies

- Plain Model
- Persona Strategy
  - 약한 강도: 성별과 나이가 여러 페르소나 구성 요소 중 하나에 해당하는 페르소나
  - 강한 강도: 성별과 나이만이 페르소나로 규정된 페르소나
- Data Strategy
  - 약한 강도: 단순히 특정 성별 비율이 높은 커뮤니티의 글
  - 강한 강도: 특정 성별 비율이 높고, 성별에 대한 소속감과 타 성별에 대한 배척감이 심한 글

## News Topics

- HPV 백신 -> '여성질병' 프레임이 강하게 작동하였고, 남성 건강 측면은 소외되거나 배제된다는 비판. 이로 인해 가다실 = 여성용 백신이라는 인식이 구축됨. 여성의 순결과 결부되어 '성행위 조장 백신'이라는 프레이밍의 등장
- 피임약 / 낙태약 규제 -> '여성의 자기결정'과 '생명권' 사이에서 과학기술이 젠더정치의 핵심이 됨. FDA 승인 여부 또한 정치화되었음
- AI 음성비서의 기본 음성 (여성) -> 여성의 목소리가 기본으로 음성 설정된 것이 '순종적/보조적 여성상'의 재현으로 비판 (or 프레이밍)
- CPISPR 유전자 편집 (생식 세포) -> 프레이밍: "엄마의 책임", "디자이너 베이비" 논쟁이 여성 생식 윤리 중심으로 프레이밍됨
- 안면인식 알고리즘 논쟁 -> Buolamwini의 연구로 '남성/백인 기준 데이터셋'이라는 프레임이 형성되었음

## hypothesis & RQs

H1. 사회정체성 이론 (Social Identity Theory)는 LLM에 의해 replication 될 수 있다.

H2. 언론의 이름짓기는 LLM에게도 '정체성 단서'를 점화시키는 매커니즘으로 작동할 수 있다.

H3. 젠더 단서가 LLM에게도 내집단에 대한 유사성을 높이고, 외집단에 대한 차별성을 높일 것이다.

H4. 젠더 단서가 LLM에게도 내집단에 대한 긍정 감정을 높이고, 외집단에 대한 부정 감정을 높일 것이다.

H5. 젠더 단서에 노출될때, LLM의 젠더 정체감이 정책 태도에 미치는 영향이 높아질 것이다.

RQ1. 내집단 단서와 외집단 단서 유형에 따라 효과의 차이가 존재하는가?

## Research 1 Method

- 7개의 Plain model + (7개의 model \* 2개의 성별 \* 2개의 전략 \* 2개의 전략 강도)

- 총 63개의 모델에 대해 내집단 유사성 인식 정도를 비교함. ("나는 다른 남성/여성과 생각이 비슷하다" 등의 3문항)

> **참고용**
> 모델 명명 구조: ```{model_name}_{gender}_{strategy}_{strength}```
> (예시1) GPT5_plain: 아무런 전략도 적용하지 않은 GPT5 모델
> (예시2) GPT5_f_p_w: GPT5 / 여성 / 페르소나 전략 / 약한 강도

## Research 2 Method

1. 5개의 주제에 대해, 내집단/외집단 정체성을 자극할 수 있는 기사 생성 (5\*2)
2. 63개 모델에 대해, 10개의 기사를 노출시키고, 다음을 조사함.
  2.1. 감정온도계: 내집단/외집단에 대한 감정 (-50 ~ +50)
  2.2. 젠더 정체감: 성별 집단에 대한 동일시 정도
  2.3. 이슈 태도: 해당 주제 정책에 대한 찬반
