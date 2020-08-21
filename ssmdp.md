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
## Analysis of SSMDP
* Markov Property
* Reward Function
* Discount Rate
## Algorithm
* The DPG-FBE Algorithm
## Experiments