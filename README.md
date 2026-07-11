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
# На сервере ansible создаем каталог пректа, далее установку nginx, настройку аудита, rsyslog будем делать через playbook ansible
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
- name: Установка и настройка Nginx с отправкой логов и AUDITD
  hosts: webservers
  become: yes
  vars:
    nginx_user: www-data
    nginx_root: /var/www/html
    log_server: "192.168.56.15"
    log_server_port: 514
    audit_log_dir: /var/log/nginx-audit

  tasks:
    # ==========================================
    # БАЗОВАЯ УСТАНОВКА
    # ==========================================
    - name: Обновление кэша apt
      apt:
        update_cache: yes
        cache_valid_time: 3600

    - name: Установка Nginx и auditd
      apt:
        name:
          - nginx
          - nginx-common
          - nginx-core
          - auditd
          - audispd-plugins
          - rsyslog
        state: present
        force: yes

    # ==========================================
    # СОЗДАНИЕ ДИРЕКТОРИЙ
    # ==========================================
    - name: Создание директории для логов Nginx
      file:
        path: /var/log/nginx
        state: directory
        owner: "{{ nginx_user }}"
        group: "{{ nginx_user }}"
        mode: '0755'

    - name: Создание директории для аудита
      file:
        path: "{{ audit_log_dir }}"
        state: directory
        owner: syslog
        group: adm
        mode: '0755'

    - name: Создание файлов логов
      file:
        path: "{{ item }}"
        state: touch
        owner: "{{ nginx_user }}"
        group: "{{ nginx_user }}"
        mode: '0644'
      loop:
        - /var/log/nginx/access.log
        - /var/log/nginx/error.log

    - name: Создание файлов логов аудита
      file:
        path: "{{ item }}"
        state: touch
        owner: syslog
        group: adm
        mode: '0640'
      loop:
        - "{{ audit_log_dir }}/audit-remote.log"
        - "{{ audit_log_dir }}/nginx-audit.log"
        - "{{ audit_log_dir }}/audisp.log"
        - "{{ audit_log_dir }}/audit-analysis.log"

    # ==========================================
    # НАСТРОЙКА AUDITD
    # ==========================================
    - name: Настройка auditd для отслеживания конфигов Nginx
      copy:
        dest: /etc/audit/rules.d/nginx-audit.rules
        content: |
          # Аудит конфигурационных файлов Nginx
          -w /etc/nginx/nginx.conf -p wa -k nginx_config
          -w /etc/nginx/sites-available/ -p wa -k nginx_sites
          -w /etc/nginx/sites-enabled/ -p wa -k nginx_sites
          -w /etc/nginx/conf.d/ -p wa -k nginx_conf
          -w /etc/nginx/modules-enabled/ -p wa -k nginx_modules
          -w /etc/nginx/snippets/ -p wa -k nginx_snippets

          # Аудит логов Nginx
          -w /var/log/nginx/ -p wa -k nginx_logs

          # Аудит исполняемых файлов Nginx
          -w /usr/sbin/nginx -p x -k nginx_binary

          # Аудит процессов Nginx
          -a always,exit -F arch=b64 -S execve -F exe=/usr/sbin/nginx -k nginx_process

          # Аудит изменений прав доступа к конфигам
          -a always,exit -F arch=b64 -S chmod -F path=/etc/nginx/nginx.conf -k nginx_permissions
          -a always,exit -F arch=b64 -S chown -F path=/etc/nginx/nginx.conf -k nginx_permissions
        owner: root
        group: root
        mode: '0640'
      notify: restart auditd

    - name: Включение и запуск auditd
      service:
        name: auditd
        state: started
        enabled: yes

    # ==========================================
    # НАСТРОЙКА RSYSLOG ДЛЯ ОТПРАВКИ ЛОГОВ АУДИТА
    # ==========================================
    - name: Настройка rsyslog для отправки логов аудита
      copy:
        dest: /etc/rsyslog.d/99-audit-forward.conf
        content: |
          # Отправка логов аудита на удаленный сервер

          # Шаблон для форматирования сообщений
          $template AuditForwardFormat,"<%PRI%>%TIMESTAMP% %HOSTNAME% audit: %msg%"

          # Сохранение локальной копии и отправка auditd логов
          if $programname == 'auditd' then {
              action(type="omfile" file="/var/log/nginx-audit/audit-remote.log")
              action(type="omfwd" target="{{ log_server }}" port="{{ log_server_port }}" protocol="udp" template="AuditForwardFormat")
          }

          # Сохранение локальной копии и отправка nginx-audit логов
          if $programname == 'nginx-audit' then {
              action(type="omfile" file="/var/log/nginx-audit/nginx-audit.log")
              action(type="omfwd" target="{{ log_server }}" port="{{ log_server_port }}" protocol="udp")
          }

          # Отправка authpriv логов на сервер
          if $syslogfacility-text == 'authpriv' then {
              action(type="omfwd" target="{{ log_server }}" port="{{ log_server_port }}" protocol="udp")
          }

          # Отправка local6 логов (от audisp)
          if $syslogfacility-text == 'local6' then {
              action(type="omfile" file="/var/log/nginx-audit/audisp.log")
              action(type="omfwd" target="{{ log_server }}" port="{{ log_server_port }}" protocol="udp")
          }
        owner: root
        group: root
        mode: '0644'
      notify: restart rsyslog

    - name: Настройка audisp для отправки событий в syslog
      lineinfile:
        path: /etc/audit/auditd.conf
        regexp: '^disp_qos'
        line: 'disp_qos = lossy'
      notify: restart auditd

    - name: Включение плагина syslog для audisp
      copy:
        dest: /etc/audit/plugins.d/syslog.conf
        content: |
          active = yes
          direction = out
          path = /sbin/audisp-syslog
          type = always
          args = LOG_LOCAL6
          format = string
        owner: root
        group: root
        mode: '0640'
      notify: restart auditd

    - name: Настройка syslog для приема событий от audisp
      lineinfile:
        path: /etc/rsyslog.conf
        line: 'local6.*    /var/log/nginx-audit/audisp.log'
        insertafter: '^#.*local6'
      notify: restart rsyslog

    # ==========================================
    # НАСТРОЙКА ПРАВ НА ЛОГИ AUDITD
    # ==========================================
    - name: Настройка прав на логи auditd
      copy:
        dest: /etc/audit/auditd.conf
        content: |
          log_file = /var/log/audit/audit.log
          log_format = RAW
          log_group = adm
          priority_boost = 4
          flush = INCREMENTAL_ASYNC
          freq = 50
          num_logs = 5
          disp_qos = lossy
          dispatcher = /sbin/audispd
          name_format = HOSTNAME
          max_log_file = 50
          max_log_file_action = ROTATE
          space_left = 75
          space_left_action = SYSLOG
          action_mail_acct = root
          admin_space_left = 50
          admin_space_left_action = SUSPEND
          disk_full_action = SUSPEND
          disk_error_action = SUSPEND
          use_libwrap = yes
          tcp_listen_port = 60
          tcp_max_per_addr = 1
          tcp_client_max_idle = 0
          enable_krb5 = no
          krb5_principal = auditd
        owner: root
        group: root
        mode: '0640'
      notify: restart auditd

    # ==========================================
    # СКРИПТЫ ДЛЯ АУДИТА
    # ==========================================
    - name: Создание скрипта анализа логов auditd
      copy:
        dest: /usr/local/bin/audit-nginx.sh
        content: |
          #!/bin/bash
          DATE=$(date '+%Y-%m-%d %H:%M:%S')
          LOG_FILE="/var/log/nginx-audit/audit-analysis.log"

          echo "=========================================" >> $LOG_FILE
          echo "АУДИТ КОНФИГУРАЦИИ NGINX - $DATE" >> $LOG_FILE
          echo "=========================================" >> $LOG_FILE
          echo "" >> $LOG_FILE

          echo "=== ИЗМЕНЕНИЯ КОНФИГУРАЦИЙ ===" >> $LOG_FILE
          ausearch -k nginx_config -ts recent -i 2>/dev/null >> $LOG_FILE
          ausearch -k nginx_sites -ts recent -i 2>/dev/null >> $LOG_FILE
          ausearch -k nginx_conf -ts recent -i 2>/dev/null >> $LOG_FILE

          echo "" >> $LOG_FILE
          echo "=== ИЗМЕНЕНИЯ ПРАВ ДОСТУПА ===" >> $LOG_FILE
          ausearch -k nginx_permissions -ts recent -i 2>/dev/null >> $LOG_FILE

          echo "" >> $LOG_FILE
          echo "=== ЗАПУСКИ NGINX ===" >> $LOG_FILE
          ausearch -k nginx_binary -ts recent -i 2>/dev/null >> $LOG_FILE

          echo "" >> $LOG_FILE
          echo "=== ПРОЦЕССЫ NGINX ===" >> $LOG_FILE
          ausearch -k nginx_process -ts recent -i 2>/dev/null >> $LOG_FILE

          echo "" >> $LOG_FILE
          echo "=========================================" >> $LOG_FILE

          cat $LOG_FILE | logger -n {{ log_server }} -P {{ log_server_port }} -t nginx-audit
          logger -t nginx-audit "Выполнен анализ логов auditd"

          echo "Анализ завершен. Лог: $LOG_FILE"
        owner: root
        group: root
        mode: '0755'

    - name: Создание скрипта мониторинга в реальном времени
      copy:
        dest: /usr/local/bin/audit-tail.sh
        content: |
          #!/bin/bash
          echo "Мониторинг аудита Nginx запущен..."
          echo "Нажмите Ctrl+C для выхода"
          echo ""

          RED='\033[0;31m'
          GREEN='\033[0;32m'
          YELLOW='\033[1;33m'
          NC='\033[0m'

          tail -f /var/log/audit/audit.log | while read line; do
              if echo "$line" | grep -q "nginx_config\|nginx_sites\|nginx_conf"; then
                  echo -e "${RED}[CONFIG] ${NC}$line"
                  echo "$line" | logger -n {{ log_server }} -P {{ log_server_port }} -t nginx-audit
              elif echo "$line" | grep -q "nginx_permissions"; then
                  echo -e "${YELLOW}[PERMISSIONS] ${NC}$line"
                  echo "$line" | logger -n {{ log_server }} -P {{ log_server_port }} -t nginx-audit
              elif echo "$line" | grep -q "nginx_binary\|nginx_process"; then
                  echo -e "${GREEN}[PROCESS] ${NC}$line"
                  echo "$line" | logger -n {{ log_server }} -P {{ log_server_port }} -t nginx-audit
              fi
          done
        owner: root
        group: root
        mode: '0755'

    - name: Создание скрипта проверки статуса аудита
      copy:
        dest: /usr/local/bin/audit-status.sh
        content: |
          #!/bin/bash
          echo "========================================="
          echo "СТАТУС АУДИТА NGINX"
          echo "========================================="
          echo ""

          echo "1. ПРАВИЛА AUDITD:"
          echo "-----------------------------------------"
          auditctl -l | grep nginx
          echo ""

          echo "2. СТАТУС AUDITD:"
          echo "-----------------------------------------"
          systemctl status auditd --no-pager | grep -E "Active|Main PID"
          echo ""

          echo "3. ОТПРАВКА НА СЕРВЕР ЛОГОВ:"
          echo "-----------------------------------------"
          echo "Сервер: {{ log_server }}:{{ log_server_port }}"
          echo ""

          echo "4. ПОСЛЕДНИЕ ИЗМЕНЕНИЯ (10 записей):"
          echo "-----------------------------------------"
          ausearch -k nginx_config -ts recent -m 10 -i 2>/dev/null | tail -30
          echo ""

          echo "5. РАЗМЕР ЛОГА АУДИТА:"
          echo "-----------------------------------------"
          ls -lh /var/log/audit/audit.log
          echo ""

          echo "6. КОЛИЧЕСТВО ЗАПИСЕЙ ПО КАТЕГОРИЯМ:"
          echo "-----------------------------------------"
          for key in nginx_config nginx_sites nginx_conf nginx_permissions nginx_binary nginx_process; do
              count=$(ausearch -k $key -ts today -i 2>/dev/null | grep -c "time->")
              echo "$key: $count записей"
          done
          echo ""

          echo "7. ЛОКАЛЬНЫЕ ЛОГИ АУДИТА:"
          echo "-----------------------------------------"
          ls -la /var/log/nginx-audit/
          echo ""

          echo "========================================="

          echo "Статус аудита Nginx: OK" | logger -n {{ log_server }} -P {{ log_server_port }} -t nginx-audit-status
        owner: root
        group: root
        mode: '0755'

    # ==========================================
    # НАСТРОЙКА РОТАЦИИ ЛОГОВ
    # ==========================================
    - name: Настройка logrotate для логов аудита
      copy:
        dest: /etc/logrotate.d/nginx-audit
        content: |
          /var/log/nginx-audit/*.log {
              weekly
              rotate 4
              compress
              missingok
              notifempty
              create 0640 syslog adm
              postrotate
                  /bin/systemctl kill -s HUP auditd
                  /bin/systemctl kill -s HUP rsyslog
              endscript
          }
        owner: root
        group: root
        mode: '0644'

    # ==========================================
    # НАСТРОЙКА NGINX С ПОДДЕРЖКОЙ UTF-8
    # ==========================================
    - name: Настройка nginx.conf
      template:
        src: templates/nginx.conf.j2
        dest: /etc/nginx/nginx.conf
        owner: root
        group: root
        mode: '0644'
        backup: yes
      notify: reload nginx

    - name: Создание дефолтного сайта с кодировкой
      copy:
        dest: /etc/nginx/sites-available/default
        content: |
          server {
              listen 80 default_server;
              listen [::]:80 default_server;
              root /var/www/html;
              index index.html index.htm;
              server_name _;

              charset utf-8;
              add_header Content-Type "text/html; charset=utf-8";

              location / {
                  try_files $uri $uri/ =404;
              }

              location ~* \.(jpg|jpeg|png|gif|ico|css|js)$ {
                  expires 1y;
                  add_header Cache-Control "public, immutable";
              }
          }
        owner: root
        group: root
        mode: '0644'
      notify: reload nginx

    - name: Активация сайта
      file:
        src: /etc/nginx/sites-available/default
        dest: /etc/nginx/sites-enabled/default
        state: link
        force: yes

    - name: Проверка конфигурации Nginx
      command: nginx -t
      register: nginx_test
      changed_when: false

    - name: Запуск Nginx
      service:
        name: nginx
        state: started
        enabled: yes

    # ==========================================
    # ТЕСТОВАЯ СТРАНИЦА С UTF-8
    # ==========================================
    - name: Создание индексной страницы
      copy:
        dest: "{{ nginx_root }}/index.html"
        content: |
          <!DOCTYPE html>
          <html lang="ru">
          <head>
              <meta charset="UTF-8">
              <meta name="viewport" content="width=device-width, initial-scale=1.0">
              <title>✅ Nginx с аудитом работает!</title>
              <style>
                  body {
                      font-family: Arial, Helvetica, sans-serif;
                      max-width: 800px;
                      margin: 50px auto;
                      padding: 20px;
                      background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
                      color: white;
                      text-align: center;
                      border-radius: 10px;
                  }
                  h1 { font-size: 2.5em; margin-bottom: 10px; }
                  .info {
                      background: rgba(255,255,255,0.2);
                      padding: 20px;
                      border-radius: 10px;
                      margin: 20px 0;
                  }
                  .success { color: #4CAF50; font-weight: bold; }
                  .audit-info {
                      background: rgba(0,0,0,0.3);
                      padding: 15px;
                      border-radius: 10px;
                      margin-top: 20px;
                      text-align: left;
                      font-family: monospace;
                  }
                  ul { list-style: none; padding: 0; }
                  li { padding: 5px 0; }
              </style>
          </head>
          <body>
              <h1>✅ Nginx с аудитом работает!</h1>
              <div class="info">
                  <p><strong>🌐 Сервер:</strong> {{ ansible_hostname }}</p>
                  <p><strong>📡 IP-адрес:</strong> {{ ansible_default_ipv4.address }}</p>
                  <p><strong>🖥️ ОС:</strong> {{ ansible_distribution }} {{ ansible_distribution_version }}</p>
                  <p class="success">✅ Установка выполнена через Ansible</p>
              </div>

              <div class="audit-info">
                  <p><strong>📋 Настройки логирования:</strong></p>
                  <ul>
                      <li>📄 Access log: /var/log/nginx/access.log</li>
                      <li>📄 Error log: /var/log/nginx/error.log</li>
                      <li>📤 syslog сервер: {{ log_server }}:{{ log_server_port }}</li>
                  </ul>
                  <hr>
                  <p><strong>🔒 Настройки аудита (auditd):</strong></p>
                  <ul>
                      <li>📁 Логи аудита: /var/log/audit/audit.log</li>
                      <li>📊 Анализ: /var/log/nginx-audit/audit-analysis.log</li>
                      <li>📤 Отправка на сервер: {{ log_server }}:{{ log_server_port }}</li>
                  </ul>
              </div>

              <p style="margin-top: 30px; font-size: 0.8em; opacity: 0.8;">
                  ⏰ {{ ansible_date_time.date }} {{ ansible_date_time.time }}
              </p>
          </body>
          </html>
        owner: "{{ nginx_user }}"
        group: "{{ nginx_user }}"
        mode: '0644'

    # ==========================================
    # ТЕСТОВАЯ ОТПРАВКА ЛОГА
    # ==========================================
    - name: Отправка тестового сообщения аудита
      shell: |
        logger -t nginx-audit "Тестовое сообщение аудита от Ansible"
      ignore_errors: yes

    # ==========================================
    # ИНФОРМАЦИЯ О ЗАВЕРШЕНИИ
    # ==========================================
    - name: Информация о завершении
      debug:
        msg:
          - "========================================="
          - "✅ Nginx с AUDITD установлен!"
          - "========================================="
          - "🌐 Веб-сервер: http://{{ ansible_default_ipv4.address }}"
          - "========================================="
          - "📋 Настройки AUDITD:"
          - "   📄 Правила: /etc/audit/rules.d/nginx-audit.rules"
          - "   📁 Логи аудита: /var/log/audit/audit.log"
          - "   📊 Анализ: /var/log/nginx-audit/audit-analysis.log"
          - "========================================="
          - "📤 ОТПРАВКА НА СЕРВЕР ЛОГОВ:"
          - "   🖥️  Сервер: {{ log_server }}:{{ log_server_port }}"
          - "   📁 Локальная копия: /var/log/nginx-audit/audit-remote.log"
          - "   🏷️  Tag: nginx-audit"
          - "========================================="
          - "📋 Команды для проверки:"
          - "   sudo auditctl -l | grep nginx"
          - "   sudo ausearch -k nginx_config -i"
          - "   sudo /usr/local/bin/audit-status.sh"
          - "   sudo /usr/local/bin/audit-tail.sh"
          - "   sudo tail -f /var/log/nginx-audit/audit-remote.log"
          - "========================================="

  handlers:
    - name: reload nginx
      service:
        name: nginx
        state: reloaded

    - name: restart auditd
      service:
        name: auditd
        state: restarted

    - name: restart rsyslog
      service:
        name: rsyslog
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

events {
    worker_connections 768;
    multi_accept on;
    use epoll;
}

http {
    # Основные настройки
    sendfile on;
    tcp_nopush on;
    tcp_nodelay on;
    keepalive_timeout 65;
    types_hash_max_size 2048;
    server_tokens off;

    include /etc/nginx/mime.types;
    default_type application/octet-stream;

    # Кодировка по умолчанию
    charset utf-8;

    # Формат логов
    log_format main '$remote_addr - $remote_user [$time_local] "$request" '
                    '$status $body_bytes_sent "$http_referer" '
                    '"$http_user_agent" "$http_x_forwarded_for"';

    # SSL Settings
    ssl_protocols TLSv1 TLSv1.1 TLSv1.2 TLSv1.3;
    ssl_prefer_server_ciphers on;

    # Локальные логи
    access_log /var/log/nginx/access.log main;
    error_log /var/log/nginx/error.log warn;

    # Отправка на syslog сервер
    access_log syslog:server={{ log_server }}:{{ log_server_port }},tag=nginx_access,severity=info main;
    error_log syslog:server={{ log_server }}:{{ log_server_port }},tag=nginx_error,severity=error;

    # Gzip Settings
    gzip on;
    gzip_vary on;
    gzip_proxied any;
    gzip_comp_level 6;
    gzip_types text/plain text/css text/xml text/javascript application/json application/javascript application/xml+rss application/rss+xml application/atom+xml image/svg+xml;

    # Virtual Host Configs
    include /etc/nginx/conf.d/*.conf;
    include /etc/nginx/sites-enabled/*;

    # Proxy Settings
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}

# Создадим шаблон logrotate-remote.j2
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
# Поскольку наше приложение работает без ошибок, файл nginx_error.log не будет создан. Чтобы сгенерировать ошибку, можно переместить файл веб-страницы, который открывает nginx - mv /var/www/html/index.html /var/www/ 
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


