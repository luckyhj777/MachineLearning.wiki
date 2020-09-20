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
### 학습

## Experiments
1. Datasets

2. Baselines and parameter tuning

3. Results

## Related Work

## Conclusion
