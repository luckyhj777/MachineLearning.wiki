* 아래는 https://www.tensorflow.org/get_started/mnist/pros의 내용이다.
* 이 튜토리얼에서 깊은 합성곱 mnist 분류기를 만듦으로서, Tensorflow 모델의 블록들을 만드는 기본을 학습한다. 
* https://github.com/tensorflow/tensorflow/blob/r1.4/tensorflow/examples/tutorials/mnist/mnist_deep.py 의 코드 설명이다.
# Tutorial 내용
*  이미지 모든 픽셀을 보는 것에 기반하여 mnist 숫자를 인지하는 모델인 softmax regression을 만든다.
* 텐서플로를 이용하여, 모델을 학습한다. Use Tensorflow to train the model to recognize digits by having it "look" at thousands of examples (and run our first Tensorflow session to do so)
* 모델 정확도를 측정한다.
* 결과를 개선하기 위해, multilayer convolutional neural network 를 테스트한다.

# iPython notebook
* https://gist.github.com/luckyhj777/c70e6ccd267ba1af69903b10545227e4