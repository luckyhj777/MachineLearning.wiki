다음은 2016년 google에서 발표한 논문 : [wide & deep learning for recommender systems](https://arxiv.org/pdf/1606.07792.pdf) 대한 리뷰이다. 

## Introduction

## Recommender System Overview
* Figure 2
    * 다양한 이용자와 문맥적특성을 포함할 수 있는 쿼리가 앱 스토어에 이용자가 방문할 때, 생성된다. 추천시스템은 이용자가 클릭이나 구매와 같은 확실한 액션을 수행할 수 있는 앱들의 리스트를 리턴한다. 질의, 노출과 함께 이러한 이용자 액션들은 learner를 위한 학습 데이터로서 로그들에 저장된다.
    * db에 백만 이상의 앱들이 있기 때문에 지연시간 요구사항(주로 (10)milliseconds)내에 모든 쿼리에 대해 철저하게 모든 앱을 스코어링하는 것은 다루기 힘들다. 
    * 그러므로 쿼리를 받아들이는 첫번째 스텝은 검색이다. 검색 시스템은 여러 시그널들을 이용하여 쿼리와 가장 잘 매치되는 아이템들의 짧은 리스트를 리턴한다.  
* The Wide Component

* The Deep Component

* Joint Training of Wide & Deep Model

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
    * 높은 처리량과 낮은 지연시간으로 서빙하는 것은 상용 모바일 앱스토어에서 직면하는 고 수준의 트래픽ㅇ으로 어려움이 있다. 
    * 피크 트래픽에서 이 추천 서버는 초당 천만 앱을 계산한다. 
    * 싱글 쓰레드로 싱글 배치에서 모든 후보군을 스코어링 하는 것은 31ms 걸린다. 
    * 우리는 멀티 쓰레드를 구현하고, 각각의 배치를 더 작은 사이즈로 나누었다. 그것은 Table2 에서 보이듯, 클라이언트 사이드에서의 지연시간을 14ms로 현저하게 감소시켰다. 

## Related Work

## Conclusion
 
 clsm 아키텍쳐를 보자. 

![](https://cloud.githubusercontent.com/assets/22187245/21962805/cf4b690a-db71-11e6-8ee9-cd5d796a7e45.png)

** 피드 포워드 단계에서 아래와 같은 순서로 진행된다 **

1. 쿼리/문서 --> word-n-gram layer (by sliding window)
    * 입력된 단어 시퀀스(여기에서는 쿼리와 문서)는 고정된 크기의 window에 의해 슬라이딩 되며 n-gram 레이어를 얻는다. 그림에서의 window 크기는 3이므로 3-gram 레이어를 얻는다.
   
2. word-n-gram layer --> letter-trigram layer (by Word hashing method)
    * 변환 목적 : 개별 단어 w를 one-hot 벡터로 나타낼 수도 있지만 사전 크기 만큼의 차원이 요구되므로 비효율적이다. 영어 뿐 아니라 어떤 언어라도 단어 단위가 되면 그 크기가 극단적으로 증가할 수 있지만 문자 단위의 letter-trigram은 한정된 크기를 갖는다. 
    * dssm과 동일하게 word hashing 방법을 이용한다. 
        * ex> 단어 boy는 다음의 세그멘트로 쪼개질 수 있다. 
            * (#-b-o, b-o-y, o-y-#)
            * 이것을 벡터로 표현하면, ![](https://cloud.githubusercontent.com/assets/22187245/21962808/d8bdace6-db71-11e6-9eee-cfd55ee64526.png)
        * 여기서 the letter-trigram matrix Wf는 단어를 letter-trigram count vector로 변환하는 매트릭스이므로 학습이 필요 없다. 
        * letter-trigram count vector는 한정된 크기의 벡터이며, 훈련데이터에서 보지 못한 새로운 단어에 대해서도 표현가능하다.
        * word-n-gram은 각 텀에 대한 letter-trigram 벡터를 이어붙여 아래와 같이 표현할 수 있다. 
            * 여기서 n = 2d+1 (n은 윈도우 크기)
            * t번째 word-n-gram ![](https://cloud.githubusercontent.com/assets/22187245/21962811/ded061f0-db71-11e6-9da4-cd324c1a1608.png)
    * 실험에서는 training set에서 관찰된 30K의 유니크한 letter-trigram으로 표현하였다. 따라서 letter-trigram 레이어의 차원은 n x 30K인데 여기서 윈도우의 크기 n은 3이므로 90K가 된다. (위 아키텍쳐를 보자)

3. letter-trigram layer --> convolutional layer (by convolution Matrix)
    * contexual feature를 찾는다. 
    * t-번째 word-n-gram에 대해, 
       ![](https://cloud.githubusercontent.com/assets/22187245/21962817/ec1765ca-db71-11e6-998e-ae9c4ffcf025.png)
       ![](https://cloud.githubusercontent.com/assets/22187245/21962818/f249701e-db71-11e6-975f-36c97abd0715.png)
    * 모든 word-n-gram에 대해서 Wc는 공유한다. 
    * 출력은 입력단어 sequence에 비례한 feature들의 가변길이 sequence이다.
    * 문맥 내의 단어들은 convolutional layer를 통해, 의미적으로 유사하면 서로 가까운 벡터로 투사된다. 아래의 예를 보자. 
       ![](https://cloud.githubusercontent.com/assets/22187245/21962820/fb288404-db71-11e6-8f87-aa6dde3930df.png)
        microsoft office software와 다른 context 에 있는 "office" 벡터 사이의 cosine similarity를 구하면, 소프트웨어 관련은 높지만 working space관련 office는 낮은 유사도를 나타낸다.
    * 각각의, word-n-gram에 대한 local feature들을 구한다. 

4. convolutional layer --> Max-Pooling layer (by max pooling) 
    * 지금까지는 local feature들을 구하는 과정이었다면 이제는 global feature를 구한다. 즉 문장레벨의 semantic feature를 모델링한다.
    * ![](https://cloud.githubusercontent.com/assets/22187245/21962822/03217ad0-db72-11e6-83d5-9219cf85cdab.png)
    * Convolutional layer에서 구한 local feature들은 입력 sequence의 길이에 따라 변한다. 따라서 입력 sequence의 길이와 상관없는 고정길이의 문장레벨 feature들을 얻기위해 local feature들을 합할 필요가 있다. 
    * 많은 단어들이 문장의 semantic에 영향을 주는 것은 아니므로, 중요하지 않은 local feature들은 숨길 필요가 있고, 유용한, 좋은 feature들만 Global feature에 유지하길 원하므로, Max-Pooling을 수행한다. 
    * Max-Pooling : 모든 로컬 word n-gram feature들에서 가장 높은 뉴런 활성화 값만 선택한다.
5. Max-Pooling layer --> Semantic layer (by semantic matrix)
    * ![](https://cloud.githubusercontent.com/assets/22187245/21962832/2553adb2-db72-11e6-87c1-02689d44a6e9.png)
     y: L 차원의 lateng semantic 공간의 문서 또는 쿼리의 벡터 표현
     Ws : Semantic projection matrix
     v : Global feature vector
6. IR에서는 쿼리와 문서의 관련성을 아래와 같이 계산할 수 있다.
    * ![](https://cloud.githubusercontent.com/assets/22187245/21962834/30217364-db72-11e6-9397-7e8a0230f7f8.png)
    

## IR을 위해, CLSM 학습하기.
 
CLSM의 훈련 데이터는 상용 검색 엔진에 의해 로깅되는 clickthrough 데이터이다. 
Clickthrough 데이터는 쿼리와 클릭된 문서로 구성된다. 
가정 : 쿼리는 쿼리에 대해 클릭된 문서와 관련성이 높다.
방법 : 쿼리가 주어졌을 때, 클릭된 문서와의 **semantic relevance score**를 최대화 하는 방법으로 트레이닝한다.   

* **semantic relevance score** 구하기
    * 쿼리와 긍정적인 문서 사이의 **semantic relevance score**는 쿼리가 주어졌을 때, softmax를 통한 주어진 쿼리에 대한 문서의 사후확률로 구할 수 있다.
    * ![](https://cloud.githubusercontent.com/assets/22187245/21962838/3eb17ad2-db72-11e6-9972-d98c153c74ec.png)
        *  감마는 smoothing factor 
        *  D는 랭크 되기 위한 후보 문서들의 집합 
        *  각각의 (query, clicked-document)에 대해, (Q, D+)는 각각 Q가 쿼리, D+가 클릭된 문서이며, D는 D+와 j개의 랜덤하게 선택된 클릭이 일어나지 않은 문서를 포함한다. 
    * 모델 파라미터들은 트레이닝 셋에 대해서 쿼리가 주어졌을 때, 클릭 문서들의 likelihood를 최대화 하는 방향으로 학습되며 이것은 아래의 loss fuction을 최소화하는 것과 같다.
        * ![](https://cloud.githubusercontent.com/assets/22187245/21962839/44aac448-db72-11e6-9971-ad290e217f60.png)
