ДЗ №1. Работа с уровнями изоляции транзакции в PostgreSQL
1. Создание проекта
Проект bananaflow-19790902. Вместо ВМ в облаке использовал локальную ВМ в Ubuntu на ней Debian 11 (4 vCPU, 4 ГБ RAM).

```
serge@otus1:~$ free
               total        used        free      shared  buff/cache   available
Mem:         4009164      472176     3455948       26820      331464     3536988
Swap:        4008956           0     4008956
serge@otus1:~$ lscpu | grep CPU
CPU op-mode(s):                          32-bit, 64-bit
CPU(s):                                  4
On-line CPU(s) list:                     0-3
Model name:                              QEMU Virtual CPU version 2.5+
CPU family:                              15
NUMA node0 CPU(s):                       0-3

```


2. Настройка SSH-доступа
```
serge@otus1:~$ eval "$(ssh-agent -s)"
Agent pid 4592
serge@otus1:~$ echo $SSH_AUTH_SOCK
/tmp/ssh-WWqulpM1fYR4/agent.4591
serge@otus1:~$ ssh-add -l
The agent has no identities.
serge@otus1:~$ ssh-add deploy-bot
Identity added: deploy-bot (serge@otus1)
serge@otus1:~$ ssh-add -l
256 SHA256:Ryjo8cehk08Bk/Xu7jyukyFCmvzUbDHR+BfGeWzpo5U serge@otus1 (ED25519)
```

3. Установка PostgreSQL
```
sudo apt install -y postgresql
root@otus1:/home/serge# su - postgres
postgres@otus1:~$ psql
psql (16.11 (Ubuntu 16.11-0ubuntu0.24.04.1))
Type "help" for help.

postgres=# \c
You are now connected to database "postgres" as user "postgres".
```
4. Подключение к PostgreSQL

подключился по SSH с ноутбука, открыл 2 сессии и в каждой запустил psql от имени postgres:

```
serge@otus1:~$ sudo bash
[sudo] password for serge: 
root@otus1:/home/serge# su - postgres
postgres@otus1:~$ psql
psql (16.11 (Ubuntu 16.11-0ubuntu0.24.04.1))
Type "help" for help.

postgres=# \c
You are now connected to database "postgres" as user "postgres".

```

5. Работа с транзакциями
откючение автокоммита в обеих сессиях:
```
postgres=# \set AUTOCOMMIT off
postgres=# \echo :AUTOCOMMIT
off
```
Сессия 1, создание таблицы и данных:

```
postgres=# create table shipments(id serial, product_name text, quantity int, destination text);
CREATE TABLE
postgres=*# insert into shipments(product_name, quantity, destination) values('bananas', 1000, 'Europe');
INSERT 0 1
postgres=*# insert into shipments(product_name, quantity, destination) values('coffee', 500, 'USA');
INSERT 0 1
postgres=*# commit;
COMMIT
```

Звёздочка в приглашении =*# показывает, что при выключенном автокоммите psql сам открыл транзакцию.

6. Изучение уровней изоляции
Текущий уровень изоляции в обеих сессиях read committed (по умолчанию). show при выключенном автокоммите открывает транзакцию, поэтому завершил её commit и начал новую в обеих сессиях:

```
postgres=# show transaction isolation level;
 transaction_isolation
-----------------------
 read committed
(1 row)

postgres=*# commit;
COMMIT
postgres=# begin;
BEGIN
```
Сессия 1:

postgres=*# insert into shipments(product_name, quantity, destination) values('sugar', 300, 'Asia');
INSERT 0 1
Сессия 2:
```

postgres=*# select * from shipments;
 id | product_name | quantity | destination
----+--------------+----------+-------------
  1 | bananas      |     1000 | Europe
  2 | coffee       |      500 | USA
(2 rows)
```
Новой записи нет. Транзакция сессии 1 ещё не зафиксирована, а PostgreSQL ни на одном уровне не показывает чужие незафиксированные изменения (грязного чтения нет).

Сессия 1 выполнила commit;, затем сессия 2 снова:

```

postgres=*# select * from shipments;
 id | product_name | quantity | destination
----+--------------+----------+-------------
  1 | bananas      |     1000 | Europe
  2 | coffee       |      500 | USA
  3 | sugar        |      300 | Asia
(3 rows)
```

Теперь запись sugar видна, хотя транзакция сессии 2 та же самая. В read committed снимок данных берётся заново перед каждым запросом, поэтому второй select видит всё, что зафиксировано к его началу (неповторяющееся чтение / фантом допустимы).

7. Эксперименты с уровнем изоляции Repeatable Read
Сессия 2 завершила предыдущую транзакцию commit;. В обеих сессиях начал транзакции с уровнем repeatable read:

```
postgres=# begin;
BEGIN
postgres=*# set transaction isolation level repeatable read;
SET
postgres=*# show transaction isolation level;
 transaction_isolation
-----------------------
 repeatable read
(1 row)
```

Сессия 1:
```

postgres=*# insert into shipments(product_name, quantity, destination) values('bananas', 2000, 'Africa');
INSERT 0 1
Сессия 2:

postgres=*# select * from shipments;
 id | product_name | quantity | destination
----+--------------+----------+-------------
  1 | bananas      |     1000 | Europe
  2 | coffee       |      500 | USA
  3 | sugar        |      300 | Asia
(3 rows)
```
Новой записи нет: транзакция сессии 1 не зафиксирована.

Сессия 1 выполнила commit;, сессия 2 снова:

```
postgres=*# select * from shipments;
 id | product_name | quantity | destination
----+--------------+----------+-------------
  1 | bananas      |     1000 | Europe
  2 | coffee       |      500 | USA
  3 | sugar        |      300 | Asia
(3 rows)
```
Запись по-прежнему не видна, хотя уже зафиксирована. В repeatable read снимок берётся один раз, при первом запросе транзакции, и действует до её конца. Первый select сессии 2 выполнился до коммита сессии 1, поэтому строки Africa в снимке нет. В PostgreSQL этот уровень защищает и от неповторяющегося чтения, и от фантомов.

Сессия 2 завершила транзакцию и снова выполнила запрос:

```

postgres=*# commit;
COMMIT
postgres=# select * from shipments;
 id | product_name | quantity | destination
----+--------------+----------+-------------
  1 | bananas      |     1000 | Europe
  2 | coffee       |      500 | USA
  3 | sugar        |      300 | Asia
  4 | bananas      |     2000 | Africa
(4 rows)
```
Запись видна: select выполнился в новой транзакции (уровень снова read committed по умолчанию) с новым снимком, в который попали все зафиксированные к этому моменту изменения.

