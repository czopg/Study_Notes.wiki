* * *
[TOC]
* * *

SQL就是访问和处理关系数据库的计算机标准语言。
NoSQL数据库，也就是非SQL的数据库，包括MongoDB、Cassandra、Dynamo等等，它们都不是关系数据库。

### 关系数据库概述
SQL语言定义了这么几种操作数据库的能力：
* DDL：Data Definition Language，DDL允许用户定义数据，也就是创建表、删除表、修改表结构这些操作。通常，DDL由数据库管理员执行。
* DML：Data Manipulation Language，DML为用户提供添加、删除、更新数据的能力，这些是应用程序对数据库的日常操作。
* DQL：Data Query Language，DQL允许用户查询数据，这也是通常最频繁的数据库日常操作。

### MySQL
MySQL本身实际上只是一个SQL接口，它的内部还包含了多种数据引擎，常用的包括：
* InnoDB：一款支持事务的数据库引擎
* MyISAM：MySQL早期集成的默认数据库引擎，不支持事务。

MySQL接口和数据库引擎的关系就好比某某浏览器和浏览器引擎（IE引擎或Webkit引擎）的关系。

### 关系模型
关系数据库是建立在关系模型上的。而关系模型本质上就是若干个存储数据的二维表。表的每一行称为记录（Record），记录是一个逻辑意义上的数据。表的每一列称为字段（Column），同一个表的每一行记录都拥有相同的若干字段。字段定义了数据类型（整型、浮点型、字符串、日期等），以及是否允许为NULL。注意NULL表示字段数据不存在。

通常情况下，字段应该避免允许为NULL。不允许为NULL可以简化查询条件，加快查询速度，也利于应用程序读取数据后无需判断是否为NULL。

关系数据库的表和表之间需要建立“一对多”，“多对一”和“一对一”的关系，这样才能够按照应用程序的逻辑来组织和存储数据。

#### 主键
主键是关系表中记录的唯一标识，不允许重复，最好不要修改。主键的选取非常重要：主键不要带有业务含义，而应该使用BIGINT自增或者GUID类型。主键也不应该允许NULL。可以使用多个列作为联合主键，但联合主键并不常用。

#### 外键
关系数据库通过外键可以实现一对多、多对多和一对一的关系。外键既可以通过数据库来约束，也可以不设置约束，仅依靠应用程序的逻辑来保证。

外键通过定义外键约束实现的：
```SQL
ALTER TABLE students ADD CONSTRAINT fk_class_id FOREIGN KEY (class_id) REFERENCES classes (id);
```
删除一个外键约束：
```SQL
ALTER TABLE students DROP FOREIGN KEY fk_class_id;
```
删除外键约束并没有删除外键这一列。删除列是通过`DROP COLUMN ...`实现的。

多对多关系实际上是通过两个一对多关系实现的，即通过一个中间表，关联两个一对多关系。

#### 索引
* 索引是关系数据库中对某一列或多个列的值进行预排序的数据结构。（有几个索引就有几组排序，索引越多占用空间越大，插入速度越慢；查询的时候数据库自动分析然后挑一个最合适的索引）
* 索引的效率取决于索引列的值是否散列，即该列的值如果越互不相同，那么索引效率越高。
* 索引的优点是提高了查询效率，缺点是在插入、更新和删除记录时，需要同时修改索引，因此，索引越多，插入、更新和删除记录的速度就越慢。

创建多列索引：
```SQL
ALTER TABLE students ADD INDEX idx_name_score (name, score);
```
唯一索引：
```SQL
ALTER TABLE students ADD UNIQUE INDEX uni_name (name);
```
也可以只对某一列添加一个唯一约束而不创建唯一索引：
```SQL
ALTER TABLE students ADD CONSTRAINT uni_name UNIQUE (name);
```

### 查询数据
#### 条件查询
如果不加括号，条件运算按照NOT、AND、OR的优先级进行。字符串需要用单引号括起来。

使用<>判断不相等；使用LIKE判断相似。（name LIKE 'ab%'，%表示任意字符）

#### 投影查询
使用`SELECT *`表示查询表的所有列，使用`SELECT 列1, 列2, 列3`则可以仅返回指定列，这种操作称为投影。`SELECT`语句可以对结果集的列进行重命名。

#### 排序
如果score列有相同的数据，要进一步排序，可以继续添加列名：
```SQL
SELECT id, name, gender, score FROM students WHERE class_id = 1 ORDER BY score DESC, gender;
```

#### 分页查询
使用<u>`LIMIT <M> OFFSET <N>`</u>可以对结果集进行分页，每次查询返回结果集的一部分。

查询`LIMIT 3 OFFSET 0`表示，对结果集从0号记录开始，最多取3条。注意SQL记录集的索引从0开始。

分页查询的关键在于，首先要确定每页需要显示的结果数量pageSize（这里是3），然后根据当前页的索引pageIndex（从1开始），确定LIMIT和OFFSET应该设定的值：
* LIMIT总是设定为pageSize；
* OFFSET计算公式为pageSize * (pageIndex - 1)。

#### 聚合查询
对于统计总数、平均数这类计算，SQL提供了专门的聚合函数（5个），使用聚合函数进行查询，就是聚合查询：
`COUNT(), SUM(), AVG(), MAX(), MIN()`; MAX()和MIN()函数并不限于数值类型。

给列名设置一个别名，便于处理结果：
```SQL
SELECT COUNT(*) boys FROM students WHERE gender = 'M';
```
通过聚合查询获得总页数：
```SQL
SELECT CEILING(COUNT(*) / 3) FROM students;
```
“分组聚合”：
```SQL
SELECT class_id, COUNT(*) num FROM students GROUP BY class_id;
SELECT class_id, gender, COUNT(*) num FROM students GROUP BY class_id, gender;
```

#### 多表查询（尽量不使用）
`SELECT * FROM <表1> <表2>`

多表查询又称笛卡尔查询，要使用表名.列名这样的方式来引用列和设置别名，还允许给表设置一个别名：`FROM <表名1> <别名1>, <表名2> <别名2>`
```SQL
SELECT
    s.id sid,
    s.name,
    s.gender,
    s.score,
    c.id cid,
    c.name cname
FROM students s, classes c
WHERE s.gender = 'M' AND c.id = s.class_id;
```
使用多表查询可以获取M x N行记录；多表查询的结果集可能非常巨大，要小心使用。

#### 连接查询
连接查询是另一种类型的多表查询。连接查询对多个表进行JOIN运算。

内连接和外连接：
* INNER JOIN：（交集）只返回同时存在于两张表的行数据。
* LEFT OUTER JOIN：返回左表都存在的行。如果某一行仅在左表存在，那么结果集就会以NULL填充剩下的字段。
* RIGHT OUTER JOIN
* FULL OUTER JOIN：（全集）

比如：
```SQL
SELECT s.id, s.name, s.class_id, c.name class_name, s.gender, s.score
FROM students s
INNER JOIN classes c
ON s.class_id = c.id;
```
`SELECT ... FROM tableA ??? JOIN tableB ON tableA.column1 = tableB.column2;`

JOIN查询需要先确定主表，然后把另一个表的数据“附加”到结果集上；INNER JOIN是最常用的一种JOIN查询，它的语法是`SELECT ... FROM <表1> INNER JOIN <表2> ON <条件...>`；JOIN查询仍然可以使用WHERE条件和ORDER BY排序。

### 修改数据
关系数据库的基本操作就是增删改查，即CRUD：Create、Retrieve、Update、Delete。

#### INSERT
使用INSERT，我们就可以一次向一个表中插入一条或多条记录。
```SQL
INSERT INTO <表名> (字段1, 字段2, ...) VALUES (值1, 值2, ...), (值1, 值2, ...), ...;
```

#### UPDATE
```SQL
UPDATE <表名> SET 字段1=值1, 字段2=值2, ... WHERE ...;
```
在UPDATE语句中，更新字段时可以使用表达式，如SET score=score+10。

#### DELETE
```SQL
DELETE FROM <表名> WHERE ...;
```

### MySQL
#### 管理MySQL
```SQL
SHOW DATABASES;
CREATE DATABASE test;
DROP DATABASE test;
USE test;
SHOW TABLES;
DESC students;
SHOW CREATE TABLE students;     -- 查看创表语句
DROP TABLE students;
ALTER TABLE students ADD COLUMN birth VARCHAR(10) NOT NULL;
ALTER TABLE students CHANGE COLUMN birth birthday VARCHAR(20) NOT NULL; -- 修改birth列
ALTER TABLE students DROP COLUMN birthday;
```

#### 实用SQL语句
* 插入或替换

插入一条新记录，如果记录已经存在（根据主键id确定是否存在），就先删除原记录，再插入新记录。使用`REPLACE`：
```SQL
REPLACE INTO students (id, class_id, name, gender, score) VALUES (1, 1, '小明', 'F', 99);
```
* 插入或更新

使用`INSERT INTO ... ON DUPLICATE KEY UPDATE ...`，更新的字段由UPDATE指定：
```SQL
INSERT INTO students (id, class_id, name, gender, score) VALUES (1, 1, '小明', 'F', 99) ON DUPLICATE KEY UPDATE name='小明', gender='F', score=99;
```
* 插入或忽略

使用`INSERT IGNORE INTO ...`：
```SQL
INSERT IGNORE INTO students (id, class_id, name, gender, score) VALUES (1, 1, '小明', 'F', 99);
```
* 快照

即复制一份当前表的数据到一个新表，可以结合CREATE TABLE和SELECT：
```SQL
CREATE TABLE students_of_class1 SELECT * FROM students WHERE class_id=1;
```
* 写入查询结果集

结合INSERT和SELECT，将SELECT语句的结果集直接插入到指定表中：
```SQL
INSERT INTO statistics (class_id, average) SELECT class_id, AVG(score) FROM students GROUP BY class_id;
```
* 强制使用指定索引

使用`FORCE INDEX`，指定索引的前提是该索引必须存在：
```SQL
SELECT * FROM students FORCE INDEX (idx_class_id) WHERE class_id = 1 ORDER BY id DESC;
```

###  事务
把多条语句作为一个整体进行操作的功能，被称为数据库事务。数据库事务可以确保该事务范围内的所有操作都可以全部成功或者全部失败。

数据库事务具有ACID这4个特性：
* A：Atomic，原子性，将所有SQL作为原子工作单元执行，要么全部执行，要么全部不执行；
* C：Consistent，一致性，事务完成后，所有数据的状态都是一致的；
* I：Isolation，隔离性，如果有多个事务并发执行，每个事务作出的修改必须与其他事务隔离；
* D：Duration，持久性，即事务完成后，对数据库数据的修改被持久化存储。

使用`BEGIN`开启一个事务，使用`COMMIT`提交一个事务；如果COMMIT语句执行失败了，整个事务也会失败；可以用`ROLLBACK`回滚事务。

**隔离级别（Transaction Isolation Level）**

对于两个并发执行的事务，如果涉及到操作同一条记录的时候，可能会发生问题。因为并发操作会带来数据的不一致性，包括脏读、不可重复读、幻读等。数据库系统提供了4种隔离级别来让我们有针对性地选择事务的隔离级别，避免数据不一致的问题。

#### Read Uncommitted（级别最低，会遇到脏读、不可重复读、幻读）
一个事务会读到另一个事务更新后但未提交的数据，如果另一个事务回滚，那么当前事务读到的数据就是脏数据，这就是脏读（Dirty Read）。（两次读取到的数据不一致，这就是脏读。）

#### Read Committed（会遇到不可重复读、幻读）
一个事务可能会遇到不可重复读（Non Repeatable Read）的问题。

不可重复读是指，在一个事务内，多次读同一数据，在这个事务还没有结束时，如果另一个事务恰好修改了这个数据，那么，在第一个事务中，两次读取的数据就可能不一致。

#### Repeatable Read（会遇到幻读）
一个事务可能会遇到幻读（Phantom Read）的问题。

幻读就是没有读到的记录，以为不存在，但其实是可以更新成功的，并且，更新成功后，再次读取，就出现了。

#### Serializable（级别最高）
所有事务按照次序依次执行，因此，脏读、不可重复读、幻读都不会出现。其具有最高的安全性，但由于事务是串行执行，所以效率会大大下降，应用程序的性能会急剧降低。如果没有特别重要的情景，一般都不会使用Serializable隔离级别。

在MySQL中，如果使用InnoDB，默认的隔离级别是Repeatable Read。