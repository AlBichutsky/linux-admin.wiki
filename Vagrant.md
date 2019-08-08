## Пример 1 (от Владимира):
```
Vagrant.configure(2) do |config|

  config.vm.define "etcd-1" do |subconfig|
    subconfig.vm.box = "centos/7"
    subconfig.vm.hostname="etcd-1"
    subconfig.vm.network :private_network, ip: "192.168.50.11"
    subconfig.vm.provider "virtualbox" do |vb|
      vb.memory = "1024"
      vb.cpus = "1"
    end
  end

  config.vm.define "etcd-2" do |subconfig|
    subconfig.vm.box = "centos/7"
    subconfig.vm.hostname="etcd-2"
    subconfig.vm.network :private_network, ip: "192.168.50.12"
    subconfig.vm.provider "virtualbox" do |vb|
      vb.memory = "1024"
      vb.cpus = "1"
    end
  end

  config.vm.define "etcd-3" do |subconfig|
    subconfig.vm.box = "centos/7"
    subconfig.vm.hostname="etcd-3"
    subconfig.vm.network :private_network, ip: "192.168.50.13"
    subconfig.vm.provider "virtualbox" do |vb|
      vb.memory = "1024"
      vb.cpus = "1"
    end
  end


  config.ssh.insert_key = false 
  config.ssh.private_key_path = ['~/.vagrant.d/insecure_private_key', '~/.ssh/id_rsa']
  config.vm.provision "file", source: "~/.ssh/id_rsa.pub", destination: "~/.ssh/authorized_keys"  

end
```

Это конкретный пример стенда с etcd.
Как вы уже наверняка заметили вагрант файл разделен на секции и первая секция это
```
Vagrant.configure(2) do |config|
end
```
Все секции всегда закрываются при помощи `end`.
Далее у нас идут отдельнык ВМ.
```
config.vm.define "etcd-1" do |subconfig|
    subconfig.vm.box = "centos/7"
    subconfig.vm.hostname="etcd-1"
    subconfig.vm.network :private_network, ip: "192.168.50.11"
    subconfig.vm.provider "virtualbox" do |vb|
      vb.memory = "1024"
      vb.cpus = "1"
    end
  end
```
Разобраться что конкретно делается и настраивается труда не составит.
Самая не тривиальная часть и за чем она нужна это
```
config.ssh.insert_key = false 
  config.ssh.private_key_path = ['~/.vagrant.d/insecure_private_key', '~/.ssh/id_rsa']
  config.vm.provision "file", source: "~/.ssh/id_rsa.pub", destination: "~/.ssh/authorized_keys" 
```
Так как вагрант генерирует ключи для вм по пути `.vagrant/что/то/там/вм/нейм`, что является не удобно, я в каждую вм прокидываю свои ключи сгенерированные заранее. При этом для ансибл файл инвентаря будет выглядеть следующим образом
```
etcd-1 ansible_host=192.168.50.11
etcd-2 ansible_host=192.168.50.12
etcd-3 ansible_host=192.168.50.13
```

Сделано это для удобства провижининга. Провижининг ВМ я выделяю в отдельное действие. Но вам ничего не мешает добавить дополнительный блок такого вида в 
```
vagrantfile:config.vm.provision "ansible" do |ansible|    
ansible.playbook = "provision.yml"  
end
```
Где за провижининг отвечает заранее написанный плейбук `provision.ym`

## Пример 2 (от Wildway)

```
# -*- mode: ruby -*-
# vim: set ft=ruby :

MACHINES = {
  :"ipaserver" => {
    :box_name => "centos/7",
    :ip_addr => "192.168.11.250",
    :memory => "2048",
    :shell => "ipaserver.sh",
    :ansible => "ipaserver.yml"
  },
  :"ipaclient" => {
    :box_name => "centos/7",
    :ip_addr => "192.168.11.251",
    :memory => "256",
    :shell => "ipaclient.sh",
    :ansible => "ipaclient.yml"
  }
}

Vagrant.configure("2") do |config|

  MACHINES.each do |boxname, boxconfig|

    config.vm.define boxname do |box|
      box.vm.box = boxconfig[:box_name]
      box.vm.host_name = boxname.to_s
      box.vm.network "private_network", ip: boxconfig[:ip_addr]
      box.vm.provision "shell", path: "shell/" + boxconfig[:shell]
      box.vm.provider "virtualbox" do |vb|
        vb.name = boxname.to_s
        vb.memory = boxconfig[:memory]
      end
      box.vm.provision "ansible_local" do |ansible|
        ansible.playbook = "ansible/" + boxconfig[:ansible]
        end
      box.vm.provision "shell", path: "shell/test_task.sh"
    end
  end
end
```
