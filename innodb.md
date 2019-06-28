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

Дополнительно:

```
# Проверить конфигурацию
dba.checkInstanceConfiguration()
# Сохранить конфигурацию
dba.configureLocalInstance()
```