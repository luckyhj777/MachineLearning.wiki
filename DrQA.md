## 논문 
* (https://arxiv.org/pdf/1704.00051.pdf)의 요약.
* https://github.com/luckyhj777/MachineLearning/wiki/DrQA-(%EC%88%98%EC%A0%95-%EC%A4%91)

## 프로젝트 구조/ 설치/ 실행 (https://github.com/facebookresearch/DrQA)
* coreNLP 이용을 위해서 필요한 것
* 1. 클래스 패스 잡아줄 것
* 2. 자바 8 버전 자바8 다운로드 후, 
   sudo ln -s /Library/Java/JavaVirtualMachines/jdk1.8.0_91.jdk/Contents/Home/bin/java /usr/bin/java
   퍼미션 에러로 안되면, 
   export JAVA_HOME=/Library/Java/JavaVirtualMachines/jdk1.8.0_151.jdk/Contents/Home
   확인 : java -cp "{DrQA 위치}/DrQA/data/corenlp/*" edu.stanford.nlp.pipeline.StanfordCoreNLP -annotators tokenize,ssplit 했을 때, 에러 안나야... 
* 3. https://github.com/facebookresearch/DrQA/issues/23