### 가상환경을 사용하는 이유

development-staging-production환경의 alignment.

개발자들 역시 같은 개발 환경에서 개발하기 때문에 환경에 대한 이슈 발생시 쉽게 해결 가능.

**프로젝트가 많고 개발자들이 많을 경우 꼭 사용해야 합니다.**

### venv
python 3.3 이후 python에 기본으로 포함된 내장 모듈로 virtual환경을 구성할 때 사용 하면 됩니다.

* 사용방법

```
python3 -m venv <venv-name> 
source venv/bin/activate (Linux) 
venv/Script/activate.bat 실행 (Window)
```
activate 이후 pip install을 이용하여 필요한 모듈을 설치하면 venv/lib/python3.x/site-packages에서
현재 vitualenv 에 설치되어 있는 모듈을 확인할 수 있습니다.
만약 처음 프로젝트를 만들고 requirments.txt를 생성해야 한다면 아래 커맨드를 이용하세요.

(-l  If in a virtualenv that has global access, do not output globally-installed packages.

`pip freeze -l > -r requirements.txt`

가상환경을 종료 하기위해서는 `deactivate` 커맨드를 사용하세요.

### virtualenv
venv와 거의 동일한 기능이나 앞서 이야기 했듯이 venv가 3.3부터 공식지원이기 때문에 이보다 낮은 버전의 경우 virtualevn를 설치하여 진행합니다. 사용방법은 실행시 venv대신 vitualenv를 사용하고, activation 부터는 위와 동일합니다.
`python2 -m vitualenv <venv-name>`

### pipenv
위의 두 virtualization모듈과 달리 dependency management를 같이 해 줍니다. node의 npm과 다소 비슷하다고 볼 수 있습니다.
가상화가되면 pipfile과 Pipfile.lock이 생성되고 Pipfile.lock에서 pipfile에 있는 모듈간의 dependency 정보를 갖고 있어 버전 관리를 해 줍니다. 
(python의 경우 최신 버전 기준으로 설치 되는데 모듈간 dependency로 인해 설치되지 않거나 실행시 오류가 발생될 수 있습니다.)

* 설치및 사용 방법
```
pip install pipenv
pipenv shell (activation)
pipenv install <module name> (installation)

```

`exit`로 가상환경을 종료 합니다.



