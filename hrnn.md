다음은 : [Personalizing Session-based Recommendations with Hierarchical Recurrent Neural Networks](https://arxiv.org/pdf/1706.04148.pdf) 대한 리뷰이다. 

## Introduction

## Related Work

## Model
1. Session-based Recurrent Neural Network
하나의 GRU 레이어에 기반한 RNN, 세션 내의 사용자 상호작용을 모델링. 
RNN은 세션에 있는 현재 아이템 ID을 인풋으로 받고, 세션에 다음 아이템이 될 가능성(likelihood)를 표현한 각각의 아이템에 대한 점수를 출력한다.
최종적으로 각각의 세션에 대해, RNN은 세션 레벨의 표현을 계산한다. 
S(m) = {i(m,1), i(m,2), ..., i(m, Nm)}
s(m, n) = GRU(ses)(i(m, n), s(m, n-1)), n=1, ..., i(m), N(m), s(m,n)은 스텝 n에 대한 히든 스테이트, s(m,0)=0, i(m,n): 현재 아이템 아이디에 대한 one-hot 벡터
RNN의 출력은 세션 내의 다음 아이템이 될 가능성을 나타내는 카탈로그 모든 아이템에 대한 점수 r(m,n),  
r(m, n) = g(s(m,n)), n=1,..., N(m-1)
여기서 g()는 비선형 함수.
2. Personalized Session-based Hierarchical Recurrent Neural Network
HRNN모델은 RNN의 상위에 설계한다. 
1) 이용자 세션 사이의 정보를 모델링하고 이용자 관심의 시간에 따른 진화를 트래킹하는 추가적인 GRU 레이어를 추가한다.
2) 효율적인 훈련을 위해, 강력한 이용자 병렬의 미니배치 매커니즘을 이용한다.
### 아키텍쳐
세션 레벨의 GRU 이외에, HRNN모델은 세션 사이의 이용자 행위를 모델링하기 위해 하나의 user-level GRU를 추가한다.
매 스텝에서 추천은 세션 레벨 GRU에 의해 만들어진다.
그러나 한 세션이 끝날 때, 이용자 표현은 업데이트된다. 
새로운 세션이 시작될 때, 이용자 레벨 GRU의 히든 state가 세션 레벨 GRU를 초기화하는데 이용되고, 선택적으로 세션 레벨 GRU에 입력으로 전파된다.
* Equation(3) 이용자 레벨 표현은 다음과 같이 업데이트 된다. 
* c(m) = GRU-user(s(m), c(m-1)), m=1,..., M(u), c(0)=0   

이용자 레벨 GRU의 인풋은 세션 레벨 GRU의 마지막 히든 스테이트와 연결된다. 
이러한 방식으로, 이용자 레벨 GRU는 세션 사이의 이용자 변화를 트래킹하고, 다이나믹한 이용자 관심을 원활하게 모델링한다. 
이용자 레벨 표현은 세션 레벨 GRU의 히든 스테이트를 초기화할 때 이용된다. 
* Equation(4) cm에 대해, 세션 레벨 GRU의 초기 히든 스테이트 
s(m+1),0 = tanh(w(init)c(m) + b(init))
이러한 방식으로 이전 세션의 이용자 선호과 관련한 정보가 세션레벨로 전달된다.
* 세션 레벨 표현들은 다음과 같이 업데이트 된다.
* s(m_1, n) = GRU(ses)(i(m_1), n, s(m+1,n-1)[,c(m)]), n=1,...N(m+1)-1
모델은 백프로퍼게이션을 이용하여 end-to-end로 훈련된다. 
GRU(user)의 가중치는 세션들 사이에서만 업데이트된다. 
반면, 이용자 표현이 GRU(ses)의 인풋으로 전파될 때, GRU(user)의 가중치는 c(m)이 고정되더라도 세션들내에서 업데이트된다.

* HRNN init: c(m)이 다음 세션의 표현을 초기화할 때만 이용된다.
* HRNN All: c(m)이 초기화에 이용되고, 다음 세션의 각 스텝에서 입력으로 전파됨.

이 둘은 서로다른 결과를 리드할 수 있다.
### 학습
이용자로 세션들을 그룹핑하고, 타임 스탬프로 각 그룹내의 세션 이벤트를 정렬한다. 
이용자들을 랜덤하게 정렬한다. 
첫번째 이터레이션에서, 첫 B 이용자들의 첫 세션의 첫 아이템은 HRNN에 입력을 구성한다. 
각 세션 두번째 아이템은 출력을 구성한다. 
그 출력은 다음 이터레이션의 입력으로 이용된다. 
미니배치의 한 세션이 끝날 때, GRU(user)의 히든 스테이트를 초기화하기 위해 Equation(3)이 이용되고, 출현하는 세션에 대한 GRU(ses)의 히든 스테이트를 초기화하기 위해 Equation(4)가 이용된다.
이용자가 완벽하게 처리 되어질 때, GRU(user) 과 GRU(ses)의 히든 스테이트는 미니배치의 플레이스에 있는 다음 이용자가 입력된다.

## Experiments
1. Datasets
2. Baselines and parameter tuning
PPOP, Item-KNN, RNN, RNN Concat과 비교. 
3. Results
## Related Work

## Conclusion
