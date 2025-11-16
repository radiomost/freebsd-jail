# FreeBSD
## Создание jail виртуальных машин

**Выполним создание двух jail виртуальных машин. 
На первой распложим nginx и Apace, а на второй, базу данных MySQL. Развернем виртуальные машины на одной хост-системе FreeBSD в гипервизоре Proxmox. Виртуальная машина с параметрами: RAM 4Gb, CPUx1, NVME 16G.**

FreeBSD поддержвиает управление jail:

### iocage — современный стандарт

**Плюсы:**

* Активно поддерживается и развивается (официально рекомендован многими сообществами FreeBSD).
* Управление через простые команды (iocage create, iocage start, iocage list и т.д.).
* Поддержка ZFS (снапшоты, клоны, квоты, rollback).
* Хранит конфигурацию jail в удобных JSON-файлах.
* Можно задавать свойства (ip4_addr, boot, mount_fdescfs, и т.д.) через CLI.
* Умеет быстро клонировать jail из шаблонов.
* Совместим с bsdinstall и официальными релизами FreeBSD.

**Минусы:**

* Требует ZFS (без него сильно теряет смысл).
* Немного тяжелее для понимания, чем "чистый **jail.conf**".


### ezjail — старый, но всё ещё рабочий

**Плюсы:**
* Простая концепция.
* Хорошо подходит для систем без ZFS.
* Легко отлаживать и понимать структуру.

**Минусы:**
* Фактически больше не развивается.
* Не поддерживает ZFS-фичи и новые возможности jail.conf.
* Сложнее интегрировать с современными средствами автоматизации.

### чистый jail.conf / service jail

**Плюсы:**
* Максимальный контроль и минимум зависимостей.
* Используется в системах, где требуется тонкая настройка.
* Отлично интегрируется со скриптами запуска **/etc/rc.d/jail**.

**Минусы:**
* Нет автоматизации: всё нужно прописывать вручную.
* Неудобно управлять большим количеством jail.


В 2025 году (и вообще последние несколько лет) наилучшей практикой для управления **jail** во **FreeBSD** считается использование **iocage**, но в данной статье пойдет описание про **jail.conf**

### Создаём структуру jail

Пусть все jail будут находятся в /usr/jails:

```bash
mkdir -p /usr/jails/web01
mkdir -p /usr/jails/mysql-master
```
Заливаем базовую систему внутрь jail и распаковываем:

```bash
fetch https://download.freebsd.org/releases/amd64/amd64/14.3-RELEASE/base.txz
tar -xpf base.txz -C /usr/jails/web01
tar -xpf base.txz -C /usr/jails/mysql-master
```

### Настраиваем /etc/rc.conf

```bash
# Managed by Ansible
hostname="freebsd-2"

ifconfig_vtnet0="up"

cloned_interfaces="bridge0"
ifconfig_bridge0="addm vtnet0 up"
ifconfig_bridge0_alias0="inet 10.115.64.177 netmask 255.255.254.0"

defaultrouter="10.115.64.1"

sshd_enable="YES"
pf_enable="YES"
pf_rules="/etc/pf.conf"

```

### Создаём конфиги web01.conf и mysql-master.conf

```bash
nano /etc/jail.conf.d/web01.conf
```

Обратите внимание, что в каждой конфигураци, мы создаем пару коннекторов **epair**.
Для  web01 epair0 (epair0а и epair0b). Для  mysql-master epair1 (epair1а и epair1b).
Коннекторы необходимы для подключения jail к bridg.

```yml
web01 {
    host.hostname = "web01";
    path = "/usr/jails/web01";
    mount.devfs;
    persist;
    vnet;
    vnet.interface = "epair0b";
    exec.start = "/bin/sh /etc/rc";
    exec.stop = "/bin/sh /etc/rc.shutdown";
    exec.clean;
    exec.consolelog = "/var/log/jail_web01.log";
    allow.raw_sockets = 1;
    allow.mount;
    allow.mount.devfs;
    allow.mount.procfs;
    allow.set_hostname = 0;

    exec.prestart += "ifconfig epair0 create up";
    exec.prestart += "ifconfig bridge0 addm epair0a up";
    exec.prestart += "ifconfig epair0a up";
    exec.poststop += "ifconfig epair0a destroy";
}
```

```bash
nano /etc/jail.conf.d/mysql-master.conf
```

```yml
mysql-master {
    host.hostname = "mysql-master";
    path = "/usr/jails/mysql-master";
    mount.devfs;
    persist;
    vnet;
    vnet.interface = "epair1b";
    exec.start = "/bin/sh /etc/rc";
    exec.stop = "/bin/sh /etc/rc.shutdown";
    exec.clean;
    exec.consolelog = "/var/log/jail_mysql-master.log";
    allow.raw_sockets = 1;
    allow.mount;
    allow.mount.devfs;
    allow.mount.procfs;
    allow.set_hostname = 0;

    exec.prestart += "ifconfig epair1 create up";
    exec.prestart += "ifconfig bridge0 addm epair1a up";
    exec.prestart += "ifconfig epair1a up";
    exec.poststop += "ifconfig epair1a destroy";
}
```
***Этот вариант сам создаёт epair перед запуском jail и удаляет после остановки. Так jail можно запускать одной командой, и интерфейсы будут создаваться автоматически.***


![](img/img4.jpg)

### Настроим сеть внутри jail

Отредактируем файл /usr/jails/web01/etc/rc.conf

```bash
hostname="web01"
ifconfig_epair0b="inet 10.115.64.178 netmask 255.255.254.0"
defaultrouter="10.115.64.1"
sshd_enable="YES"
```

Отредактируем файл /usr/jails/mysql-master/etc/rc.conf

```bash
hostname="mysql-master"
ifconfig_epair0b="inet 10.115.64.179 netmask 255.255.254.0"
defaultrouter="10.115.64.1"
sshd_enable="YES"
```

***Или без defaultrouter, если мы хотим полностью изолированную сеть (без выхода на хост). В этом случае можно опустить defaultrouter.***

### Запуск jail

Проверяем конфиг и запускаем::

```bash
service jail onestart web01
service jail onestart mysql-master
```

Проверяем список активных jail:

```bash
jls
```

![](img/img1.jpg)

Проверим IP внутри jail:

![](img/img2.jpg)

## Устанавливаем сервисы на web01

Заходим в jail

```bash
jexec web01 /bin/sh
```

Так как на прошлых шагах не добавили в /etc/resolve.conf куда резолвить запросы, добавляем это сейчас. 
Неоьбходимо в каждый jail добавить /etc/resolve.conf

```bash
nameserver 8.8.8.8
nameserver 1.1.1.1
```

Обновляем пакеты 

```bash
pkg update
pkg upgrade -y
pkg install -y nginx apache24
```

## Включаем службы при старте jail

Добавляем в /etc/rc.conf внутри jail:

```bash
syslogd_enable="NO"
nginx_enable="YES"
apache24_enable="YES"
```
## Изменяем порт у Apache

По умолчанию Apache слушает 80.
Редактируем **/usr/local/etc/apache24/httpd.conf**:

Найди строку:

```bash
Listen 80
```
Заменяем на 

```bash
Listen 8080
```

Запускаем сервисы

```bash
service nginx start
service apache24 start
```

```bash
sockstat -4 -l
```

![](img/img3.jpg)


## Устанавливаем MySQL

```bash
jexec mysql-master /bin/sh
```

Обновляем пакеты:

```bash
pkg update
pkg upgrade -y
```

Утснавливаем MySQL 80-ой версии:
```bash
pkg install -y mysql80-server
```
Включаем MySQL при старте jail

Необходимо добавь в /etc/rc.conf внутри jail:

```bash
mysql_enable="YES"
```
Запускаем MySQL

```bash
service mysql-server start
```

Проверим статус:

```bash
service mysql-server status
```

Сделаем, что бы MySQL слушал все ip

Находим, исправляем/добавляем строки:

```bash
[mysqld]
bind-address = 0.0.0.0
port = 3306
skip-networking = 0
```

## Клонируем Jail VM

### Останавливаем jail

```bash
service jail onestop web01
service jail onestop mysql-master
```

### Копируем каталоги jail’ов

Для этого достаточно создать их копии (с ключом **-a**):

```bash
cp -a /usr/jails/web01 /usr/jails/web02
cp -a /usr/jails/mysql-master /usr/jails/mysql-slave
```

Ключ **-a** сохраняет права, владельцев, ссылки и всё остальное.

### Создаем тестовые данные

Подключаемся к MySQL

```bash
mysql 
```

Создай базу данных

```bash
CREATE DATABASE freebsd_db DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

Перейди в эту базу

```bash
USE freebsd_db;
```

Создаем таблицу users

```bash
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(50) NOT NULL,
    email VARCHAR(100) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

Добавляем 10 тестовых записей

```bash
INSERT INTO users (username, email) VALUES
('alice', 'alice@example.com'),
('bob', 'bob@example.com'),
('charlie', 'charlie@example.com'),
('diana', 'diana@example.com'),
('edward', 'edward@example.com'),
('frank', 'frank@example.com'),
('grace', 'grace@example.com'),
('helen', 'helen@example.com'),
('ivan', 'ivan@example.com'),
('julia', 'julia@example.com');
```

Проверяем содержимое таблицы

```bash
SELECT * FROM users;
```
![](img/img4.jpg)

Проверяем, что настроен корректно из хост-системы MASTER:

```bash
[mysqld]
server-id = 1
log_bin = mysql-bin
bind-address = 0.0.0.0
```

Перезапускаем mysql-server

```bash
service mysql-server restart
```


Зафиксируем состояние binlog
(это важно для настройки slave)

```bash
mysql
FLUSH TABLES WITH READ LOCK;
SHOW MASTER STATUS;
```

![](img/img5.jpg)

## Копируем базу данных на slave (из хост-системы MASTER)

```bash
jexec mysql-master sh -c 'mysqldump -u root -p --all-databases --master-data > /tmp/dump.sql'

```

Копируем файл дампа базы данных на mysql-slave


```bash
cp /usr/jails/mysql-master/tmp/dump.sql /usr/jails/mysql-slave/tmp/dump.sql
```

Загружаем дамп в БД слейва

```bash
jexec mysql-slave sh -c 'mysql -u root -p < /tmp/dump.sql'
```

## Настройка на slave (mysql-slave)

```bash
nano /usr/local/etc/mysql/my.cnf
```
Добавить/исправить:

```bash
[mysqld]
server-id = 2
relay-log = relay-bin
read_only = 1
```

```bash
service mysql-server restart
```

```bash
CHANGE REPLICATION SOURCE TO
SOURCE_HOST='10.115.64.179',
SOURCE_PORT=3306,
SOURCE_USER='repl',
SOURCE_PASSWORD='PassW34Rd',
GET_SOURCE_PUBLIC_KEY=1,
MASTER_LOG_FILE='mysql-bin.000007',
MASTER_LOG_POS=1454;

START SLAVE;
```
Обращаю внимание, что **MASTER_LOG_FILE** и **MASTER_LOG_POS** берется из вывода **SHOW MASTER STATUS;** в базе данных **MASTER**.

![](img/img6.jpg)

Проверка репликации

```bash
SHOW SLAVE STATUS\G
```

![](img/img7.jpg)

```bash
Slave_IO_Running: Yes
Slave_SQL_Running: Yes
```

Если оба — **Yes**, значит репликация работает 

## Проверка работы репликации

Фиксируем текущее состояние базы данных на мастере и на реплике:

```bash
USE freebsd_db;
SHOW TABLES;
```
##### На MASTER

![](img/img8.jpg)

##### На SLAVE

![](img/img9.jpg)

Наблюдаем идентиное кол-во таблиц

На мастере создаем тестовую БД и таблицу:

```bash
USE freebsd_db;
CREATE TABLE test_table (id INT PRIMARY KEY AUTO_INCREMENT, name VARCHAR(50));
INSERT INTO test_table (name) VALUES ('hello slave');
```

## Проверяем состояние таблиц в обеих нодах

```bash
SHOW TABLES;
SELECT * FROM test_table;
```

##### На MASTER

![](img/img10.jpg)

##### На SLAVE

![](img/img11.jpg)

Видим, что таблицыи данные таблиц идентичны в обеих базах данных (MASTER и SLAVE).

# Настройка синхронизации по времени в Crone для сайта на Nginx и Apache (web01 и web02)

Фактически, два синхронизируемы сервиса находятся на одном общем хосте. Тогда наилучшим вариантом синхронизации было бы, синхронизация через общую папку на хосте. 
Но мы рассмотрим варинт, как будто jail находятся на разных хостах, будем их синхронизировать **rsync** по **SSH** + **Cron**.

На текущий момент мы имеем два сайта, публикуемых через Nginx и Apache.

### На jail WEB01

![](img/img12.jpg)

![](img/img13.jpg)


### На jail WEB02

![](img/img14.jpg)

![](img/img15.jpg)

По задумке, после синхронизации по времени (каждые 2 минуты) через Crone, на WEB01 и WEB02 должны появиться и обновляться страницы с IT высказываниями.

Мы не сделали на предыдущих шагах конфигурацию доступа к jail по ssh с ключом. Исправим.

### Изменяем способ аутентификации в web01 и web02

Находим строки и изменяем в файле `/etc/ssh/sshd_config`

```bash
PermitRootLogin yes
PubkeyAuthentication yes
PasswordAuthentication yes
```

Перезапускаем сервис

```bash
service sshd restart
```
Задаем пользователю `root` пароль:

```bash
passwd
```

### Генерируем ssh ключ без пароля `ed25519` добавляем на web01 и web02

```bash
ssh-keygen -t ed25519
```

Запускаем ssh агента, добавляем приватный ключ и проверяем что ключ добавился

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
ssh-add -l
```

Копируем публичный ключ в jail

```bash
ssh-copy-id root@10.115.64.178
ssh-copy-id root@10.115.64.180
```
При добавлении ключа, удаленная машина запросит добавить отпечаток в known_hosts и ввод пароля пользователя `root`

Запрещаем авторизацию от roor по логину и пароль. Аутентификация только по ключу.

Находим строки и изменяем в файле `/etc/ssh/sshd_config`

```bash
PermitRootLogin no
PasswordAuthentication no
```

Перезапускаем сервис

```bash
service sshd restart
```

Все. Ключи добавлены. Авторизация исправлена. Теперь мы можем выполнять действия на удаленных машинах (jail) без аутентификации по логину и паролю.

### rsync и добаление в crontab

По умолчанию, в FreeBSD отсутствует пакет `rsync`. Установим его на хостовой системе, web01 и web02.

```bash
pkg install rsync
jexec web01 pkg install rsync
jexec web02 pkg install rsync
```
Паккеты установлдены. Настраиваем crontab

```bash
crontab -e
```

Синхронизируем папку в локальную папку в хостовой системе с папками сайтов nginx и apache в **jail** с использованием помощи **rsync+ssh**

Добавляем строки

```bash
*/2 * * * * rsync -az --delete -e "ssh -i /root/.ssh/id_rsync -o StrictHostKeyChecking=no" /usr/local/www/nginx/ root@10.115.64.178:/usr/local/www/nginx-dist/
*/2 * * * * rsync -az --delete -e "ssh -i /root/.ssh/id_rsync -o StrictHostKeyChecking=no" /usr/local/www/apache/ root@10.115.64.178:/usr/local/www/apache24/data/
*/2 * * * * rsync -az --delete -e "ssh -i /root/.ssh/id_rsync -o StrictHostKeyChecking=no" /usr/local/www/nginx/ root@10.115.64.180:/usr/local/www/nginx-dist/
*/2 * * * * rsync -az --delete -e "ssh -i /root/.ssh/id_rsync -o StrictHostKeyChecking=no" /usr/local/www/apache/ root@10.115.64.180:/usr/local/www/apache24/data/
```

### Результат

## web01 nginx

![](img/img16.jpg)

## web01 apache

![](img/img17.jpg)

## web02 nginx

![](img/img18.jpg)

## web02 apache

![](img/img19.jpg)


# BONUS
## Остановка и удаление jail

```bash
service jail onestop web01
service jail onestop mysql
```

Удалить epair вручную (если не сработал exec.poststop):

```bash
ifconfig epair0a destroy
ifconfig epair1a destroy
```
