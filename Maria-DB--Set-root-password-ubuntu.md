MariaDB does not have a default password. When you install MariaDB, the root user password is typically set during the installation process. If no password was set, you might be able to log in as the root user without a password using:

bash
```
sudo mysql -u root
```
If you cannot log in, you might need to reset the root password. Here’s how you can do that:

Resetting the MariaDB Root Password
Stop the MariaDB service:

```
sudo systemctl stop mariadb
Start MariaDB in safe mode:
```
```
sudo mysqld_safe --skip-grant-tables &
```
Log in as the root user without a password:

```
mysql -u root

```
Set a new root password:

```
FLUSH PRIVILEGES;
ALTER USER 'root'@'localhost' IDENTIFIED BY 'new_password';
```
Replace 'new_password' with your desired password.
```
Exit MariaDB:
```
```
EXIT;
```
Stop the safe mode and restart the MariaDB service:
```
sudo systemctl stop mariadb
sudo systemctl start mariadb
```
Now, you should be able to log in using the new password:

```
mysql -u root -p
```
Enter the password you set when prompted.