# DockerコンテナでMariaDBを使うための基本コマンド
`{}`内は任意の値を入力する。

## 【コンテナ起動】  

```
docker run -d -e MYSQL_ROOT_PASSWORD={パスワード} -e MYSQL_DATABASE={データべース名} -p {ホストマシンport}:{コンテナport} -v {ホストマシンディレクトリ}:/var/lib/mysql {イメージ}
```

【例】  
```
docker run -d -e MYSQL_ROOT_PASSWORD=admin -e MYSQL_DATABASE=test_db -p 3306:3306 -v C:\docker_volumes\mariadb:/var/lib/mysql mariadb
```

+ rootのパスワード  
`admin`

+ データベース名  
`test_db`

+ ホストマシン側のポート  
`3306`

+ コンテナ側のポート  
`3306`

+ ホストマシン側のVolumeディレクトリ  
`C:\docker_volumes\mariadb`

+ コンテナ側のVolumeディレクトリ  
`/var/lib/mysql`

### 【オプション】

+ -d  
  バックグラウンド実行

+ -e  
  環境変数を使用するためのオプション

+ -p  
  ホストマシン側とコンテナ側のポートをつなぐオプション(`ホストマシン側`:`コンテナ側`)

+ -v  
  Volume データ永続化をするためのオプション  

※{イメージ}をmariadbと書くとmariadb:latestのイメージから生成することになる。 

---

## 【コンテナBash起動】

```
docker exec -it {コンテナID} /bin/bash
```

+ -it  

  + i  
    キーボード入力を受け付けるようにする。

  + t  
    tty（擬似端末）を割り当てる。

---

## 【ログイン】

```sql
mysql -u {ユーザー名} -p
```
パスワード入力状態になるのでパスワードを入力したらEnterを押す

※ユーザー名をrootにした場合、パスワード入力モードになったらdocker runで設定した  
　-e MYSQL_ROOT_PASSWORDの設定値を入力する

---

## 【ユーザー情報照会】

```sql
SELECT Host, User, Password 
  FROM mysql.user;
```

---

## 【ユーザー作成】

```sql
CREATE USER '{User}'@'{Host}';
```

※Dockerコンテナ上にユーザーを作成する場合はHostを'%'にする。(外部アクセス)

---

## 【パスワード変更】

```sql
SET PASSWORD FOR '{User}'@'{Host}'=PASSWORD('{Password}');
```

---

## 【権限変更】

```sql
GRANT ALL PRIVILEGES ON `*.*` TO '{User}'@'{Host}';
```

---

## 【権限照会】

```sql
SHOW GRANTS FOR '{User}'@'{Host}';
```

---

