# Application Redundancy

## Mariadb Installation

`sudo apt install mariadb-server`

`mysql_secure_instalation`

For the most part, you want to answer yes to every question.

## Creating a user that can be used on multiple hosts

`CREATE USER 'sec440'@'%' IDENTIFIED BY 'Password';`

`FLUSH PRIVILEGES;`

## Creating Redundancy

### Master

`GRANT REPLICATION SLAVE ON *.* TO 'sec440'@'%' IDENTIFIED BY 'password';`

### Slave

`CHANGE MASTER TO MASTER_HOST='IP_OF_MASTER', MASTER_USER='sec440', MASTER_PASSWORD='password', MASTER_LOG_FILE='mariadb-bin.000001', MASTER_LOG_POS=Number;`