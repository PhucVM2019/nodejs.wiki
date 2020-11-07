npm init
npm install express mysql body-parser --save;

vào mysql Tạo 1 Table:
```sql
drop database LearnNodejs;
create database LearnNodejs;
use LearnNodejs;
CREATE TABLE IF NOT EXISTS `customers` (
  id int(11) NOT NULL PRIMARY KEY AUTO_INCREMENT,
  email varchar(255) NOT NULL,
  name varchar(255) NOT NULL,
  active BOOLEAN DEFAULT false
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

select * from customers;
```

lỗi connect database Mysql: 
khi kết nối vs 1 user mới trong mysql 
```sql
/*sqlMessage: 'Client does not support authentication protocol requested by server; consider upgrading MySQL client',*/
ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password  BY '0000';
FLUSH PRIVILEGES;

SELECT * FROM mysql.user a WHERE User = 'root';
select * From mysql.user
```
