https://www.tensorflow.org/tutorials/deep_cnn#model_inputs의 내용 요약
## Overview
* RGB 32x32 pixel 이미지를 10개의 카테고리로 분류하는 문제
 * airplane, automobile, bird, cat, deer, dog, frog, horse, ship, and truck.

## Goals
* 상대적으로 작은 CNN을 구축하는 것. 
* 더 크고 복잡한 모델을 위한 틀을 만드는 것
* CIFAR-10이 선택된 이유는 큰 모델들로 텐서플로의 능력을 확장하기 위한 연습을 하는데, 충분히 복잡하기 때문이다.
* 동시에, 모델은 충분히 빠르게 트레이닝될 정도로 작고, 따라서, 새로운 아이디어를 시도하고 새로운 기술로 실험할 수 있다.

## Highlights of the Tutorial
*  (convolution, Core mathematical components including convolution (wiki), rectified linear activations (wiki), max pooling (wiki) and local response normalization (Chapter 3.3 in AlexNet paper).
* 트레이닝 동안 활성화되는 네트워크의 시각화 
* 학습된 파라미터의 이동평균을 계산하고, 예측된 성능을 부스트하기 위해 평가 동안 이 평균을 이용하는 루틴
* 시간에 따라 시스템적으로 감소하는 학습률 스케쥴의 구현
* 디스크 latency와 비싼 이미지 전처리로부터 모델을 분리하기 위해 인풋데이터에 대한 큐를 프리패치

##  multi-GPU version of the model 
* 병렬적으로 다중 GPU 카드들을 트레이닝 하는 모델을 설정
* 다중 GPU 사이의 변수들을 공유하고 업데이트

## Model Architecture
* 컨볼루션과 비선형의 교차 구성하는 다중 레이어 아키텍쳐. 이러한 레이어들 뒤에 소프트맥스 분류기로 들어가는 fully connected layer가 따른다.
* 이 모델은 GPU에서 몇시간의 트레이닝 시간 내에 86% 정확도의 최고 성능을 낸다.
* 1,068,298의 학습 파라미터들이 있고, 하나의 이미지를 추론하는데 약 19.5M multiply-add 연산을 요구한다. 

## Code Organization
* cifar10_input.py	native CIFAR-10 binary file format을 읽어들인다.
* cifar10.py	CIFAR-10 모델 구축.
* cifar10_train.py	CPU 또는 GPU에서 CIFAR-10 model을 학습
* cifar10_multi_gpu_train.py 다중 GPU에서 CIFAR-10 model을 학습
* cifar10_eval.py	CIFAR-10 model의 예측 성능을 평가.

## CIFAR-10 Model

* 완전한 트레이닝 그래프는 러프하게 765개의 연산들을 담는다. 
* 그래프를 구성함으로써 가장 재사용 가능한 코드를 만들 수 있다.
 * Model inputs: inputs() and distorted_inputs() add operations that read and preprocess CIFAR images for evaluation and training, respectively.
 * Model prediction: inference() adds operations that perform inference, i.e. classification, on supplied images.
 * Model training: loss() and train() add operations that compute the loss, gradients, variable updates and visualization summaries.
 
### Model Inputs
* inputs() and distorted_inputs(): CIFAR-10 binary data files로부터 이미지 읽어들임.
* tf.FixedLengthRecordReader : 파일의 고정된 바이트 길이
* 이미지 처리는 다음과 같이 처리된다.
 * 24 x 24 pixels.
 * They are approximately whitened to make the model insensitive to dynamic range.
* 학습을 위해 데이터셋 사이즈를 작위적으로 늘리기 위한 임의왜곡
 * 랜덤하게 왼쪽에서 오른쪽으로 왜곡
 * 랜덤하게 이미지 휘도를 왜곡
 * 랜덤하게 이미지 대조 왜곡

### Model Prediction
* 예측의 logit을 계산하는 연산을 추가하는 inference() 함수에 의해 예측 구성
![image](https://user-images.githubusercontent.com/22187245/34471733-db00648a-ef93-11e7-86ed-f37d5f690438.png)
![image](https://user-images.githubusercontent.com/22187245/34471739-f8809b1a-ef93-11e7-8185-26a068b25e38.png)

### Model Training
* N-way 분류를 수행하기 위해 네트워크를 학습하는 일반적인 방법은 softmax regression이라고도 불리는 multinomial logistic regression이다. Softmax regression은 소프트맥스 비선형을 네트워크의 출력에 적용하고, 노말라이즈된 예측과 레이블의 1-hot 인코딩사이의 크로스엔트로피를 계산한다. 공식화를 위해 모든 학습된 변수들에 일반적인 가중치 디케이 loss를 적용한다. 모델의 타겟 함수는 크로스엔트로피 로스와 loss()함수에 의해 리턴되는 모든 이러한 가중치 decay 텀들의 합이다.
* The train() 함수는 그레디언트를 계산하고 학습된 변수를 업데이트함으로써 타겟함수를 최소화하는 연산을 추가한다. 이미지들의 하나의 배치에 모델을 학습하고 업데이트하기 위해 필요한 모든 계산들을 수행하는 연산을 리턴한다.

## Launching and Training the Model
python cifar10_train.py
CPU장비에서 하였으므로 min_fraction_of_examples_in_queue in cifar10_input.py.을 0.1로 수정하여 시간을 단축시켰으며, 너무 시간이 오래걸릴 것 같아 중간에 끊음.
![image](https://user-images.githubusercontent.com/22187245/34471758-486295b6-ef94-11e7-86ed-6a542fa1898b.png)
![image](https://user-images.githubusercontent.com/22187245/34471751-2c0cb716-ef94-11e7-9f32-f271fd06747e.png)
## Evaluating a Model
![image](https://user-images.githubusercontent.com/22187245/34471748-1d3881d4-ef94-11e7-846b-4c40b8589762.png)
