* 아래는 https://www.tensorflow.org/get_started/mnist/beginners의 내용이다.
* MNIST는 수동으로 쓰여진 숫자들이다.
* https://github.com/tensorflow/tensorflow/blob/r1.4/tensorflow/examples/tutorials/mnist/mnist_softmax.py 의 코드 설명이다.
# Tutorial 내용
* MNIST data와 softmax regressions
* 이미지의 모든 픽셀을 보는 것에 기반하여, 숫자를 인지하는 모델, 즉 함수를 만든다.
* 텐서플로를 이용하여, 수천개의 데이터를 '봄'으로써 숫자를 인식하는 모델을 학습한다.
* 테스트 데이터로 모델 정확도를 체크한다.

# The MNIST Data
* 각 이미지는 28X28 픽셀들이다. 이것을 큰 배열로 변경한다. 그리고 이것을 28x28 = 784 벡터로 flatten한다.
* 데이터를 flatten하는 것은 2D 구조를 버리는 일이지만, 그건  softmax regression과 같은 간단한 알고리즘에서 고려하지 않을 것이다.
* mnist.train.images는 [55000, 784] 형태의 텐서이다. 첫번째 차원은 이미지들 목록의 인덱스. 두번째 차원은 각각의 픽셀의 인덱스이다.
* 텐서의 각 엔트리는 0에서 1 사이이다.
* MNIST의 각 이미지는 0-9 사이의 숫자에 대응한다. 여기서는 레이블을 "one-hot vector로 변환한다. 예를들어 3은 [0,0,0,1,0,0,0,0,0,0].

# Softmax Regressions
* image를 보고, 각각의 숫자가 될 확률을 얻길 원한다.
* softmax regression은 자연스럽고 간단한 모델이다. 확률을 할당하길 원한다면 소프트맥스는 합이 1이되는 0에서 1사이의 값들의 목록을 주기 때문에 소프트맥스는 그러한 일들을 할 수가 있다. 더 복잡한 모델에서는 마지막 단계에 소프트맥스 레이어가 있을 것이다.
* softmax regression은 두 단계로 이루어진다.
 * 클래스들에 있을 입력의 근거를 추가한다
  * 이미지가 특정클래스에 있을 근거를 계산하기 위해, 픽셀 intensities의 가중합을 한다.
 * 그 근거를 확률로 변환한다.
 
# iPython Notebook
* https://gist.github.com/luckyhj777/5a4f67151e456ce3cdd112dd7accda3b