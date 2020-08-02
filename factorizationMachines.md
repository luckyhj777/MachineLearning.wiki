다음은 논문 : [Factorization Machines](https://www.csie.ntu.edu.tw/~b97053/paper/Rendle2010FM.pdf) 대한 리뷰이다. 

## Introduction

## Prediction under sparsity
* x가 매우 스파스한 문제를 풀고자 한다. 실세계에서는 큰 sparsity가 나타난다. (추천 시스템에서의 구입, 또는 텍스트 분석 등에서)
* 이러한 문제의 한 원인은 큰 범주의 다양한 도메인을 처리한다는 것이다. 
* 예 1> 영화 리뷰 시스템의 트랜젝션 데이터를 가정하자. 시스템은 이용자 u가 영화 i에 대해 특정 시간 t에 r {1,2,3,4,5}로 평점을 매긴 것을 기록한다. 
    * feature vector : 1. 액티브 유저(one-hot) 2. 액티브 아이템(one-hot) 3. 다른 영화들에 대한 이용자 평점, 합이 1로 노말라이즈됨 4. 시간, 5.이전에 마지막으로 평점을 매긴 영화 one-hot  
* FM은 SVM과 같은 일반적인 예측이며, 추천 시스템에만 제한된 것이 아닌, 어떤 실세계의 피쳐에도 적용가능하다.

## Factorization Machines
* Factorization Machine Model
    * Model : degree d=2인 fm에서 모델 파라미터는 w0, w, V를 예측한다. 여기서 V는 크기 k인 두 벡터의 내적이며, V 내의 열 vi는 k개의 요소들로 된 i번째 변수이다. k는 factorization의 차원을 정의하는 하이퍼파라미터이다.
    * 2-way FM은 변수들 사이의 single과 pairwise 관계를 찾는다. 
        * w0: global bias, w1: i번째 변수의 영향력, wi,j : i번째 변수와 j번째 변수 사이의 상관관계. 각각의 interaction에 대해, wi,j를 이용하는 대신, fm 모델은 그것을 factorizing한다. 이것이, sparsity 하에서 d>=2의 더 높은 인터렉션의 높은 품질의 파라미터 추정을 가능하게 하는 키이다.
    * 양의 매트릭스 W에 대해, k가 충분히 크면, W=V*V^t를 만족시키는 V가 존재함은 잘 알려진 사실이다. FM은 만약 충분히 큰 k가 선택되면, 어떤 인터렉션 매트릭스 W도 표현할 수 있다. 
    * 그러나, 복잡한 인터렉션을 추정할 충분한 데이터가 없으므로, 작은 k가 선택된다. 
    * k를 제한하여 FM의 효과는 더 좋은 일반화와 sparsity 하에서도 개선된 매트릭스로 이끈다. 
* Factorization Machines as Predictors
    * 
* Learning Factorization Machines
    * 선형 시간에 계산된다. 
    * 모델 파라미터인 w0, w, V는 경사하강법에 의해 효과적으로 학습될 수 있다. 
* d-way Factorization Machine

## FMs vs. SVMs
* SVM model
    * feature 공간을 더 복잡한 공간 F로 매핑한 입력 x와 모델 파라미터 w의 곱
    * 매핑은 커널과 상관이 있다. 
    * FM과 SVM의 관계를 논의한다.
    * 1) Linear kernel
    * 2) Polynomial kernel
   * SVM과 FM의 주요 차이는, parametrization이다. SVM은 모든 인터렉션 파라미터들 wi,j가 완벽하게 독립인 반면, FM은 factorize되고 그러므로 <vi, vj>와 <vi, vl>은 vi를 공유하며 상호간에 의존관계에 있다. 
* Parameter Estimation Under Sparsity
    * SVM은 매우 스파스한 문제들에 대해 성공적이지 않다. 예를들어, y(x)=w0+wu+wi라 할 때, xj는 j가 u이거나, j가 i일 때만 1이다. (변수가 i번째, 또는 u번째일 때만 1이라는 뜻) 
* Summary

## FMs vs. other factorization model

