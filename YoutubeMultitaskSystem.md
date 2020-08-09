다음은 논문 : [Youtube Multitask System](https://daiwk.github.io/assets/youtube-multitask.pdf) 대한 리뷰이다. 

## Introduction
## Problem Description
* Candidate Generation
    * 우리의 영상 추천 시스템은 쿼리 영상과 후보 영상의 유사도 부분을 캡쳐하는 다중 후보 생성 알고리즘을 이용한다. 예를들어, 어떤 알고리즘은 쿼리 영상의 토픽에 매칭되는 후보를 생성하고, 다른 알고리즘은 쿼리 영상과 자주 보여진 빈도 기반으로 후보영상을 생성한다. 주어진 이용자 기록에 기반하여, 개인화된 후보를 생성하는 것과 비슷한 시퀀스 모델을 수행한다. 또한 문백 기반의 높은 리콜 관련 후보들을 생성하기 위한 기법도 이용한다. 마지막으로 모든 후보들은 풀링되어, 잠재적으로 랭킹시스템에 의해 계산된다.
* Ranking
    * 랭킹 시스템은 수백개의 랭킹 리스트를 생성한다. 대다수의 아이템들을 필터링하고 오직 관련있는 것만 취하는 후보군 생성과는 달리 랭킹 시스템은 이용자에게 가장 높은 활용도를 갖는 아이템들을 상위에 보여주기 위해, 랭크된 리스트를 제공한다. 그러므로 우리는 랭킹 시스템에서 뉴럴넷 아키텍쳐를 이용한 가장 진보된 머신러닝 기술을 적용한다. 

## Model Architecture
Multi-gate Mixture-of-Experts(MMoE) 라 불리는 최신 멀티 태스크 학슴 모델 아키텍쳐를 적용하고 확장한다. 또한 MMoE와 shallow tower를 결합하여 학습한다. 또한 선택 bias, 특히 학습데이터에서 포지션 바이어스를 어떻게 줄이는지 보인다. 
* System Overview
    * 두가지 유형의 이용자 피드백으로부터 학습한다. 1) 인게이지먼트(클릭, 워치), 2) 만족도(likes, dismissals)
    * 각 후보군에 대해, 랭킹시스템은 이용자 피쳐, 쿼리와 컨텍스트를 입력으로 이용하고, 다중 이용자 행위를 예측하기 위해 학습한다.
    * 러닝 투 랭크를 적용한다. 다중 타겟에 대해 분류 문제와 회귀 분제의 결합으로 우리의 랭킹 문제를 모델링한다.
    * 주어진 쿼리, 후보군, 컨텍스트에 대해, 랭킹 모델은 이용자가 클릭, 워치, likes, dismissals의 액션을 취할 확률을 예측한다.
    * pair-wise와 list-wise는 추천 다양성을 증가시키지만, 여기서는 point-wise 랭킹을 통해 간단하고 효율적으로 많은 후보군에 적용한다.
* Ranking Objectives
* Modeling Task Relations and Conflicts with Multi-gate Mixture-of-Experts
* Modeling and Removing Position and Selection Biases
## Experiment Results
유튜브에서, 다음 볼 영화를 추천하는데 제안한 랭킹 시스템을 실험했다. 
유튜브는 매달 19억의 액티브 유저가 있는 가장 큰 영상 공유 플랫폼이다.  
* Experiment Setup
    * 랭킹시스템은 다양한 후보 생성 알고리즘들로부터 몇백개의 후보군을 입력받는다. 텐서플로를 이용하여, 훈련을 설계하고, 모델을 서빙한다. 
    * 제안된 모델과 베이스 모델을 순차적으로 학습한다. 이렇게 함으로써 우리의 모델을 가장 최신 데이터에 적용한다. 
    * 오프라인 실험에서는 분류의 AUC와 regression의 squared error를 모니터한다.  라이브 실험에서는 학습률 과 같은 하이버 파라미터를 튜닝하기 위해 오프라인과 라이브 매트릭스를 모두 이용한다. 유튜브에서 소비한 시간, 만족도 매트릭스 와 같은 다양한 인게이지먼트 매트릭스를 조사한다. 라이브 매트릭스에 더하여, 유튜브는 초당 잠재적으로 엄청난 양의 쿼리에 응답해야하므로 서빙시간동안 모델의 계산 비용을 함께 주의한다. 
* Multitask Ranking with MMoE
멀티태스크 랭킹에 MMoE를 적용하여 성능을 평가하기 위해, 베이스라인 모델과 라이브 실험 수행을 비교한다.
    * baseline : shared bottom model architecture를 이용. 프록시로서 각 모델 아키텍쳐 내의 곱의 수에 의해 모델 복잡도가 측정되며, 이것이 모델 서빙의 주요 계산 비용이 된다.
    * live experiment : 추천 영상을 보는데 소비한 유저 시간을 포착한 인게이지먼트 메트릭스와 평점으로 이용자 서베이 응답을 포착한 만족도 매트릭스를 모두 이용한다. 4 또는 8개의 expert에 대해, 베이스 모델과 비교하며, 동일한 모델 복잡도를 이용하는 것을 보인다. 결과는 MMoE가 두 매트릭스에서 매우 개선됨을 볼 수 있다.
    * gating network distribution
    * gating network stability
* Modeling and Reducing Position Bias
* Discussion
