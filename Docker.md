# 起動する時
$ docker-compose up --build -d (初回のみ)<br>
$ docker-compose up -d

# コンテナに入る
$ docker-compose exec app(ymlで指定したservice名) /bin/bash