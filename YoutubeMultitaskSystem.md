다음은 논문 : [Youtube Multitask System](https://daiwk.github.io/assets/youtube-multitask.pdf) 대한 리뷰이다. 

## Introduction
## Problem Description
* Candidate Generation
* Ranking
## Model Architecture
* System Overview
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
