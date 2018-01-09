https://www.tensorflow.org/tutorials/audio_recognition의 내용 발췌 및 실행 과정
## Overview
* 10개의 다른 단어들을 인식하는 기본적인 음성인식 네트워크
* 실제 음성인식은 더 복잡하지만, 이미지를 위한 MNIST처럼 기본적인 기술들의 이해를 위한 예. 
* 1초 오디오 클립을 silence, an unknown word, "yes", "no", "up", "down", "left", "right", "on", "off", "stop", or "go"로 분류하는 모델을 만들 것이다. 이 모델은 안드로이드에서도 실행 가능할 것이다.

## 소스 구조
![image](https://user-images.githubusercontent.com/22187245/34698584-370c5878-f51c-11e7-84ee-335690a96f8e.png)
train.py
* 모델 셋팅
![image](https://user-images.githubusercontent.com/22187245/34698911-fe1dbcda-f51d-11e7-8d52-647d94c32192.png)
* 디폴트로 "conv"
![image](https://user-images.githubusercontent.com/22187245/34698955-3a41dade-f51e-11e7-81c1-c6e70c02445d.png)
model.py "모델 생성"- create_model
![image](https://user-images.githubusercontent.com/22187245/34698994-75df2f60-f51e-11e7-9df2-3d3cf3561f45.png)
![image](https://user-images.githubusercontent.com/22187245/34699044-a686a936-f51e-11e7-96eb-3c681f178f93.png)
input_data.py "입력 데이터 전처리"
![image](https://user-images.githubusercontent.com/22187245/34698839-a4bf94c4-f51d-11e7-9ffb-20aa14fc5f22.png)
input_data.py
![image](https://user-images.githubusercontent.com/22187245/34698764-398debce-f51d-11e7-8513-cab1c87c472d.png)
![image](https://user-images.githubusercontent.com/22187245/34699355-26cc5bc6-f520-11e7-9928-ae272f658edf.png)

## Training
* 깃으로 텐서플로 소스를 받아서, python tensorflow/examples/speech_commands/train.py를 실행한다.
* Speech Commands dataset를 다운로드한다. 이 데이터 셋은 사람들이 말한 30개의 다른 단어들로 된 65000개의 WAVE 오디오 파일들로 구성된다.
* 데이터는 구글에서 수집되었고, CC BY license 하에 릴리즈 되었다. 
* 다운로드가 완료되면, 다음과 같은 로깅 정보를 볼 수 있다.
 * I0730 16:53:44.766740   55030 train.py:176] Training from step: 1
I0730 16:53:47.289078   55030 train.py:217] Step #1: rate 0.001000, accuracy 7.0%, cross entropy 2.611571
 * 초기화 절차는 끝났고, 트레이닝 루프가 시작되었다는 것을 보인다. 
 * 매 트레이닝 스텝마다 정보를 출력한다. 
 * Step #1 : 트레닝 루프의 첫번째 스텝. 이 경우 총 18000번의 스텝이 있다. 
 * rate 0.001000 은 학습률이다. 네트워크의 가중치 업데이트의 속도를 조절하기 위함이며, 0.001은 상대적으로 높은 수이지만, 나중에는 10배 감소한 0.0001이 될 것이다.
 * accuracy 7.0%는 얼마나 많은 클래스들이 트레이닝 스텝에서 올바르게 예측되었는가이다. 이 값은 자주 변동할 것이지만, 훈련진행동안 평균적으로 증가한다. 모델은 숫자들의 배열을 출력하며, 각각의 숫자는 각 레이블에 대한 것으로, 입력이 그 클래스가 되는 예측된 가능도(우도)이다. 예측 레이블은 가장 높은 점수를 갖는 entry를 선택함으로써 얻는다. 그 점수는 0에서 1 사이이며, 더 높은 값은 결과에 대한 더 높은 신뢰값을 표현한다.
 * cross entropy 2.611571는 loss function이다. 이 점수는 현재 트레이닝 실행의 벡터를 올바른 레이블과 비교하여 얻으며, 훈련동안 감소하는 경향을 보여야 한다.
* 100번의 스텝 이후에 다음과 같은 선이 보인다. 
 * I0730 16:54:41.813438 55030 train.py:252] Saving to "/tmp/speech_commands_train/conv.ckpt-100"
 * 이것은 현재 훈련된 웨이트를 checkpoint파일로 저장한다. 만약 훈련 스크립트가 중간에 중지 되었다면, 마지막 저장된 체크포인트를 찾아서  --start_checkpoint=/tmp/speech_commands_train/conv.ckpt-100로 명령어 라인의 아규먼트로 넣어 해당 포인트에서부터 시작할 수 있다.

## Confusion Matrix
* 400번 이후에 아래와 같은 정보를 볼 수 있다.
 * I0730 16:57:38.073667   55030 train.py:243] Confusion Matrix:
 [[258   0   0   0   0   0   0   0   0   0   0   0]
 [  7   6  26  94   7  49   1  15  40   2   0  11]
 [ 10   1 107  80  13  22   0  13  10   1   0   4]
 [  1   3  16 163   6  48   0   5  10   1   0  17]
 [ 15   1  17 114  55  13   0   9  22   5   0   9]
 [  1   1   6  97   3  87   1  12  46   0   0  10]
 [  8   6  86  84  13  24   1   9   9   1   0   6]
 [  9   3  32 112   9  26   1  36  19   0   0   9]
 [  8   2  12  94   9  52   0   6  72   0   0   2]
 [ 16   1  39  74  29  42   0   6  37   9   0   3]
 [ 15   6  17  71  50  37   0   6  32   2   1   9]
 [ 11   1   6 151   5  42   0   8  16   0   0  20]]
 * 첫번째 섹션은 Confusion Matrix 이다. 의미하는 바를 이해하기 위해, 우선 이용되는 레이블을 알 필요가 있으며, 이 경우엔 "silence", "unknown", "yes", "no", "up", "down", "left", "right", "on", "off", "stop", and "go"이다. 각각의 열은 각각의 레이블로 예측되었던 샘플들의 집합을 나타낸다. 그러므로 첫번째 열은 silence로 예측된 모든 클립들을 표현한다. 두번째는 unknown, 세번째는 yes 등이다. 
각각의 행은 올바른 레이블들로 클립들을 표현한다. 첫번째 행은 silence였던 모든 클립들이다. 두번째 클립은 unknown words, 세번째는 yes 등이다.

 * 이 매트릭스는 하나의 정확도 점수보다 더 유용하다. 왜냐하면, 네트워크가 어떤 오류가 있는지의 좋은 서머리를 제공하기 떄문이다. 예를들어, 첫번째 row는 첫번째를 제외하면 모든 엔트리 들이 0이다. 첫번째 row는 실제 silence였던 모든 클립들이며, 이것은 그들 중 어떤 것도 다른 단어들로 잘못 레이블되지 않았음을 의미한다.그러므로 silence에 대해서는 false negative가 없다고 말한다. 이것으로 단어들로부터 silence를 구별해내는 것은 꽤 잘 되는 것을 알 수 있다. 
 
 * 만약 첫번째 열을 본다면, 0이 없는 값이 많음을 알 수 있다. silence로 예측된 모든 클립들을 표현하며, 그러므로 첫번째 셀을 제외한 나머지 양수들은 에러이다. 이것은 실제로 말한 단어들의 클립들이 silence로 실제 예측되었음을 의미하며 flase positives가 꽤 있다는 것을 알 수 있다.

 * 완벽한 모델이라면 confusion matrix의 모든 엔트리들이 대각선이외에는 0이어야한다. 패턴으로부터 분산들을 찍어보는 것은 어떻게 모델이 가장 쉽게 혼동되는지 보인다. 문제를 식별했다면, 더 많은 데이터를 추가하거나, 카테고리들을 지워 해결할 수 있다.

## Validation
* confusion matrix 이후, 다음과 같은 라인을 볼 수 있다. 
 * I0730 16:57:38.073777 55030 train.py:245] Step 400: Validation accuracy = 26.3% (N=3093)
* 3개의 카테고리로 데이터를 분리하기에 좋은 예제이다. 가장 많은 양 (이 경우에 80% 정도, training)는 네트워크를 훈련하는데 이용하고, 더 작은 셋은 (여기서는 10%, validation)는 훈련 동안 정확도를 평가하는데 남겨두며, 나머지 셋은 (마지막 10%, test)는 트레이닝 완료 후 정확도를 평가하는데 이용한다.
* 이렇게 검증 셋을 분리함으로써, 이전에 모델이 보지 못한 데이터로 모델이 잘 동작할 수 있도록 하기 위함이다. 테스팅 셋은 추가적인 보호 장치이다. 
* 트레이닝 스크립트는 자동으로 3개의 카테고리로 분리하고, 위의 로깅 라인은 검증 셋에서 실행할 때 모델의 정확도를 보인다. 이상적으로 이것은 학습 정확도와 가까워야한다. 만약 훈련 정확도가 증가하는데 검증에서 그렇지 않다면 오버피팅이 발생하고 있다는 의미이며 모델은 트레이닝 클립들에 대해서만 학습한 것이고, 일반화된을 학습하지는 않고 있다는 신호이다.

## Tensorboard
* tensorboard --logdir /tmp/retrain_logs
* http://localhost:6006/#scalars&run=train&runSelectionState=eyJ0cmFpbiI6dHJ1ZSwidmFsaWRhdGlvbiI6dHJ1ZX0%3D

## Training Finished
* 트레이닝 몇시간 후, 스크립트는 총 18,000 스텝을 실행하고, 최종 confusion matrix를 출력할 것이다. 디폴트 셋팅으로 정확도는 85~90% 사이이다. 

## Model 결과
* 음성인식은 모바일 디바이스에서 유용하므로 그러한 플랫폼에서 동작할 수 있는 압축된 포맷으로 익스포트하고, 다음 명령을 실행한다.
python tensorflow/examples/speech_commands/freeze.py \
--start_checkpoint=/tmp/speech_commands_train/conv.ckpt-18000 \
--output_file=/tmp/my_frozen_graph.pb
* 프리징한 모델이 생성되면, label_wav.py로 테스트가능하다.
python tensorflow/examples/speech_commands/label_wav.py \
--graph=/tmp/my_frozen_graph.pb \
--labels=/tmp/speech_commands_train/conv_labels.txt \
--wav=/tmp/speech_dataset/left/a5d485dc_nohash_0.wav

## How does this Model Work?
 Convolutional Neural Networks for Small-footprint Keyword Spotting (http://www.isca-speech.org/archive/interspeech_2015/papers/i15_1478.pdf) 논문 기반이며, 최신 기술에 비해 비교적 간단하고 훈련이 빠르다.
Convolution network에 기반하며, 오디오는 시간에 따른 1차원의 연속적인 신호이다. 
우리는 그러한 문제를 적절한 시간의 윈도우를 정의하고 윈도우의 오디오 신호를 이미지로 변환하는 이슈로 풀어낸다. 이것은 들어오는 오디오 샘플들을 작은 밀리세컨드의 짧은 세그먼트들로 그루핑하고 밴드 집합에서의 주파수 강도를 계산함으로써 해결한다. 세그멘트로부터 주파수 강도들의 각 집합은 숫자들의 벡터로서 처리되고, 2차원 배열로 형식화되기 위해, 시간에 위치된다. 이러한 값들의 배열은 단일 채널 이미지처럼 처리된다. 만약 오디오 샘플이 생성하는 이미지를 보려면, `wav_to_spectrogram tool을 실행하면 된다.
 텐서플로의 메모리 순서 때문에, 이 이미지에서의 시간은 일반적으로 스펙트로그램의 컨벤션에서 왼쪽에서 오른쪽으로 증가하는 것과는 달리 위에서 아래로 증가하고, 주파수는 왼쪽에서 오른쪽으로 증가한다. 떨어져있는 부분들을 볼 수 있는데, 첫번째 음절 "Ha"가 "ppy"와 떨어져있음을 알 수 있다. 사람의 귀는 주파수에 더 민감하기 때문에 음성인식에서는 전통적으로 MFCC( Mel-Frequency Cepstral Coefficients)의 집합으로 바꾼 표현으로 처리한다. 이 역시 이차원이며, 하나의 이미지로 처리될 수 있다. 만약 일반적인 사운드를 타겟팅하고 있다면, 이러한 스텝을 스킵하고, 직접 spectrograms을 이용해도 된다.

이러한 처리 스텝에 의해 만들어진 이미지는 끝에 Fully-connected layer가 있는 멀티 레이어 CNN에 피드되며,tensorflow/examples/speech_commands/models.py에 정의된다.

## 바젤 맥 환경 설치 
* https://docs.bazel.build/versions/master/install-os-x.html (jdk8설치 후 바젤 설치)
* bazel run tensorflow/examples/wav_to_spectrogram:wav_to_spectrogram -- \
--input_wav=/tmp/speech_dataset/happy/ab00c4b2_nohash_0.wav \
--output_png=/tmp/spectrogram.png 
* 위의 명령어 실행시, 에러가 나면, 위치를 바꿔 실행한다.
cd tensorflow
bazel run examples/wav_to_spectrogram:wav_to_spectrogram -- --input_wav=/tmp/speech_dataset/happy/ab00c4b2_nohash_0.wav --output_png=/tmp/spectrogram.png
* build에러가 나서, git pull받은 후 다시 위의 명령어 실행.
* 바젤이란?
 * 구글에서 개발한 빌드도구로서, 어떤 사이즈의 소프트웨어든 안정적이고 빠르게 빌드하는 빌드 도구. 양이 많거나 여러가지 언어를 컴파일하는 프로젝트, 다양한 플랫폼을 설치해야하는 프로젝트에 유용하다.
 * 텐서플로는 여러 언어를 사용하고 있고, 훈련된 데이터 그래프가 무겁기 때문에 데모 빌드를 위해서는 바젤을 사용한다.