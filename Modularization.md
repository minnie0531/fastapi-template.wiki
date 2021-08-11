# **Python modulation 하는 방법**

### wheel 파일 만들기

1. 사용하는 packages

    ```python
    pip install wheel
    pip install setuptools (대체로 기본적으로 깔려 있는 것 같음)
    pip install twine
    ```

2. 폴더를 만들고 그 안에 필요로 하는 로직을 구현함.
3. 폴더의 상위 레벨에서 setup.py 작성

    ```python
    from setuptools import setup, find_packages

    		setup(name='testPackage', # 패키지 명
    		version='1.0.0.0', #version
    		description='Test Package',
    		author='minnie',
    		author_email='youemail@domain.com',
    		url='test.url.com',
    		license='MIT', # MIT에서 정한 표준 라이센스 따른다
    		py_modules=['test'], # 패키지에 포함되는 모듈
    		python_requires='>=3',
    		install_requires=['requests'], # 패키지 사용을 위해 필요한 추가 설치 패키지
    		packages=['packageTest'] # 패키지가 들어있는 폴더
        )
    ```

4. 다음 command로 build
python setup.py bdist_wheel
5. whl파일 생성 확인 
dist/testPackage-1.0.0.0-py3-none-any.whl

### whl파일  업로드

1. configuration 설정

```python
# Private pypi 사용시 ~/.pypirc에 internal url을 설정해 줘야 함. 
# 혹은 명령어에 옵션으로 internal url설정

[distutils]
index-servers =internal
[internal]
repository: [http://localhost:8080](http://localhost:8080/)
username:yourusername
password:yourpassword
```

1. Upload wheel 파일
- **Upload with twine**
twine upload dist**/**testPackage-1.0.0.0-py3-none-any.whl
- **Upload with setuptools**
python setup.py sdist upload -r internal