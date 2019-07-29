quagga полезное:
http://www.sys-adm.org.ua/net/quagga-ospf

проект:
https://otus.ru/nest/post/384/
https://otus.ru/nest/post/638/

34:
https://silvinux.wordpress.com/2016/01/21/2-nodes-rhel-cluster-suite-centos7rhel7-02-fencing-cconfiguration/

postgres:
https://postgrespro.ru/education/courses/DBA3

mysql:
git@github.com:erlong15/otus-mysql-multimaster-stand.git

gfs
https://www.mankier.com/8/fence_vbox

nginx
проверить конфиг 
```
nginx -t
```
Перечитать новый конфин
```
nginx -s reload
```

ceph
http://onreader.mdl.ru/LearningCeph/content/index.html

http://docs.ceph.com/docs/mimic/

echo  'osd pool default size = 2' >> ceph.conf
echo 'mon_clock_drift_allowed = 1' >> ceph.conf
ceph-deploy install --release=luminous ceph-admin ceph-server-1 ceph-server-2 ceph-server-3 ceph-client

VSAN
ceph-deploy admin ceph-admin ceph-server-1 ceph-server-2 ceph-server-3 ceph-client

ceph-deploy osd prepare ceph-server-2:/var/local/osd0 ceph-server-3:/var/local/osd1

GFGluster
git@github.com:erlong15/otus-gluster.git
ansible-galaxy install geerlingguy.glusterfs

Official integration with the Prometheus exporters 
https://www.zabbix.com/integrations/prometheus
debian
https://download.gluster.org/pub/gluster/glusterfs/LATEST/Debian/

mount.glusterfs 192.168.70.151:/distr-vol /mnt/vol2/

https://otus.ru/nest/post/283/

postgres:
curl http://35.222.177.19:2379/v2/keys/service/otus-2/leader
gfhjkm

ansible:
посмотреть текущие дефолтные значения переменных:
ansible-config list -c ansible.cfg
посмотреть записи из hosts в jason
ansible-inventory --list staging/hosts

ansible-inventory --graph
