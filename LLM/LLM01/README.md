# AIFFEL Campus Online Code Peer Review Templete
- 코더 : 홍주희
- 리뷰어 : 정화영


# PRT(Peer Review Template)
- [ ]  **1. 주어진 문제를 해결하는 완성된 코드가 제출되었나요?**
- 토큰나이저와 vocab을 조정하여서 비교분석
  	tokenizer	vocab	test_acc	unk(%)	avg_tokens	time(s)
0	Mecab 8k	8000	0.8563	4.77	18.3	57
1	SP bpe 8k	8000	0.8503	0.11	16.7	40
2	SP unigram 16k	16000	0.8486	0.12	15.4	42
3	SP unigram 8k	8000	0.8482	0.10	17.0	47
4	SP unigram 4k	4000	0.8464	0.09	19.4	43

    
- [ ]  **2. 전체 코드에서 가장 핵심적이거나 가장 복잡하고 이해하기 어려운 부분에 작성된 
주석 또는 doc string을 보고 해당 코드가 잘 이해되었나요?**
- 데이터 누수(Data Leakage) 철저히 방지
  : Train/Test 중복 제거 (2-2): train과 test에 겹치는 리뷰(796개)를 찾아 train에서 미리 제거해 평가 점수가 부풀려지는 것을 막았습니다.
  : 토크나이저 학습 분리 (2-4, 3): 전체 데이터가 아닌 검증셋을 떼어낸 순수 학습 데이터(tr_df)만으로 SentencePiece를 학습시켜 공정한 평가 환경을 만들었습니다.
        
- [ ]  **3. 에러가 난 부분을 디버깅하여 문제를 해결한 기록을 남겼거나
- Colab 환경에서 KoNLPy의 Mecab은 설치 에러가 잦기로 유명한데, 이를 try-except로 깔끔하게 대처했습니다.
  >> 시도: KoNLPy Mecab을 먼저 불러와 "테스트 문장"으로 실제 동작까지 확인한 뒤, 에러가 나면 mecab-ko 패키지로 자동 전환되도록 작성했습니다.
  >> 결과: 출력 로그에 mecab-ko 사용이 찍힌 것으로 보아, 실제로 KoNLPy 쪽에서 에러가 발생했고 예외 처리가 정상 작동해 넘어간 것을 알 수 있습니다.
        
- [ ]  **4. 회고를 잘 작성했나요?**
1. 리뷰 글자 수 분포 히스토그램 (2-3, In [6])
그래프 종류: 히스토그램 (plt.hist(length, bins=70))
목적: 전처리된 학습 리뷰(train_df)의 글자 수 분포를 시각적으로 확인하기 위해 그렸습니다. (평균 36.2자, 75% 지점 43자, 최대 158자)

2. 기본 모델 학습 손실 곡선 (5-1, In [12])
그래프 종류: 꺾은선 그래프 (plt.plot)
목적: SP unigram 8k 모델의 에폭(1~4)별 train loss와 val loss 변화를 나란히 그려, 학습이 잘 수렴하는지와 과적합 여부를 확인했습니다.
        
- [ ]  **5. 코드가 간결하고 효율적인가요?**
- [ ]  PEP8 준수 여부: 함수·변수명(snake_case: train_spm, sp_tokenize, make_loader), 클래스명(PascalCase: SentimentLSTM), 상수(UPPER_CASE: SEED, MAX_LEN) 등 네이밍 규칙을 일관되게 잘 지켰습니다.


# 회고(참고 링크 및 코드 개선)
  - Train/Test 중복 리뷰 제거와 순수 학습 데이터(`tr_df`)만으로 토크나이저를 학습시키는 등 데이터 누수(Data Leakage)를 꼼꼼하게 방지한 점이 인상 깊었습니다.
  - `train_spm()`과 `run()` 함수로 실험 파이프라인을 깔끔하게 모듈화해 5가지 토크나이저를 중복 없이 공정하게 비교한 구조가 매우 효율적이었습니다.
  - SentencePiece의 `<pad>`/`<unk>` ID 충돌 방지, `SentimentLSTM`의 `masked_fill` 마스킹, `Mecab` 환경 예외 처리(`try-except`) 등 실무적인 디테일을 많이 배웠습니다.
