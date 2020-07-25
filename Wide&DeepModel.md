다음은 2016년 google에서 발표한 논문 : [wide & deep learning for recommender systems](https://arxiv.org/pdf/1606.07792.pdf) 대한 리뷰이다. 

## Introduction

## Recommender System Overview
### The Wide Component

### The Deep Component

### Joint Training of Wide & Deep Model

## System  Implementation
### Data Generation

### Model Training

### Model Serving

## Experiment Results
### App Aquisitions

### Serving Performance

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
