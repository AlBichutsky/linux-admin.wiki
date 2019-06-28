## Полезные ссылки
https://blog.mailon.com.ua/mysql-innodb-%D0%BA%D0%BB%D0%B0%D1%81%D1%82%D0%B5%D1%80-%D1%83%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B0-%D0%B8-%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0-%D0%BF%D0%BE%D0%B4%D0%BA/

http://file.allitebooks.com/20180908/Introducing%20InnoDB%20Cluster.pdf

https://mysqlserverteam.com/mysql-innodb-cluster-8-0-a-hands-on-tutorial/

https://mysqlrelease.com/2018/03/docker-compose-setup-for-innodb-cluster/

## Инициализация кластера mysql innodb

Все действия производятся на хосте mysql-shell
В данном случае команды выполняются в интерактивном режиме в баше.

```
sudo mysqlsh --uri admin@node1 -e "dba.createCluster('clTest');
```
```
sudo mysqlsh --uri admin@node1 -e "dba.getCluster().addInstance('admin@node2');"
```
```
sudo mysqlsh --uri admin@node1 -e "dba.getCluster().addInstance('admin@node3');"
```
Просмотр состояния
```
sudo mysqlsh --uri admin@node1 -e "dba.getCluster().status()"
```

Инициализация и запуск mysql-router
```
mysqlrouter --bootstrap admin@node1 --user=mysqlrouter mysqlrouter&
```

Подключение к кластеру
```
mysql -u admin -p -P6446 -h 127.0.0.1
```

Дополнительно перед инициализацией кластера может понадобиться:

```
# Проверить конфигурацию инстанса
dba.checkInstanceConfiguration()
# Автоматическая настройка инстанса
dba.configureLocalInstance()
```