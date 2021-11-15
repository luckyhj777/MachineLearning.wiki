다음은 icdm, 2010년 발표된 논문 : [Factorization Machines](https://www.csie.ntu.edu.tw/~b97053/paper/Rendle2010FM.pdf) 대한 리뷰이다. 

## 기본 아이디어
이 논문에서, FM은 SVM과 Factorizaion model을 결합한 새로운 모델 분류이다. 
즉, FM은 SVM과 같이, 실수 피쳐 벡터로 동작하는 일반적인 예측을 하는 반면, SVM과는 대조적으로 factorized parameter들을 이용하여 변수들 사이의 interaction을 모델링한다. 
그러므로, SVM이 실패하는 큰 sparsity문제에서도 interaction을 예측할 수 있다. 
FM의 모델 방정식이 선형 시간 내에 계산될 수 있음을 보이며, FM은 직접 최적화될 수 있다.
비선형 SVM과 달리, 듀얼 형태의 변환은 필요하지 않고, 모델 파라미터는 서포트벡터 없이 직접 모델파라미터를 예측할 수 있다. 
우리는 sparse한 설정에서 파라미터 추정을 위한 SVM과의 관계와 FM의 장점을 보인다. 

반면 matrix factorization, parallel factor analysis와 같은 다른 factorization 모델들이나, SVD++, PITF, FPMC와 같은 특화된 모델들이 있다. 
이러한 모델들의 단점은 일반적인 예측 업무에 응용이 어려울 뿐 아니라, 특정 인풋 데이터에서만 작동한다는 것이다. 
또한 모델 방정식과 최적화 알고리즘은 각 작업에 대해 개별적으로 도출된다.
우리는 FM이 단지 입력 데이터(즉, feature vectors)를 지정함으로써 이러한 모델을 모방할 수 있다는 것을 보인다.
이는 FM을 factorization model에 대한 전문 지식 없이도, 쉽게 적용가능하도록 만든다.

## Introduction

SVM은 머신러닝에서 매우 인기있는 모델이지만, 협업 필터링에서 SVM은 중요한 역할을 하지 않으며, 최고의 모델은 PARAFAC와 같은 표준 매트릭스/텐서 인수분해 모델의 직접 적용 또는 인수분해 파라미터를 사용하는 특수 모델이다.
이 논문에서, 일반적인 SVM이 이러한 작업을 하기 어려운 이유가 오직 매우 희소한 데이터 하에 비선형 커널 공간에서 신뢰할만한 파라미터들(hyperplanes)을 학습할 수 없어서임을 보인다. 
반면 factorizaion model들은 (1) 일반적인 예측 데이터에 적용이 어렵고, (2) 특화된 모델들은 학습 알고리즘의 모델링과 설계에 노력을 요구하는 특정 작업에 대해 개별적으로 도출된다.

이 논문에서 소개하는 FM은 SVM과 같은 일반적인 predictor이지만, 동시에, 매우 높은 sparsity하에서도 신뢰할만한 파라미터들을 예측할 수 있다. 
fm은 모든 중첩된 변수 interaction들을 모델링하지만, SVM과 같이 dense parametrization 대신 factorized parametrization을 이용한다. 
우리는 FM의 모델 방정식이 선형 시간에 계산되며, 파라미터들의 선형 수에 의존함을 보인다. 
예측을 위한 훈련 데이터(서포트 벡터)의 저장 없이 직접적인 최적화와 모델파라미터들의 저장을 가능하게 한다. 
또한, 우리는 또한 FM이 편향된 MF, SVD++ [2], PITF [3] 및 FPMC를 포함한 collaborative filtering 작업에 가장 성공적인 접근방식의 많은 부분을 포함한다는 것을 보여준다.

종합하면, 우리가 제안한 FM의 이점은
(1) 매우 SVM이 실패한 매우 sparse data에서 파라미터 추정이 가능하다.
(2) FM은 선형복잡도를 가지고, 초기 단계에서 최적화될 수 있으며, SVM과 같은 지원 벡터에 의존하지 않는다.
(3) FM은 실수 feature vector로 동작 가능하다. 대조적으로, SOTA 모델들은 매우 제한된 입력데이터에서만 동작한다. 인풋데이터의 feature vector들을 정의함으로써, FM이 biased MF, SVD++, PITF, FPMC를 모방할 수 있다.

## PREDICTION UNDER SPARSITY
이 논문에서는 x가 매우 스파스한 문제를 처리한다. 즉, 벡터 x의 엘리먼트 xi는 대부분 0이다.
m(x)는 feature vector x에 있는 0이 아닌 엘리먼트의 수라 하고, mD는 D에 속하는 모든 벡터들 x의 0이 아닌 요소 m(x)의 평균 수이다.
큰 sparsity(mD << n)은 많은 실세계 데이터에서 나타난다.
Ex> 영화 리뷰 시스템의 트랜젝션 데이터를 가정하자. 


## FACTORIZATION MACHINES(FM)
