### venv
python 3.3 이후 python에 기본으로 포함된 내장 모듈로 virtual환경을 구성할 때 사용 하면 됩니다.

* 사용방법

```
python3 -m venv ${your-venv-name} 
source venv/bin/activate (Linux) 
venv/Script/activate.bat 실행 (Window)
```
activate 이후 pip install을 이용하여 필요한 모듈을 설치하면 venv/lib/python3.x/site-packages
