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
