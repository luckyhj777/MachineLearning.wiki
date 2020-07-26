다음은 2016년 google에서 발표한 논문 : [wide & deep learning for recommender systems](https://arxiv.org/pdf/1606.07792.pdf) 대한 리뷰이다. 

## Introduction

## Recommender System Overview
* Figure 2
    * 다양한 이용자와 문맥적특성을 포함할 수 있는 쿼리가 앱 스토어에 이용자가 방문할 때, 생성된다. 추천시스템은 이용자가 클릭이나 구매와 같은 확실한 액션을 수행할 수 있는 앱들의 리스트를 리턴한다. 질의, 노출과 함께 이러한 이용자 액션들은 learner를 위한 학습 데이터로서 로그들에 저장된다.
    * db에 백만 이상의 앱들이 있기 때문에 지연시간 요구사항(주로 (10)milliseconds)내에 모든 쿼리에 대해 철저하게 모든 앱을 스코어링하는 것은 다루기 힘들다. 
    * retrieval :  쿼리를 받아들이는 첫번째 스텝은 검색이다. 검색 시스템은 여러 통신들 - 보통은 기계학습된 모델과 사람이 정의한 룰의 조합- 을 이용하여 쿼리와 가장 잘 매치되는 아이템들의 짧은 리스트를 리턴한다.
    * ranking system : 검색으로 줄어든 후보 풀에서 랭킹 시스템은 모든 아이템들을 랭크한다. 그 점수들은 보통 P(y|x) (label y: 이용자 액션, x: 이용자 feature(e.g., 국가, 언어, demographics), 문맥 feature(e.g.,device, 시간, 요일), 노출 feature(e.g., app age, historical statistics of an app 를 포함)이다.  
    * 여기서는 Wide & Deep learning framework를 이용한 ranking system에 대해 주로 다룬다.
* The Wide Component
    * Figure1
    * 일반적인 선형 모델 y = w^t + b (y: 예측, x=[x1, x2,..., xd]:d개의 feature들의 벡터, w=[w1, w2, ..., wd]: 모델파라미터, b: bias)
    * 피쳐 집합은 raw하거나 변환된 입력 피쳐들을 포함한다. 
    * 가장 주요 변환 중 하나는 외적 변환(cross-product transformation)이다. 
         * (1) 수식
         * c_ki_는 i번째 피쳐가 k번째 변환의 부분이면, 1, 그렇지 않으면 0이다. 
         * 이것은 바이너리 피쳐들 사이의 상호작용을 찾고, 일반화 선형 모델에 비선형을 더한다.

* The Deep Component
    * Figure1
    * feed-forward neural network
    * 1. Dense Embeddings
        * sparse 하고 높은 차원의 범주형 피쳐들은 임베딩 벡터라 불리는 낮은 차원의 dense 실수 벡터로 변환된다.
        * 임베딩의 차원은 보통 O(10)에서 O(100)순이다.
        * 임베딩 벡터들은 랜덤하게 초기화되고, 그 값은 모델 학습을 통해 최종적인 손실함수를 최소화하도록 학습된다.
    * 2. Hidden Layers
        * 낮은 차원의 dense embedding 벡터들은 forward pass에 있는 neural network의 hidden layer로 피드된다. 
        * 각각의 히든 레이어는 다음 계산을 수행한다. (2) 수식 여기서 l은 layer number, f 는 활성함수(주로 ReLU)이다. a^(l), b^(l), W^(l)은 각각 l번째 레이어의 activation, bias, 모델 가중치이다. 
* Joint Training of Wide & Deep Model
    * Figure1
    * wide와 deep 컴퍼넌트는 예측치로서 각각의 ouput log odds의 가중합으로 결합된다. 그것은 그런 다음, joint training을 위해 하나의 공통의 로지스틱 손실 함수로 피드된다. 
    * joint training 과 앙상블의 차이 
        * 앙상블 : 개별 모델들이 서로 공유 없이 분리되어 학습되고, 각각의 예측이 훈련동안이 아닌, 추론에서만 결합된다. 
        * joint training : wide와  deep component 모두에 더하여 훈련 시간동안 계산에 넣을 가중치들도 받아들임으로써 모든 파라미터들을 동시에 최적화한다. 
        * 모델 사이즈에서도 차이가 있다. 앙상블은 훈련이 구별되므로, 합리적인 정확도를 만족시키기 위해서 개별 모델크기가 더 커질 필요가 있다. (더 많은 피쳐들과 변환), 반대로 joint training은 wide part는 full-size의 wide model에 비해 작은 수의 외적 피쳐 변환으로 deep part의 약점을 보충할 필요만 있다.
    * Wide & Deep 모델의 joint training은 미니 배치 stochastic optimization에 의해 동시에 output으로부터 wide와 deep part 기울기를 백프로퍼게이션하여 이루어진다. 
    * 이 실험에서, 모델의 wide part의 optimizer로는 L1 정규화 Follow-the-regularized-leader(FTRL) 알고리즘을, deep part로는 AdaGrad를 이용했다. 
    * logistic regression 문제를 위해, 이 모델의 예측은 다음과 같다. 수식(3), Y는 binary class label 이고, σ(.)는 원본 피쳐들 x의 외적 변환, b는 이다.  W_wide_는 모든 wide model가중치 벡터이고, W_deep_은 최종 activation인 a^(lf)에 적용된다.

## System  Implementation
app 추천 파이프라인의 3단계 : data 생성, 모델 학습, 모델 서빙
* Data Generation
    * 학습 데이터를 생성한다 : 일정 기간 내의 이용자와 앱 노출 데이터 활용. 각각의 샘플은 하나의 노출에 대응
    * label : 노출된 앱이 설치되면 1, 그렇지 않으면 0
    * vocabularies를 생성한다. 범주형 피쳐(categorical feature)를 정수 ID에 매핑한 테이블들
    * 시스템은 최소 숫자 이상 발생한 모든 string feature들에 대한 ID공간을 계산한다.
    * 연속적인 실수 피쳐들은 [0, 1]에 노말라이즈된다. 
    * 정규화된 값은....... ?
* Model Training
    * Figure 4
        * input layer는 훈련데이터와 vocabularies를 받아 레이블이 있는 sparse하거나 dense한 피쳐들을 생성한다.
        * wide component: 설치된 앱과 노출된 앱들의 크로스 곱(외적) 변환으로 구성된다.
        * deep component: 32차원의 임베딩 벡터가 각각의 categorical feature에 대해 학습된다.  
        * 모든 임베딩들을 dense feature들로 합치고, 약 1200 차원의 dense vectore가 만들어진다. 
        * 이 벡터는 3개의 ReLU 레이어와 최종적으로는 logistic output unit에 피드된다.
    * 이 모델은 5억건의 표본에서 학습되었다. 매 새로운 훈련 데이터가 있을 때마다 이 모델은 다시 학습이 필요하다. 그러나 매 시간 밑바닥부터 다시 학습하는 것은 계산 비용이 크고 데이터 도달부터 업데이트된 모델의 서빙까지 시간이 오래 걸린다. 이러한 어려움을 극복하기 위해, 이전 모델로부터 온 임베딩과 선형 모델로 새로운 모델을 초기화 하는 warm starting system 을 구현했다. 모델 server가 모델을 로딩하기 전에, 모델이 실시간 트래픽을 서브하는데 문제가 없는지 확인하기 위한 모의테스트를 한다. 경험적으로 전성검사처럼 이전 모델과 대조하여 모델 품질을 검증한다.
* Model Serving
    * 모델 학습 및 검증되면, 그것을 모델 서버에 로드한다. 
    * 각각의 요청에 대해 서버는 각 앱을 점수화하기 위해 앱 검색 시스템으로부터 앱 후보군과 이용자 feature들을 받는다.
    * 그러면, 앱은 가장 높은 점수부터 가장 낮은 것까지 랭크되고,이용자에게 이 순서로 보여준다. 
    * 이 점수들은 wide & deep model을 통과한 forward 추론을 실행하여 계산된다. 
    * 각 요청에 약 10 ms로 서브하기 위해, 싱글 배치 추천 단계에서 모든 후보 앱들을 점수화하는 대신, 더 작은 배치들을 병렬로 실행함으로써, 멀티 쓰레드 병렬처리로 성능을 최적화했다.  

## Experiment Results
실세계 추천 시스템에서 라이브 실험을 실행하고, 앱 구매와 서빙 성능 두가지 면에서 모델을 평가했다.
* App Aquisitions
    * 3주 동안 A/B 테스팅 프레임워크에서 라이브 온라인 실험을 수행했다. 
    * 대조군으로 이용자의 1%를 랜덤하게 선택하여, 이전 버전의 랭킹 모델- 많은 외적 피쳐 변환으로 매우 최적화된 wide-only logistic regression model- 에 의해 생성된 추천을 보여주었다. 
    * 실험군으로 1%의 이용자는 위와 동일 집합의 피쳐들로 훈련된 wide & deep model에 의해 생성된 추천을 제공한다. 
    * Table 1
        * Wide & Deep 모델은 앱 스토어 랜딩 페이지의 앱 구매율을  대조군에 비해 3.9%(통계적으로 매우 높게) 향상시켰다. 
        * 동일 피쳐와 뉴럴네트워크 구조로 된 deep model만 사용한 또 다른 1% 그룹과 비교했을 때에도 Wide & Deep 모델은 1% 증가로 deep-only model의 top에 올랐다. 
    * 온라인 실험 외에도 Train set과 Test set을 분리한 오프라인 holdout set에 대한 AUC를 보여준다. Wide & Deep 모델이 약간 더 높은 오프라인 AUC를 가지며, 그 영향력은 온라인 트래픽에서 더 크다. 한가지 가능한 이유는 온라인 시스템은 generalization과 memorizationd을 섞어 새로운 탐색 추천을 생성하고 새로운 이용자 피드백을 학습할 수 있는 반면 오프라인 데이터 셋에서의 노출과 레이블은 고정되어 있다는 것이다. 
* Serving Performance
    * 높은 처리량과 낮은 지연시간으로 서빙하는 것은 상용 모바일 앱스토어에서 직면하는 고 수준의 트래픽으로 어려움이 있다. 
    * 피크 트래픽에서 이 추천 서버는 초당 천만 앱을 계산한다. 
    * 싱글 쓰레드로 싱글 배치에서 모든 후보군을 스코어링 하는 것은 31ms 걸린다. 
    * 우리는 멀티 쓰레드를 구현하고, 각각의 배치를 더 작은 사이즈로 나누었다. 그것은 Table2 에서 보이듯, 클라이언트 사이드에서의 지연시간을 14ms로 현저하게 감소시켰다. 

## Related Work

## Conclusion

