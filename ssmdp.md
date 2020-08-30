다음은 논문 : [Reinforcement Learning to Rank in E-Commerce Search Engine](https://arxiv.org/pdf/1803.00710.pdf) 대한 리뷰이다. 

## Introduction
## Background
## Problem Formulation
* Search Session Modeling
검색 세션에서의 문맥 정보와 이용자 행위를 정의한다. 이는, MDP의 상태간 전환을 정의하는 기초가된다. 
1. Top K list : Lk(D, f)- 랭킹함수 f를 item set D에 적용했을 때, 상위 K개의 아이템들(I1, I2, ...., Ik)의 순차 리스트
2. Item Page : 하나의 세션동안 각각의 단계 t, 아이템 페이지 Pt 는 탑 k개의 리스트, Lk(Dt-1, at-1), 여기서 at-1은 마지막 단계(t-a)에서 랭크되지 않은 아이템들 Dt-1d에 대해, 액션 at-1을 적용한 결과. 초기에 t=0, D0=D, decision step t>=1에 대해, Dt = Dt-1-Pt (pt스텝에서 대상이었던 Dt-1 중 Pt(이미 페이지에 노출된 아이템들)을 제외한 나머지가 t+1 스텝에서의 데이터가됨. 
3. Item Page History: 검색 세션에서 , q를 입력쿼리라 하면, 초기 decision step t=0에 대해, 초기 아이템 페이지 히스토리 h0=q이다. 각각의 이후 decision step t에 대해, 아이템 페이지 히스토리 : ht = ht-1 U {Pt}이다.
4. Conversion Probability : 검색 세션의 아이템 페이지 히스토리 ht에 대해, B(ht)가 ht 관찰 후 이용자가 아이템을 구매하는 전환이벤트라 하자. b(ht)라 불리는 ht의 전환확률은 ht가 발생했을 때, B(ht)가 발생할 평균 확률이다.
5. Abandon Probability : 각각의 아이템 페이지 히스토리 ht에 대해, L(ht)는 ht를 관찰 후, 이용자가 검색 세션을 떠나는 abandon event이다. ht의 abandon확률은 l(ht)라 불리며 ht가 발생했을 때 L(ht)가 발생할 평균 확률이다. 
6. Continuing Probability : 히스토리 ht에 대해 C(ht)는 이용자가 ht 관찰 후 검색을 계속하는 continuation event이다. c(ht)는 ht 발생할 때, C(ht)가 발생할 평균 확률이다. 
* Search Session MDP
7. 위를 토대로, Markov decision process를 정의해보면, 
q는 쿼리, D는 q와 관련된 아이템의 집합, k는 한 페이지에 보여지는 아이템의 수, q,D,K에 관한 MDP는 튜플 M=<T, H, S, A, R, P>이다. T = |D|/K(최대 결정 스텝. H : 모든 가능한 아이템페이지 히스토리의 집합. S= HC U HB U HL은 상태 스페이스, A는 액션, R은 reward function, P는 state 전환 함수. 
P(C(ht), a, s') = { if s' = B(ht+1), b(ht+1), if s' = L(ht+1), l(ht+1), if s' = C(ht+1), c(ht+1)}
## Analysis of SSMDP
SSMDP가 잘 정의됨을 보여주기 위해, SSMDP에서 state들의 markov 속성을 확인하고, reward discountrate에 기반한 분석 수행에 기반하여, reward function을 제공한다.
* Markov Property
    * markov property는 MDP내에서 경험된 모든 state-action sequence에 대해, 다음과 같음을 의미한다. (즉 과거를 컴팩트하게 유지/ 요약한다는 뜻.) PR(st|s0,a0, s1,a1,..., st-1, at-1) = Pr(st|st-1, at-1)
    * search session MDP는 Markov property를 갖는다.
    * 검색세션 MDP M = <T, H, S, A, R, P>의 각 스테이트 s는 Markovian이다. 
* Reward Function
    * 온라인 LTR도메인에서, 이용자 클릭이 흔히 이용되지만, E-commerce에서는 이용자와 seller 사이의 성공적인 트랜잭션이 더 중요하다. 
    * 그러므로 reward 설정은 더 많은 성공적인 트랜잭션을 하도록 디자인된다. 
    * m(ht+1)은 ht+1의 기대 거래 가격이다.
    * R(C(ht), a, s') = {if s' = B(ht+1), m(ht+1)}, otherwise, 0)
* Discount Rate
    * discount rate는 agent의 목적함수에서 미래 reward의 중요도를 정의하는, MDP에서 중요한 파라미터이다. 
    * discount rate의 적절한 값을 찾기 위해, long-time 누적 reward를 최대화하는 목적함수가 얼마나 검색 엔진의 경제적 성능을 개선하는 목표와 관련있는지 분석한다. 
## Algorithm
* The DPG-FBE Algorithm
    * deterministic policy gradient(DPG) 알고리즘을 이용하여 학습한다. stochastic policy gradient algorithm은 특히 action의 차원이 많으면, 계산하는데 더 많은 샘플을 요구하기 때문에. 
    * 문제
    * 이 문제를 풀기 위해 reinforcement learning 접근에 기반한 모델과 유사한 방법을 이용한다. 
    * 
## Experiments
온라인 쇼핑 시뮬레이터를 구현하고, DPG-FBE와 LTR알고리즘을 테스트하는 simulated 실험과, TaoBao에 적용하는 실제 적용의 두 실험을 수행한다.
* Simulation
    * Taobao에 있는 아이템의 통계정보와 이용자 행위에 기반하여 구성한다. 
    * 랭킹 액션 하의 아이템 x의 랭킹 스코어는 두 벡터의 내적이다.
    * 드레스의 아이템 카테고리와 관련된 20개의 주요 피쳐들(가격, 품질)을 선택하고, 모든 드레스 카테고리의 아이템으로 근사된 분포로부터 샘플링된 1000개의 아이템들에 의해 item집합 D를 생성한다.
    * 하나의 검색 세션에서 각 페이지는 10개의 아이템들을 담는다.
    * 각각의 랭킹 라운드에서, 이용자는 이용자 행위 모델에 의해 시뮬레이트된 현재 아이템 페이지에서 수행한다. 
    * 각각의 가능한 이용자 수행 확률을 출력한다.
    * 하나의 검색 세션은 이용자 구입 또는 떠남으로 끝난다.
* Application