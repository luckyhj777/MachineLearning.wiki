다음은 2014년 microsoft research에서 발표한 논문 : (clsm)[http://www.iro.umontreal.ca/~lisa/pointeurs/ir0895-he-2.pdf] 대한 리뷰이다. 이미 semantic model에 대한 지식이 있다면, 또는 빠르게 clsm에 대해 알고 싶다면 배경은 건너뛰도록 한다. 

## 배경

 검색에서는 문서와 쿼리가 동일한 의미에 대해 서로 다른 어휘와 언어스타일로 표현되는 문제를 풀기 위한 여러 노력들을 기울여왔다. 쿼리와 문서를 저차원 의미 공간 상의 벡터들로 각각 표현함으로써 심지어 쿼리와 문서 사이에 공통의 텀이 없음에도 불구하고 높은 유사도를 나타낼 수 있도록 하는 모델들에 대한 연구가 이루어져왔고, 잠재적 의미를 찾는 모델의 대표적인 예가  LSA (PLSA), Latent Dirichlet Allocation (LDA), and Bi-Lingual Topic Model (BLTM) 등이다.

 최근에는 neural network를 적용한 의미 모델링(semantic modeling) 방법을 IR에 적용한 논문들이 발표되었고, Salakhutdinov와 Hinton은 딥 오토인코더 기반의 의미 해싱(semantic hashing) 방법 및 [DSSM](http://research.microsoft.com/en-us/um/people/jfgao/paper/2013/cikm2013_DSSM_fullversion.pdf)등이 제안되었다. 이러한 방법들은 쿼리와 문서에 내재한 의미 구조(semantic structure)를 찾는데 피드포워드 네트워크를 이용한다.

 그 중 오래된 의미 모델링 기법들은 차치하고, clsm과 가장 유사한 dssm을 보자. dssm은 feed-forward 뉴럴네트워크를 이용하여 쿼리나 문서의 텀 벡터를 잠재 의미 벡터(latent semantic vector)로 매핑한다 뉴럴 네트워크의 첫번째 레이어는 텀벡터(i.e., with the bag-ofwords
representation)를 letter-trigram vector로 변환한다(word hashing layer). 마지막 레이어는 의미 공간(semantic space)에 벡터 표현을 만든다. 문서 검색에서, 문서와 쿼리 사이의 관련성 점수는 다른 의미 모델들과 마찬가지로 두 벡터 사이의 유사도 점수이다. dssm과 clsm의 가장 큰 차이는 dssm은 쿼리와 문서를 bag of words로서 다루는 반면, clsm은 단어 n-gram 레벨과 문장레벨의 중요한 의미 구조를 파악하도록 설계된다는 점이다. 

 논문에서 clsm은 CNN과 같은 방법을 IR에 적용한 첫 성공적인 시도라고 주장한다. 다만 보편적인 CNN과의 주된 차이점은 convolution 연산이 letter-trigram 표현 공간에서 내재적으로 적용된다는 점이다. 

 그럼 어떻게 적용되는지 좀 더 상세하게 살펴보자.

## CLSM에 대해서

 CLSM의 아키텍쳐는 다음과 같다.  
[image1](https://cloud.githubusercontent.com/assets/22187245/21962805/cf4b690a-db71-11e6-8ee9-cd5d796a7e45.png)
