다음은 Blog: (RECURRENT NEURAL NETWORKS TUTORIAL, PART 1 – INTRODUCTION TO RNNS)[http://www.wildml.com/2015/09/recurrent-neural-networks-tutorial-part-1-introduction-to-rnns/] 대한 리뷰이다. 

## RNN
RECURRENT NEURAL NETWORKS(RNN)은 NLP에서 좋은 결과를 보장한다. 
이 튜토리얼은 RNN의 동작과 구현 방법에 대해서 여러 파트에 걸쳐 설명한다. 
1. RNN의 소개
2. Python과 Theano를 이용한 RNN 구현
3. Backpropagation Through Time (BPTT) algorithm에 대한 이해와 gradient의 vanishing 문제.
4. GRU/LSTM RNN의 구현

## RNN이란?
RNN의 기본 아이디어는 시퀀셜 정보를 이용하는 것이다. 전통적인 뉴럴넷은 모든 입력이 서로 독립이다. 
그러나, 많은 경우, 이것은 좋지 않다. 만약 문장에서 다음 단어를 예측하고자 한다면, 전에 어떤 단어들이 있었는지를 아는 것이 더 낫다. 
RNN은 recurrent라고 불리는데, 그 이유는 이전의 계산들에 기반한 아웃풋으로 시퀀스의 모든 엘리먼트에 대해 같은 일을 수행하기 떄문이다.
+ 이제까지 계산되어온 정보를 캡쳐하는 "memory"이다.
이론적으로 RNN은 임의의 긴 시퀀스들에서 정보를 이용할 수 있지만, 실질적으로 오직 몇개의 단계들을 뒤돌아보는 것으로 한정된다. 
다음은 전형적인 RNN이다. 

위의 다이어그램은 full 네트워크로 unrolled(또는 unfolded)된 RNN을 보여준다. unrolling에 의해, 완벽한 시퀀스의 네트워크를 작성할 수 있다. 예를들어, 우리가 고려하는 시퀀스가 5개 단어의 문장이라면, 네트워크는 각 단어에 대해 한개 레이어인, 5개 레이어 뉴럴넷으로 unroll될 것이다. 
뉴럴넷에서 벌어지는 식은 다음과 같다. 



   


## RNN으로 무엇을 할 수 있을까?
많은 NLP에서 좋은 성능을 낸다. 
보통 이용되는 RNN의 유형은 LSTM인데, 이것은 긴텀 의존을 capturing함에 있어서 순수한 RNN보다 훨씬 낫다. 그러나 본질적으로는 RNN과 같고, 다만 hidden state를 계산하는 방식이 다를 뿐이다. 다음 포스트에서 더 상세하게 볼 것이다. 여기서는 NLP에서의 RNN들의 응용 예를 보자.
* LANGUAGE MODELING AND GENERATING TEXT
* MACHINE TRANSLATION
* SPEECH RECOGNITION
* GENERATING IMAGE DESCRIPTIONS

## RNN을 훈련하기.
RNN 훈련은 전통적인 뉴럴 네트워크를 훈련하는 것과 유사하다. 
마찬가지로 백프로퍼게이션을 이용하지만, 약간의 비틂이 있다. 
파라미터들을 네트워크의 매 시간 스텝들에서 공유되므로 각각의 아웃풋의 gradient는 현재 시간 스텝의 계산 뿐 아니라 이전 시간 스텝들의 계산에도 의존한다. 
한 예로, t=4에서의 gradient를 계산하기 위해, 3개의 step들을 백프로파게이트해서 gradient들을 sum up할 필요가 있다. 이것을 Backpropagation Through Time(BPTT)라 한다. BPTT로 훈련한 순수한 RNN은 롱텀 의존성(멀리 떨어진 스텝들 사이의 의존성)을 학습하는데 어려움이 있다. 그 이유는 바로 vanishing/exploding gradient problem 때문이다. 이러한 문제들은 LSTM과 같은 특정 유형의 RNN 등으로 처리한다. 

##RNN 확장
* Bidirectional RNN
** 시간 t에서의 아웃풋이 시퀀스의 이전 엘리먼트들 뿐 아니라 미래의 엘리먼트들에도 의존하는 것이 기본 아이디어이다. 예를들어 시퀀스에서 
* Deep (Bidirectional) RNN
** Bidirectional RNN과 유사하나, 시간 스텝 당 다중 레이어들을 갖는다는 점이 다르다. 실제로, 이것은 더 높은 합습 능력을 나타낸다. 단, 많은 양의 트레이닝 데이터가 있을 때.
* LSTM networks
** 기본적으로 RNN과 같지만, hidden state를 계산하는 함수가 다르다. LSTM에서 메모리는 "cell"이라 불리며, 이전의 state ht-1 과 현재 인풋 xt를 입력으로 받는 블랙박스들로서 생각할 수 있다. 이러한 셀들은 내부적으로 메모리에 유지할지 지울지를 결정한다. 그 다음 이전 state, 현재 메모리, 입력을 결합한다. 이러한 유형의 유닛들은 롱텀 의존성을 캡쳐하는데 매우 효율적으로 나타난다. 
 

