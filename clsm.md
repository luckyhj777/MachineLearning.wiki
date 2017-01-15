다음은 2014년 microsoft research에서 발표한 논문 : (clsm)[http://www.iro.umontreal.ca/~lisa/pointeurs/ir0895-he-2.pdf] 대한 리뷰이다. 이미 semantic model에 대한 지식이 있다면, 또는 빠르게 clsm에 대해 알고 싶다면 배경은 건너뛰도록 한다. 

## 배경

 검색에서는 문서와 쿼리가 동일한 의미에 대해 서로 다른 어휘와 언어스타일로 표현되는 문제를 풀기 위한 여러 노력들을 기울여왔다. 쿼리와 문서를 저차원 의미 공간 상의 벡터들로 각각 표현함으로써 심지어 쿼리와 문서 사이에 공통의 텀이 없음에도 불구하고 높은 유사도를 나타낼 수 있도록 하는 모델들에 대한 연구가 이루어져왔고, 잠재적 의미를 찾는 모델의 대표적인 예가  LSA (PLSA), Latent Dirichlet Allocation (LDA), and Bi-Lingual Topic Model (BLTM) 등이다.

 최근에는 neural network를 적용한 의미 모델링(semantic modeling) 방법을 IR에 적용한 논문들이 발표되었고, Salakhutdinov와 Hinton은 딥 오토인코더 기반의 의미 해싱(semantic hashing) 방법 및 [DSSM](http://research.microsoft.com/en-us/um/people/jfgao/paper/2013/cikm2013_DSSM_fullversion.pdf)등이 제안되었다. 이러한 방법들은 쿼리와 문서에 내재한 의미 구조(semantic structure)를 찾는데 피드포워드 네트워크를 이용한다.

 그 중 오래된 의미 모델링 기법들은 차치하고, clsm과 가장 유사한 dssm을 보자. dssm은 feed-forward 뉴럴네트워크를 이용하여 쿼리나 문서의 텀 벡터를 잠재 의미 벡터(latent semantic vector)로 매핑한다 뉴럴 네트워크의 첫번째 레이어는 텀벡터(i.e., with the bag-ofwords
representation)를 letter-trigram vector로 변환한다(word hashing layer). 마지막 레이어는 의미 공간(semantic space)에 벡터 표현을 만든다. 문서 검색에서, 문서와 쿼리 사이의 관련성 점수는 다른 의미 모델들과 마찬가지로 두 벡터 사이의 유사도 점수이다. dssm과 clsm의 가장 큰 차이는 dssm은 쿼리와 문서를 bag of words로서 다루는 반면, clsm은 단어 n-gram 레벨과 문장레벨의 중요한 의미 구조를 파악하도록 설계된다는 점이다. 

 논문에서 clsm은 CNN과 같은 방법을 IR에 적용한 첫 성공적인 시도라고 주장한다. 다만 보편적인 CNN과의 주된 차이점은 convolution 연산이 letter-trigram 표현 공간에서 내재적으로 적용된다는 점이다. 

 그럼 어떻게 적용되는지 좀 더 상세하게 살펴보자.

## CLSM에 대해서
 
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

3. 