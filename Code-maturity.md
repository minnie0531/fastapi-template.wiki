개발자와 개발 프로젝트가 많아 짐에 따라 표준화가 중요해 집니다. 
그 중에서 여기서 다뤄볼 내용은 코드에 대한 것으로 어떻게 코드의 성숙도를 올리고, 유지보수와 디버깅이 쉬워질 수 있는지에 대해 이야기 하려 합니다.
코드에 대한 분석은 정적 분석과 동적 분석으로 나눌 수 있으며, 정적 분석으로 formatter와 linter를, 동적 분석으로 code coverage에 대해 다루도록 하겠습니다.

**formatter and linter**

여러 사람이 협업하여 프로젝트를 진행하는 경우 코드스타일에 대한 정의가 없다면 개인 마다 다른 형식으로 개발될 가능성이 큽니다.
누군가는 if 다음 {} 의 위치를 바로 쓰는 것을 선호하고 어떤 사람은 다음 라인에 위치하는 것을 선호 합니다. 함수 정의 한 다음
다른 함수의 정의가 올 때 blank line에 얼만큼 사용할지 등 다양한 선호가 있을 것이고 이는 고스란히 코드에 반영되게 될 것입니다.
다양한 코드 스타일은 프로젝트에 대한 유지보수를 어렵게 만듭니다. 다시 말하면 코드에 대한 가독성이 떨어지고 그 결과 에러를 발견하는 것이
쉽지 않아 디버깅이 어려워 질 것입니다. 모두가 동일한 코드 스타일을 사용하게 된다면 위의 단점이 보완 될 것입니다.
그래서 우리는 formatter를 이용하여 코드 스타일을 정의 합니다. 그리고 linter를 이용하여 code format에 대한 violation을 바로 잡을 수 있습니다.

* PEP8

pep8은 python 공식 스타일 가이드 입니다. 아래와 같이 코드 스타일에 대해 정의가 되어 있습니다.

```
Spaces are the preferred indentation method.
Use 4 spaces per indentation level.
Limit all lines to a maximum of 79 characters.
Separate top-level function and class definitions with two blank lines.
Method definitions inside a class are surrounded by a single blank line.
Imports should be grouped in the following order:
  - Standard library imports.
  - Related third party imports.
  - Local application/library specific imports.
  - A blank line between each group of imports.

```

# PEP8 적용하기
linter와 formatter의 종류는 매우 다양해서 개발그룹에서 선택적으로 적용 가능 합니다.

간단하게  linter와 formatter의 종류에 대해 살펴 보도록 하겠습니다.

* pycodestyle
Pycodestyle 은 공식 linter로 PEP8의 스타일 컨벤션을 기반으로 python 코드를 체크하빈다.
pylint
Pylint is a python linter which checks the source code and also acts as a bug and quality checker. It has more verification checks and options than just PEP8(Python style guide).

This is the most commonly used tool for linting in python.

It includes the following features:
Checking the length of each line
Checking if variable names are well-formed according to the project’s coding standard
Checking if declared interfaces are truly implemented.

pyflakes
pyflakes is a verification tool(linter) which checks for Python files for errors. Pyflakes doesn’t verify the style at all but it verifies only logistic errors like the syntax tree of each file individually.


flake8
Flake8 is just a wrapper around pyflakes, pycodestyle and McCabe script (circular complexity checker) (which is used to detect complex-code).black

black is a python code auto-formatter. Black reformats entire files in place and also formats the strings to have double-qoutes.

Black is not configurable(except for line-length).

autopep8
autopep8 automatically formats Python code to the PEP8 style. It fixes most of the formatting issues that are reported by pycodestyle.

yapf
Yet another Python formatter is another auto-formatter which is maintained by google. yapf is highly configurable and it has different base configurations, like pep8, Google and Facebook.



If we like Pyflakes but also want stylistic checks, we can use flake8, which combines Pyflakes with style checks against PEP 8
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