### 사용이유
여러 사람이 함께 개발하는 프로젝트의 경우 개발에 대한 기준이 없을 경우 다른 형식으로 개발될 가능성이 큽니다.
이럴 경우 코드에 대한 가독성도 떨어지고 이렇게 되면 디버깅이 어려워 지기도 합니다.
또한 본인이 작성한 코드에 에러가 있을 경우 쉽게 발견하기 어려워 지기도 합니다.
python의 경우 PEP8을 이용하여 공식적인 format을 제안하고 있고, 사용자들은 이 기준을 기반으로 회사나 그룹에 맞게 
formatter를 작성하여 표준화를 진행합니다. 

# PEP8 적용하기

linter와 formatter의 종류는 다양함으로 선택하여 적용. 여기에서는  flake8(linter)과  black(formatter)사용.

linter가 formatter를 포함하고 있지만 이는 표준 PEP8에 대한 내용임으로 회사나 부서에서 조금 더 변형을 하고 싶으면 formatter 를 사용해야 함.

## IDE에서  lint 적용하기

vscode  [https://code.visualstudio.com/docs/python/linting](https://code.visualstudio.com/docs/python/linting)

- command palette 에서 `python: select lint`를 입력하여 flake8 선택
- command palette 에서 `python: run linting`을 통하여 lint 활성화

pycharm [https://medium.com/daehyun-baek/python-코드-스타일-툴-pycharm-환경-flake8-black-4adba134696a](https://medium.com/daehyun-baek/python-%EC%BD%94%EB%93%9C-%EC%8A%A4%ED%83%80%EC%9D%BC-%ED%88%B4-pycharm-%ED%99%98%EA%B2%BD-flake8-black-4adba134696a)

## pre-commit을 이용한 commit check & ci improvement.

pre-commit을 install하게 되면 ./git/hook/pre-commit폴더가 생성되고 이를 바탕으로 git commit시 .pre-commit-config.yaml 에 정의된 모듈을 실행하게 된다.

flake8의 경우 .flake8 파일을 통하여 configuration할 수 있는데, 무시해도 되는 pep8요소라든지, 어떤  report  만 받는 다는지 식의 정의가 가능하다.

flake8 pre-commit : [https://flake8.pycqa.org/en/latest/user/using-hooks.html](https://flake8.pycqa.org/en/latest/user/using-hooks.html)

```yaml
repos:
    - repo: https://github.com/ambv/black
     rev: stable
     hooks:
        - id: black
          language_version: python3.9
  - repo: https://github.com/pycqa/flake8
    rev: "" # pick a git hash / tag to point to
    hooks:
      - id: flake8
```

Configuration for flake8

```yaml
[flake8]
    ignore = E203, E266, E501, W503, F403, F401 # set ignore errors
    max-line-length = 89
    max-complexity = 18
    select = B,C,E,F,W,T4,B9
# select
# C90 : All C90 class violations are reported when the user specifies **[flake8 --max-complexity](https://flake8.pycqa.org/en/latest/user/options.html#cmdoption-flake8-max-complexity)
# E :** ll E class violations are “errors” reported by pycodestyle
# F : All F class violations are reported by pyflakes
# W : All W class violations are “warnings” reported by pycodestyle
****
```

## Error and violation code

아래 링크는  PEP8에 정의된  ERROR 와 Violation code에 대한 설명이다.

[https://flake8.pycqa.org/en/latest/user/error-codes.html](https://flake8.pycqa.org/en/latest/user/error-codes.html)

[https://pep8.readthedocs.io/en/latest/intro.html](https://pep8.readthedocs.io/en/latest/intro.html)