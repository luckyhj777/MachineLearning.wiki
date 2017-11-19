이 논문의 목적은 위키피디아를 유일한 지식 소스로 이용하여, 오픈도메인 질의응답을 풀어내는 것이다 : 어떤 질문에 대한 답은 위키피디아 문서의 텍스트 범위이다.
이러한 종류의 머신러닝은 문서 검색(즉, 관련된 아티클을 찾는 시도)와 텍스트의 기계 이해(즉, 그러한 아티클로부터 답의 범위를 식별하는 시도)를 결합한다.
우리의 접근은 바이그램 해싱과 tf-idf 매칭 기반의 검색 컴퍼넌트를 위키피디아 패러그래프들에 있는 답을 인지하도록 훈련한 multi-layer RNN모델과 결합한다.
(1) 다중 존재하는 QA 데이터셋들에 기반한 우리의 실험은 (1) 모듈들 존재하는 대응되는 것들과 상대적으로 높은 경쟁력을 보였다. (2)그것들의 조합에 대한 원거리 감독을 이용한 멀티태스크 러닝은 이 도전적인 일에서 효율적인 완전한 시스템이다.

machine reading at scale (MRS):  In order to answer any question, one must
first retrieve the few relevant articles among more
than 5 million items, and then scan them carefully
to identify the answer

 Our work treats
Wikipedia as a collection of articles and does not
rely on its internal graph structure. As a result, our
approach is generic and could be switched to other
collections of documents, books, or even daily updated
newspapers

IBM의 DeepQA와의 차이점: 
다양한 소스: Wikipedia, it is also paired
with KBs, dictionaries, and even news articles,
books, etc. 를 이용한다. -> 답을 찾기 위해, 헤비하게 소스들 사이의 정보중복에 의존
그러므로 하나의 지식 소스를 가진 것은 근거가 오직 한번 나타날 수 있으므로 답을 찾는 동안 모델을 매우 정확하게 강제한다.
이러한 시도는, 기계의 읽는 능력에 대한 연구를 촉구하였고, 기계 이해 하위분야와 그러한 데이터셋들의 생성에 대한 주요 동기가 되었다.
예> SQuAD (Rajpurkar et al., 2016), CNN/Daily Mail (Hermann et al., 2015) and CBT (Hill et al.,2016).

그러나 이러한 기계 이해 자원들은 전통적으로 이미 식별되어 모델에 주어진다. 그러므로 오픈도메인 QA 시스템을 설계하는데 실현가능하지 않다. 
현저하게 대조적으로, KB나 문서 기반의 IR을 이용하는 방법은 솔루션의 필수적인 부분으로서 검색을 적용해야한다.
오히려 MRS는 동시에 거대한 오픈 자원 기반의 검색의 현실적인 제약을 유지하면서 동시에 텍스트의 깊은 이해를 요구하는 기계 이해의 시도를 유지하는데 초점을 맞춘다.  

이 논문에서, 존재하는 QA 데이터 셋들이 오픈 도메인 시스템이 모든 것을 한번에 잘 수행하도록 요구함으로써 얼마나 다양하게 MRS를 평가하는데 이용될 수 있는지 보인다.
우리는 DrQA, 위키피디아 기반의 강력한 질의응답 시스템을 개발했고, 이것은 다음으로 구성된다.
(1) Document Retriever, a module
using bigram hashing and TF-IDF matching
designed to, given a question, efficiently return
a subset of relevant articles and 
(2) Document Reader, a multi-layer recurrent neural network
machine comprehension model trained to detect
answer spans in those few returned documents.
Figure 1 gives an illustration of DrQA.
그리고 실험에서, Document Retriever이 built-in Wikipedia search engine을 능가하고, Document Reader는 매우 경쟁력있는 SQuAD 기준들(Rajpurkar et al., 2016)의 최신 결과에 도달함을 보인다.
Finally, our full system
is evaluated using multiple benchmarks. 
최종적으로, 우리의 전체 시스템은 다양한 기준들을 이용하여 평가되었다. 특히, 그 성능이 멀티태스크 러닝과 원거리 감독이 싱글 태스트 훈련과 비교되었음에도 불구하고 모든 데이터 셋에 대해서 개선됨 을 보인다.

DrQA는 다음의 두가지 컴퍼넌트로 구성된다. 
1 Document Retriever module (non-machine learning): 관련한 문서를 찾는 모듈
  * 우선 검색스페이스를 좁히고 관련있을 가능성이 높은 문서들만 읽는데 초점을 맞추기 위한 효과적인 검색 시스템 
  * term-vector 모델 scoring을 따르는 간단한 역 인덱스 룩업은 위키피디아 검색 API에 기반한 빌트-인 엘라스틱 서치와 비교할 때, 많은 질의 유형을 위한 일에 꽤 잘 수행한다. 문서와 질의들은 tf-idf가 가중된 bag-of-word 벡터들이므로 비교된다. 우리의 시스템은 그에더하여 로컬 단어 순서를 n-gram feature들로 된 계산으로 취급함으로서 개선한다. 속도와 메모리 효율성을 보존하면서 가장 성능좋은 시스템은 bigram counts를 이용한다. 
  * 각 질의로부터 5개의 위키피디아 문서들을 return하도록 셋팅한다.

2. Document Reader : 기계 이해 모델. 하나의 문서 또는 작은 컬렉션의 문서들로부터 답을 추출. Documnet Reader는 기계 이해 태스크에서 뉴럴네트워크의 최근 성공에 영감을 얻었다.
  l개의 토큰들{q1, . . . , ql}로 이루어진 질의 q와 하나의 패러그래프가 m개의 토큰들{p1, . . . , pm}로 구성된 n개의 패러그래프로된 하나의 문서 또는 문서들의 작은 집합이 주어졌을 때, 각각의 패러그래프를 차례로 적용한 다음 궁극적으로 예측된 답과 결합하는 RNN 모델을 개발한다.  
Our method works as follows:
  * Paragraph encoding
    {p1, . . . , pm} = RNN({p˜1, . . . , p˜m}),
  * Question encoding
  * Prediction
