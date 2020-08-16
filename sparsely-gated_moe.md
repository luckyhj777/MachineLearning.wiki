다음은 논문 : [sparsely-gated mixture-of-experts](https://arxiv.org/abs/1701.06538) 대한 리뷰이다. 

## Introduction & Related Work
* conditional computation
* our approach
* related work on MoE
## The Structure of the mixture-of-experts layer
MoE 레이어는 expert 네트워크들(E1, E2, ...)의 집합과 하나의 게이팅 네트워크 G로 구성되며,  그 아웃풋은 n차원 벡터이다. 
expert들은 각각이 뉴럴 네트워크이며, 각자의 파라미터들을 가지고 있다. 
원칙적으로 expert들은 동일한 크기의 인풋을 받아들이고 동일한 크기의 아웃풋을 만들며, 동일 아키텍쳐를 갖지만 분리된 파라미터들을 갖는 피드포워드 네트워크들인 경우로 제한한다.
G(x)의 아웃풋의 sparsity에 기반한 계산을 저장한다. G(x)i=0인 경우 언제나, Ei(x)의 계산은 필요하지 않다. 
우리의 실험에서, 수천개 이상의 expert들이 있지만, 모든 샘플들에 대해 몇 안되는 expert들만 계산이 필요하다. 
expert의 수가 매우 크다면, two-level hierarchical MoE를 이용하여, 브랜칭 팩터를 줄일 수 있다. 
hierarchical MoE에서, 첫번째 게이팅 네트워크는 expert들의 sparse한 가중결합을 선택하고, 각각은 그 자신의 게이팅 네트워크를 갖는 두번째 mixture-of-network이다.
Appendix B. 
구현은 조건부 계산의 다른 모델과 관련된다. MoE의 expert는 간단한 weight matrix이다. 
* Gating Network
    * Softmax Gating
        * 간단한 non-sparse 게이팅 함수는 웨이트 매트릭스 W를 곱하고, softmax함수를 적용하는 것이다.
    * Noisy Top-K Gating
        * softmax gating network에 sparsity와 noise 두 컴퍼넌트를 추가한다. 
        * softmax 함수 적용 전에, 가우시안 노이즈를 추가한 다음, 오직 탑 k개의 값을 유지하며 나머지는 - 무한대로 세팅한다. 
        * 이러한 sparsity는 계산을 저장하기 위함이다. 
        * sparsity 식은 이론적으로 게이팅 함수의 아웃풋에서 겁나는 불연속을 야기시키지만, 실제로 문제로서 관찰된 적은 없다. 
        * Appendix A에서 설명한 noise 항이 로드 벨런싱을 돕는다. 컴퍼넌트당 노이즈의 총량은 두번째 훈련가능한 weight matrix W에의해 조절된다.
    * Training the Gating Network 
        * 간단한 백프로퍼게이션에 의해 모델의 나머지와 함께 게이팅 네트워크를 훈련한다. 
        * 1보다 큰 k를 선택하면, 탑 k의 expert들에 대한 게이트 값은 게이팅 네트워크의 웨이트에 관하여 0이 아닌 파생값을 가지게 된다.    
## Addressing performance challenges
* The shrinking Batch Problem
    * Mixing Data Parallelism and Model Parallelism
    * Taking Advantages of Convolutionality
    * Increasing Batch Size for a Recurrent MoE
* Network Bandwidth
    * 분산 컴퓨팅에서 주요 성능 문제는 네트워크 bandwidth이다. 
    * expert들은 변화없고, 게이팅 파라미터들의 수는 작기 때문에, 커뮤니케이션의 대부분은 네트워크를 교차하여 expert들의 인풋과 아웃풋을 보내는 것을 포함한다.
    * 계산 효율을 유지하기 위해, expert의 계산률은 계산 장비의 네트워크 capacity를 초과해야한다.
    * 실험에서, 수천개의 RELU activated unit을 담는 하나의 히든 레이터로 된 expert를 이용한다. expert의 weight matrix는 인풋 크기 * 히든 크기와 히든 크기 * 아웃풋 크기이므로 인풋과 아웃풋 대비 계산률은 히든 레이어의 크기와 같다. 더 큰 히든 레이어, 또는 더 많은 히든 레이어들을 이용함으로써 계산 효율을 증가시킬 수 있다. 
## Balancing expert utilization
* 
## Experiments
