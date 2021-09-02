pip install python-dotenv

configure your .env 

```
DOMAIN=example.org
ADMIN_EMAIL=admin@${DOMAIN}
ROOT_URL=${DOMAIN}/app
```

```
%dotenv relative/or/absolute/path/to/.env
```

dotenv를 실행시켜 실행시 APPLICATION에 환경변수를 심어 줄 수 있다.
```
pip install "python-dotenv[cli]"
```

이는 KUBERNETES를 이용할 때도 동일한 환경변수를 이용하면 되기 때문에
어느 환경에서 적용가능!

```
$ dotenv set USER foo
$ dotenv set EMAIL foo@example.org
$ dotenv list
USER=foo
EMAIL=foo@example.org
$ dotenv run -- python foo.py
```