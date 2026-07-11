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
cd /home/vagrant/ansible-nginx-log
vagrant@ansible01:~/ansible-nginx-log$ sudo nano ./inventory.ini
[webservers]
192.168.56.10 ansible_user=vagrant ansible_ssh_private_key_file=/home/vagrant/.ssh/id_rsa

[logservers]
192.168.56.15 ansible_user=vagrant ansible_ssh_private_key_file=/home/vagrant/.ssh/id_rsa

[all:children]
webservers
logservers

[all:vars]
ansible_python_interpreter=/usr/bin/python3
ansible_ssh_common_args='-o StrictHostKeyChecking=no'

[webservers:vars]
nginx_port=80
nginx_root=/var/www/html
nginx_user=www-data
log_server=192.168.56.15
log_server_port=514

[logservers:vars]
log_server_port=514
log_protocol=udp
log_storage_dir=/var/log/remote
log_retention_days=30
# Создадим playbook.yml
vagrant@ansible01:~$ sudo nano ./ansible-nginx-log/playbook.yml
---
- name: Установка и настройка Nginx с отправкой логов на syslog
  hosts: webservers
  become: yes
  vars:
    nginx_port: 80
    nginx_root: /var/www/html
    nginx_user: www-data
    # Настройки для отправки логов
    log_server: "192.168.56.15"
    log_server_port: 514
    log_protocol: "udp"
    
  tasks:
    # 1. Обновление кэша пакетов APT
    - name: Обновление кэша apt
      apt:
        update_cache: yes
        cache_valid_time: 3600

    # 2. Установка Nginx
    - name: Установка Nginx
      apt:
        name: nginx
        state: present

    # 3. Установка rsyslog для отправки логов
    - name: Установка rsyslog
      apt:
        name: rsyslog
        state: present

    # 4. Создание директории для логов
    - name: Создание директории для логов
      file:
        path: /var/log/nginx
        state: directory
        owner: "{{ nginx_user }}"
        group: "{{ nginx_user }}"
        mode: '0755'

    # 5. Создание файлов логов
    - name: Создание access.log
      file:
        path: /var/log/nginx/access.log
        state: touch
        owner: "{{ nginx_user }}"
        group: "{{ nginx_user }}"
        mode: '0644'

    - name: Создание error.log
      file:
        path: /var/log/nginx/error.log
        state: touch
        owner: "{{ nginx_user }}"
        group: "{{ nginx_user }}"
        mode: '0644'

    # 6. Запуск и автозапуск Nginx
    - name: Запуск и включение Nginx
      service:
        name: nginx
        state: started
        enabled: yes

    # 7. Настройка nginx.conf для отправки логов
    - name: Настройка nginx.conf для отправки логов
      template:
        src: templates/nginx.conf.j2
        dest: /etc/nginx/nginx.conf
        owner: root
        group: root
        mode: '0644'
      notify: 
        - test nginx config
        - reload nginx

    # 8. Создание тестовой страницы
    - name: Создание индексной страницы
      copy:
        content: |
          <!DOCTYPE html>
          <html lang="ru">
          <head>
            <meta charset="UTF-8">
            <meta name="viewport" content="width=device-width, initial-scale=1.0">
            <title>Nginx на Ubuntu</title>
            <style>
              body {
                font-family: Arial, sans-serif;
                max-width: 800px;
                margin: 50px auto;
                padding: 20px;
                background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
                color: white;
                text-align: center;
              }
              h1 { font-size: 3em; margin-bottom: 10px; }
              .info { background: rgba(255,255,255,0.2); padding: 20px; border-radius: 10px; }
              .success { color: #4CAF50; font-weight: bold; }
              .log-info { 
                background: rgba(0,0,0,0.3); 
                padding: 15px; 
                border-radius: 10px; 
                margin-top: 20px;
                font-family: monospace;
                text-align: left;
              }
            </style>
          </head>
          <body>
            <h1>✅ Nginx успешно установлен!</h1>
            <div class="info">
              <p><strong>Сервер:</strong> {{ ansible_hostname }}</p>
              <p><strong>IP-адрес:</strong> {{ ansible_default_ipv4.address }}</p>
              <p><strong>ОС:</strong> {{ ansible_distribution }} {{ ansible_distribution_version }}</p>
              <p class="success">Установка выполнена через Ansible</p>
            </div>
            <div class="log-info">
              <p><strong>📋 Настройки логирования:</strong></p>
              <p>🔹 Локальный access_log: /var/log/nginx/access.log</p>
              <p>🔹 Локальный error_log: /var/log/nginx/error.log</p>
              <p>🔹 Удаленный сервер: syslog:server=192.168.56.15:514</p>
              <p>🔹 Формат логов: combined и JSON</p>
            </div>
          </body>
          </html>
        dest: "{{ nginx_root }}/index.html"
        owner: "{{ nginx_user }}"
        group: "{{ nginx_user }}"
        mode: '0644'

    # 9. Проверка конфигурации Nginx
    - name: Проверка конфигурации Nginx
      command: nginx -t
      register: nginx_test
      changed_when: false
      ignore_errors: yes

    - name: Вывод результата проверки конфигурации
      debug:
        msg: "{{ nginx_test.stdout_lines }}"

    # 10. Проверка отправки логов
    - name: Генерация тестовых запросов
      shell: |
        curl -s http://localhost > /dev/null
        curl -s http://localhost/test > /dev/null
        curl -s http://localhost/notfound > /dev/null
        curl -s -H "X-Forwarded-For: 1.2.3.4" http://localhost > /dev/null
      ignore_errors: yes

    # 11. Проверка логов
    - name: Проверка содержимого access.log
      shell: tail -n 5 /var/log/nginx/access.log
      register: access_log_check
      changed_when: false

    - name: Вывод access.log
      debug:
        msg: "{{ access_log_check.stdout_lines }}"

    # 12. Информация о завершении
    - name: Вывод информации о веб-сервере
      debug:
        msg:
          - "✅ Nginx успешно установлен и настроен!"
          - "🌐 Откройте в браузере: http://{{ ansible_default_ipv4.address }}"
          - "📂 Корневая директория: {{ nginx_root }}"
          - "📋 Настройки логирования:"
          - "   📄 Access log: /var/log/nginx/access.log"
          - "   📄 Error log: /var/log/nginx/error.log"
          - "   📤 syslog сервер: syslog:server=192.168.56.15:514"
          - "   🏷️  Tag для access: nginx_access"
          - "   🏷️  Tag для error: nginx_error"
          - "📋 Статус Nginx: systemctl status nginx"
          - "🔍 Для просмотра логов: tail -f /var/log/nginx/access.log"

  handlers:
    - name: test nginx config
      command: nginx -t
      listen: "reload nginx"

    - name: reload nginx
      service:
        name: nginx
        state: reloaded

    - name: restart nginx
      service:
        name: nginx
        state: restarted
 # Создадим шаблон rsyslog-server.conf.j2     
vagrant@ansible01:~$ mkdir ./ansible-nginx-log/templates
vagrant@ansible01:~$ sudo nano ./ansible-nginx-log/templates/rsyslog-server.conf.j2
# Конфигурация для приема логов с веб-серверов

# Создание шаблона для имен файлов
$template RemoteAccessLogs,"{{ log_storage_dir }}/nginx/%HOSTNAME%-access.log"
$template RemoteErrorLogs,"{{ log_storage_dir }}/nginx/%HOSTNAME%-error.log"

# Правила для логов Nginx с тегами
if $programname == 'nginx_access' then {
    action(type="omfile" dynaFile="RemoteAccessLogs")
    stop
}

if $programname == 'nginx_error' then {
    action(type="omfile" dynaFile="RemoteErrorLogs")
    stop
}

# Сохранение всех сообщений в общий файл
local7.*    {{ log_storage_dir }}/nginx/all.log

# Дополнительный шаблон с датой
$template PerHostLog,"{{ log_storage_dir }}/nginx/%HOSTNAME%-%$YEAR%-%$MONTH%-%$DAY%.log"
local7.*    ?PerHostLog

# Настройки для предотвращения дублирования
$RepeatedMsgReduction on

# Ограничение размера очереди
$MainMsgQueueSize 100000
$MainMsgQueueDequeueBatchSize 1000
# Создадим шаблон templates/nginx.conf.j2
user {{ nginx_user }};
worker_processes auto;
pid /run/nginx.pid;
include /etc/nginx/modules-enabled/*.conf;

# Кастомный формат логов в JSON
log_format json_log escape=json '{'
    '"time_local":"$time_local",'
    '"remote_addr":"$remote_addr",'
    '"remote_user":"$remote_user",'
    '"request":"$request",'
    '"status":$status,'
    '"body_bytes_sent":$body_bytes_sent,'
    '"request_time":$request_time,'
    '"http_referer":"$http_referer",'
    '"http_user_agent":"$http_user_agent",'
    '"http_x_forwarded_for":"$http_x_forwarded_for",'
    '"host":"$host",'
    '"server_name":"$server_name",'
    '"request_uri":"$request_uri",'
    '"document_root":"$document_root",'
    '"server_protocol":"$server_protocol",'
    '"connection":"$connection",'
    '"connection_requests":"$connection_requests",'
    '"msec":"$msec",'
    '"pipe":"$pipe",'
    '"scheme":"$scheme",'
    '"ssl_protocol":"$ssl_protocol",'
    '"ssl_cipher":"$ssl_cipher",'
    '"upstream_addr":"$upstream_addr",'
    '"upstream_status":"$upstream_status",'
    '"upstream_response_time":"$upstream_response_time",'
    '"upstream_connect_time":"$upstream_connect_time",'
    '"upstream_header_time":"$upstream_header_time",'
    '"http_host":"$http_host",'
    '"http_x_real_ip":"$http_x_real_ip",'
    '"http_x_forwarded_proto":"$http_x_forwarded_proto"'
    '}';

# Стандартный формат combined (для совместимости)
log_format combined '$remote_addr - $remote_user [$time_local] "$request" '
                    '$status $body_bytes_sent "$http_referer" '
                    '"$http_user_agent"';

# Access_log на локальный файл и syslog сервер
access_log /var/log/nginx/access.log json_log;
access_log syslog:server=192.168.56.15:514,tag=nginx_access,severity=info combined;

# Error_log на локальный файл и syslog сервер
error_log /var/log/nginx/error.log warn;
error_log syslog:server=192.168.56.15:514,tag=nginx_error,severity=error;

events {
    worker_connections 768;
    multi_accept on;
    use epoll;
}

http {
    sendfile on;
    tcp_nopush on;
    tcp_nodelay on;
    keepalive_timeout 65;
    types_hash_max_size 2048;
    server_tokens off;

    include /etc/nginx/mime.types;
    default_type application/octet-stream;

    # SSL Settings
    ssl_protocols TLSv1 TLSv1.1 TLSv1.2 TLSv1.3;
    ssl_prefer_server_ciphers on;

    # Logging Settings
    access_log /var/log/nginx/access.log json_log;
    access_log syslog:server=192.168.56.15:514,tag=nginx_access,severity=info combined;
    
    error_log /var/log/nginx/error.log warn;
    error_log syslog:server=192.168.56.15:514,tag=nginx_error,severity=error;

    # Gzip Settings
    gzip on;
    gzip_vary on;
    gzip_proxied any;
    gzip_comp_level 6;
    gzip_types text/plain text/css text/xml text/javascript application/json application/javascript application/xml+rss application/rss+xml application/atom+xml image/svg+xml;

    # Virtual Host Configs
    include /etc/nginx/conf.d/*.conf;
    include /etc/nginx/sites-enabled/*;

    # Настройки прокси
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}
# Создадим шаблон logrotate-remote.j2
vagrant@ansible01:~/ansible-nginx-log$ sudo nano ./templates/logrotate-remote.j2
# Ротация логов с удаленных серверов
{{ log_storage_dir }}/nginx/*.log {
    daily
    rotate {{ log_retention_days }}
    missingok
    notifempty
    compress
    delaycompress
    sharedscripts
    postrotate
        systemctl kill -s HUP rsyslog
    endscript
    create 0640 syslog syslog
    maxsize 100M
}
# Проверим структуру
vagrant@ansible01:~/ansible-nginx-log$ ls -la templates/
total 20
drwxrwxr-x 2 vagrant vagrant 4096 Jul 11 07:49 .
drwxrwxr-x 3 vagrant vagrant 4096 Jul 11 07:46 ..
-rw-r--r-- 1 root    root     343 Jul 11 07:49 logrotate-remote.j2
-rw-r--r-- 1 root    root    3172 Jul 11 07:40 nginx.conf.j2
-rw-r--r-- 1 root    root    1094 Jul 11 07:10 rsyslog-server.conf.j2
# Проверим inventory 
vagrant@ansible01:~/ansible-nginx-log$ ansible-inventory -i inventory.ini --list
{
    "_meta": {
        "hostvars": {
            "192.168.56.10": {
                "ansible_python_interpreter": "/usr/bin/python3",
                "ansible_ssh_common_args": "-o StrictHostKeyChecking=no",
                "ansible_ssh_private_key_file": "/home/vagrant/.ssh/id_rsa",
                "ansible_user": "vagrant",
                "log_server": "192.168.56.15",
                "log_server_port": 514,
                "nginx_port": 80,
                "nginx_root": "/var/www/html",
                "nginx_user": "www-data"
            },
            "192.168.56.15": {
                "ansible_python_interpreter": "/usr/bin/python3",
                "ansible_ssh_common_args": "-o StrictHostKeyChecking=no",
                "ansible_ssh_private_key_file": "/home/vagrant/.ssh/id_rsa",
                "ansible_user": "vagrant",
                "log_protocol": "udp",
                "log_retention_days": 30,
                "log_server_port": 514,
                "log_storage_dir": "/var/log/remote"
            }
        }
    },
    "all": {
        "children": [
            "ungrouped",
            "webservers",
            "logservers"
        ]
    },
    "logservers": {
        "hosts": [
            "192.168.56.15"
        ]
    },
    "webservers": {
        "hosts": [
            "192.168.56.10"
        ]
    }
}
# Создадим SSH ключи и скопируем их на серверы
vagrant@ansible01:~/ansible-nginx-log$ ssh-keygen -t rsa -b 2048 -f ~/.ssh/id_rsa -N ""
Generating public/private rsa key pair.
/home/vagrant/.ssh/id_rsa already exists.
Overwrite (y/n)? y
Your identification has been saved in /home/vagrant/.ssh/id_rsa
Your public key has been saved in /home/vagrant/.ssh/id_rsa.pub
The key fingerprint is:
SHA256:SpdvC8nZKqqC1duVp0fZb079p/hvX5V61Egegqo5dDo vagrant@ansible01
The key's randomart image is:
+---[RSA 2048]----+
|                 |
|           .     |
|          . . o  |
|         o   + oo|
|   .  o S. o  ooo|
|  . .o Oo=+ . o..|
|..   oE.=++  o..o|
|o   . oo.+.. o+ =|
| ..... .... .+++*|
+----[SHA256]-----+
# Копируем ключа на веб-сервер
vagrant@ansible01:~/ansible-nginx-log$ ssh-copy-id vagrant@192.168.56.10
/usr/bin/ssh-copy-id: INFO: Source of key(s) to be installed: "/home/vagrant/.ssh/id_rsa.pub"
/usr/bin/ssh-copy-id: INFO: attempting to log in with the new key(s), to filter out any that are already installed
/usr/bin/ssh-copy-id: INFO: 1 key(s) remain to be installed -- if you are prompted now it is to install the new keys
vagrant@192.168.56.10's password:

Number of key(s) added: 1

Now try logging into the machine, with:   "ssh 'vagrant@192.168.56.10'"
and check to make sure that only the key(s) you wanted were added.
# Копируем ключа на log-сервер
vagrant@ansible01:~/ansible-nginx-log$ ssh-copy-id vagrant@192.168.56.15
/usr/bin/ssh-copy-id: INFO: Source of key(s) to be installed: "/home/vagrant/.ssh/id_rsa.pub"
/usr/bin/ssh-copy-id: INFO: attempting to log in with the new key(s), to filter out any that are already installed
/usr/bin/ssh-copy-id: INFO: 1 key(s) remain to be installed -- if you are prompted now it is to install the new keys
vagrant@192.168.56.15's password:

Number of key(s) added: 1

Now try logging into the machine, with:   "ssh 'vagrant@192.168.56.15'"
and check to make sure that only the key(s) you wanted were added.
# Проверка соединения 
vagrant@ansible01:~/ansible-nginx-log$ ansible -i inventory.ini all -m ping
192.168.56.15 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
192.168.56.10 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
# Проверим запуск playbook 
vagrant@ansible01:~/ansible-nginx-log$ ansible-playbook -i inventory.ini playbook.yml --check
# Запустим полный playbook
vagrant@ansible01:~/ansible-nginx-log$ ansible-playbook -i inventory.ini playbook.yml
# Проверим доступность веб-сервера 
vagrant@ansible01:~/ansible-nginx-log$ curl http://192.168.56.10
<!DOCTYPE html>
<html>
<head><title>Nginx с отправкой логов</title></head>
<body>
  <h1>Nginx работает!</h1>
  <p>Сервер: web</p>
  <p>IP: 10.0.2.15</p>
  <p>Логи отправляются на: 192.168.56.15:514</p>
</body>
</html>

# Проверим наличие access log на сервере логов
vagrant@log:~$ ls  /var/log/remote/nginx/                              web-access.log
vagrant@log:~$ sudo tail -f /var/log/remote/nginx/web-access.log
Jul 11 09:17:37 web nginx_access: 192.168.56.11 - - [11/Jul/2026:09:17:37 +0000] "GET / HTTP/1.1" 200 265 "-" "curl/7.81.0" "-"
Jul 11 09:17:47 web nginx_access: 192.168.56.1 - - [11/Jul/2026:09:17:47 +0000] "GET / HTTP/1.1" 200 226 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/150.0.0.0 Safari/537.36" "-"
Jul 11 09:17:55 web nginx_access: 192.168.56.1 - - [11/Jul/2026:09:17:55 +0000] "GET / HTTP/1.1" 304 0 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/150.0.0.0 Safari/537.36" "-"
Jul 11 09:17:56 web nginx_access: 192.168.56.1 - - [11/Jul/2026:09:17:56 +0000] "GET / HTTP/1.1" 304 0 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/150.0.0.0 Safari/537.36" "-"
Jul 11 09:26:15 web nginx_access: 127.0.0.1 - - [11/Jul/2026:09:26:15 +0000] "GET / HTTP/1.1" 200 265 "-" "ansible-httpget" "-"
Jul 11 09:27:12 web nginx_access: 192.168.56.11 - - [11/Jul/2026:09:27:12 +0000] "GET / HTTP/1.1" 200 265 "-" "curl/7.81.0" "-"
Jul 11 09:27:24 web nginx_access: 192.168.56.1 - - [11/Jul/2026:09:27:24 +0000] "GET / HTTP/1.1" 304 0 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/150.0.0.0 Safari/537.36" "-"
Jul 11 09:31:04 web nginx_access: 192.168.56.11 - - [11/Jul/2026:09:31:04 +0000] "GET / HTTP/1.1" 200 265 "-" "curl/7.81.0" "-
# Поскольку наше приложение работает без ошибок, файл nginx_error.log не будет создан. Чтобы сгенерировать ошибку, можно переместить файл веб-страницы, который открывает nginx - mv /var/www/html/index.nginx-debian.html /var/www/ 
vagrant@web:~$ cat /var/www/html/index.html
<!DOCTYPE html>
<html>
<head><title>Nginx с отправкой логов</title></head>
<body>
  <h1>Nginx работает!</h1>
  <p>Сервер: web</p>
  <p>IP: 10.0.2.15</p>
  <p>Логи отправляются на: 192.168.56.15:514</p>
</body>
</html>
vagrant@web:~$ sudo mv /var/www/html/index.html /var/www/

# Получаем ошибку при открытии
vagrant@ansible01:~/ansible-nginx-log$ curl http://192.168.56.10
<html>
<head><title>403 Forbidden</title></head>
<body>
<center><h1>403 Forbidden</h1></center>
<hr><center>nginx</center>
</body>
</html>

 # На веб-сервере появился файл error log
 vagrant@log:~$ ls  /var/log/remote/nginx/
web-access.log  web-error.log
vagrant@log:~$ sudo tail -f /var/log/remote/nginx/web-error.log
Jul 11 09:38:21 web nginx_error: 2026/07/11 09:38:21 [error] 6098#6098: *6 directory index of "/var/www/html/" is forbidden, client: 192.168.56.11, server: _, request: "GET / HTTP/1.1", host: "192.168.56.10"

# Проверка отправки логов аудита на веб-сервере
vagrant@web:~$ sudo logger -t nginx-audit "Test audit message"
vagrant@web:~$ sudo tail -f /var/log/syslog | grep nginx-audit
Jul 11 10:02:50 web nginx-audit: Test audit message
# Проверка на сервере логов
vagrant@log:~$ sudo grep "nginx-audit" /var/log/syslog | tail -20
Jul 11 09:54:46 web nginx-audit: Test audit log
Jul 11 10:00:42 web nginx-audit: Тестовое сообщение аудита от Ansible
Jul 11 10:02:50 web nginx-audit: Test audit message
Jul 11 10:03:19 web nginx-audit-status Статус аудита Nginx: OK


