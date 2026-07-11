# Создадим две ВМ log и web
# Vafgantfile
MACHINES = {
  :web => {
    :box_name => "ubuntu/jammy64",
    :cpus => 2,
    :memory => 1512,
    :ip => "192.168.56.10",
  },
  :log => {
    :box_name => "ubuntu/jammy64",
    :cpus => 2,
    :memory => 1512,
    :ip => "192.168.56.15",
  }
}

Vagrant.configure("2") do |config|
  
  MACHINES.each do |boxname, boxconfig|
    config.vm.define boxname do |box|
      box.vm.box = boxconfig[:box_name]
      box.vm.box_version = boxconfig[:box_version]
      box.vm.hostname = boxname.to_s
      box.vm.network "private_network", ip: boxconfig[:ip]
      
      box.vm.provider "virtualbox" do |v|
        v.memory = boxconfig[:memory]
        v.cpus = boxconfig[:cpus]
        v.name = boxname.to_s
      end
      
      # Отключаем синхронизацию для каждой машины
      box.vm.synced_folder ".", "/vagrant", disabled: true
      
      box.vm.provision "shell", inline: <<-SHELL
        sed -i 's/^PasswordAuthentication.*$/PasswordAuthentication yes/' /etc/ssh/sshd_config
        systemctl restart sshd.service
      SHELL
    end
  end
  
  # Общие настройки (применяются ко всем машинам)
  config.vm.box_url = "file://C:/vagrant_projects/my_vm/log/ubuntu-jammy64.box"
  config.vm.boot_timeout = 600
end
# Для правильной работы c логами, нужно, чтобы на всех хостах было настроено одинаковое время.
vagrant@web:~$ timedatectl
               Local time: Sat 2026-07-11 05:59:29 UTC
           Universal time: Sat 2026-07-11 05:59:29 UTC
                 RTC time: Sat 2026-07-11 05:55:44
                Time zone: Etc/UTC (UTC, +0000)
System clock synchronized: yes
              NTP service: active
          RTC in local TZ: no
root@log:~# timedatectl
               Local time: Sat 2026-07-11 05:59:38 UTC
           Universal time: Sat 2026-07-11 05:59:38 UTC
                 RTC time: Sat 2026-07-11 05:56:28
                Time zone: Etc/UTC (UTC, +0000)
System clock synchronized: yes
              NTP service: active
          RTC in local TZ: no
vagrant@web:~$ date
Sat Jul 11 06:01:14 UTC 2026
root@log:~# date
Sat Jul 11 06:01:10 UTC 2026
# На сервере ansible создаем каталог пректа
vagrant@ansible01:~$ mkdir ansible-nginx-log
# Создаем файл inventory.ini 
[webservers]
192.168.56.10 ansible_user=root ansible_ssh_private_key_file=~/.ssh/id_rsa

