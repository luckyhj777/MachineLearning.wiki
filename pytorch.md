## pytorch 0.3.0을 맥에 설치하기
* 환경 : (osx/conda/cuda(None)/python3.5)
* http://pytorch.org/ 
* conda install pytorch torchvision -c pytorch
* 만약 에러가 나면, conda update --all 이후 재실행 --> https://github.com/conda/conda/issues/4860 참고

## 텐서플로 설치로 python3.5 기반으로 pyenv/virtualenv 환경이 있는 상태이므로 pip로 pytorch 설치
* pyenv virtualenv --system-site-packages 3.5.4 pytorch
* cd /Users/{사용자명}/.pyenv/versions/3.5.4/envs/
* source pytorch/bin/activate
* pip3 install http://download.pytorch.org/whl/torch-0.3.0.post4-cp35-cp35m-macosx_10_6_x86_64.whl
* pip3 install torchvision
* 편의성을 위해, pip3 install jupyter
* pyenv + virtualenv는 다음 링크 참조
 * https://www.holaxprogramming.com/2017/07/15/python-virtual-environments/