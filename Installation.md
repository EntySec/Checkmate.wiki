This is a guide for setting up requirements and installing the Fishnet Framework on your system.

## Basic Requirements

* Unix-like operating system is needed for Fishnet Framework.
* Python version `>= 3.7` should be installed on your operating system.
* MySQL installation is required to set up Fishnet databases.

## Install Python

On most Unix-like operating systems like Linux, python is pre-installed, and you do not need to install it manually. For apt-based Unix-like operating systems, you can use these commands to install python3.

```shell
apt-get install -y python3 python3-pip
```

## Install MySQL

On most Unix-like operating systems like Linux, python is pre-installed, and you do not need to install it manually. For apt-based Unix-like operating systems, you can use these commands to install mysql.

```shell
apt-get install -y mysql libmysqlclient-dev
```

## Set up MySQL

Here is a guide about how to set up MySQL client and database.

* `service start mysqld`
* `mysql -u root`
    * `SET PASSWORD FOR 'root'@'localhost' = PASSWORD('<password>');`
    * `FLUSH PRIVILEGES;`
    * `create database fishnet;`

## Install Fishnet

This command should be used to install the latest stable release version of Fishnet Framework.

```shell
pip3 install git+https://github.com/EntySec/Fishnet
```

## Conclusion

For moving to the next step, read [[Using Fishnet]].