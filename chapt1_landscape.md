# 머신러닝이란?
* 머신러닝의 정의 
    * 어떤 작업 T에 대한 컴퓨터 프로그램의 성능을 P로 측정했을 때 경험 E로 인해 성능이 향상됐다면, 이 컴퓨터 프로그램은 작업 T와 성능 측정 P에 대해 경험 E로 학습한 것이다. -톰미첼
    * Ex> 스팸 필터
        * 작업 T : 새로운 메일이 스팸인지 구분
        * 경험 E: 학습에 이용하는 training data
        * 성능 측정 P: 정확도 등.
# 왜 머신러닝을 사용하는가?
    * 전통적인 프로그래밍 방법
        * 패턴 감지, 룰 기반 등. Ex> 스팸의 경우, 빈도 수 높은 단어 등을 통해 패턴 감지하여 스팸 분류
        * 문제가 단순하지 않아 규칙이 복잡해지고, 유지보수가 어려움.
        * 수동으로 알기 어려운 패턴들(또는 insight들)이 있다. 
    * 머신러닝 기법
        * 자동으로 인식/학습한다. 
        * 정확도가 더 높다. (좋은 데이터가 있다는 가정 하에)
        * 유지보수가 쉽다.
    * 데이터마이닝 : 머신러닝 기술을 적용, 대용량의 데이터를 분석하면, 겉으로는 보이지 않던 패턴을 발견할 수 있다.
# 머신러닝의 종류
    * supervised learning/ unsupervised learning
        * supervised learning : training data에 label이 있다. 대표적인 예 > 분류, 회귀 등.
            * 알고리즘 : knn, Regression, svm, decision tree, neural network
        * unsupervised learning : training data에 label이 없다. 대표적인 예 > 클러스터링 등.
            * 알고리즘 : k-means, EM 등.
        * semi supervised learning
        * 강화학습
    * batch/ online
        * batch : 전체 데이터를 사용하여 학습한다.
        * online : 데이터를 순차적으로 한 개씩, 또는 미니배치라고 불리는 작은 단위로 학습한다. 매 학습단계가 빠르고, 비용이 적다. 
            * learning rate : 변화하는 데이터에 얼마나 빨리 적응할 것인가. 
    * 전형적인 방법
        * 데이터를 분석한다. 
        * 모델을 선택한다. 
        * 트레이닝 데이터로 모델을 훈련한다. cost function을 최소화 하는 파라미터 찾는 것이 목표. 
        * 새로운 데이터에 모델을 적용/ 예측한다.
# 머신러닝의 주요 도전 과제
    * 충분하지 않은 데이터
    * 대표성이 없는 훈련 데이터(샘플링 편향)
    * 낮은 품질의 데이터
    * 관련 없는 feature
    * overfitting/underfitting
# 테스트와 검증
    * training set/ validation set
    * 교차 검증 
# Jupyter notebook
    * https://nbviewer.jupyter.org/gist/luckyhj777/bc53701e5c0e0d21dd21257eed98be9b