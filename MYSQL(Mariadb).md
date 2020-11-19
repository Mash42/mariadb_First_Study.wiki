# DockerコンテナでMariaDBを使う流れと基本コマンド

## 【コンテナ起動】  

```
docker run -d -e MYSQL_ROOT_PASSWORD=admin -e MYSQL_DATABASE=hogedb -p 3306:3306 -v C:\docker_volumes\mariadb:/var/lib/mysql mariadb
```

+ -d  
  バックグラウンド実行

+ -e  
  環境変数を使用するためのオプション

+ -p  
  ホストマシン側とコンテナ側のポートをつなぐオプション(ホストマシン側:コンテナ側)

+ -v  
  Volume データ永続化をするためのオプション
 
---

## 【コンテナBash起動】

```
docker exec -it コンテナID /bin/bash
```

---

## 【ユーザー情報照会】

```sql
SELECT Host,User,Password from mysql.user;
```

---

## 【ユーザー作成】

```sql
CREATE USER 'masa'@'localhost';
```

※Dockerコンテナ上にユーザーを作成する場合はhostを'%'にする。

---

## 【パスワード変更】

```sql
SET PASSWORD FOR 'masa'@'localhost'=PASSWORD('admin');
```

---

## 【権限変更】

```sql
GRANT ALL PRIVILEGES ON `.*.`.`.*.` TO 'masa'@'localhost';
```

---

## 【権限照会】

```sql
show grants for 'masa'@'localhost';
```

---

