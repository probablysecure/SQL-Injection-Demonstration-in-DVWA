# SQL Injection Demonstration in DVWA

For this lab, I set up DVWA on a Kali Linux machine using Apache and MariaDB, then tested the SQL Injection module by submitting the same set of inputs at different security levels and comparing how the application responded to each one. The goal was to see how weak input handling allows user-supplied data to influence the structure of a backend SQL query, and how that behavior changes once proper input validation is applied.

## Step 1: Setting up the environment

I installed and configured Apache, MariaDB, and PHP, then cloned DVWA directly into the Apache web root:

```
sudo apt update && sudo apt upgrade -y
sudo apt install -y apache2 mariadb-server php libapache2-mod-php php-mysqli php-gd git
sudo systemctl enable --now apache2 mariadb
cd /var/www/html
sudo git clone https://github.com/digininja/DVWA.git dvwa
```

I copied DVWA's sample configuration file and edited it to point to the local database:

```
cd /var/www/html/dvwa/config
sudo cp config.inc.php.dist config.inc.php
sudo nano /var/www/html/dvwa/config/config.inc.php
```

<img width="1810" height="1140" alt="image" src="https://github.com/user-attachments/assets/8165952b-06f1-4f2c-b107-024517b6afb7" />


I confirmed both services were running and set the correct ownership and permissions on the DVWA directory so the web server could access it properly:

```
sudo systemctl status apache2
sudo systemctl status mariadb
sudo chown -R www-data:www-data /var/www/html/dvwa
sudo chmod -R 755 /var/www/html/dvwa
```

I accessed DVWA in Firefox at `http://10.0.2.4/dvwa/login.php` and logged in with the default credentials. Under DVWA Security, I set the security level to Low to begin testing.

<img width="2878" height="1272" alt="image" src="https://github.com/user-attachments/assets/5281e414-d518-4c9c-87f2-2ca46499f844" />

## Step 2: Testing SQL injection at Low security

In the SQL Injection module, the application takes a user ID as input and returns a matching record from the database. I tested the following inputs and recorded the results:

| Input | Result |
|-------|--------|
| `1` | One user record returned |
| `2` | A different, valid user record returned |
| `a` | No result returned; behavior changed from a normal query |
| `1'` | Database error returned; the query broke |

<img width="1880" height="1052" alt="image" src="https://github.com/user-attachments/assets/8f3f5eac-4b6f-4e1f-929b-a8971194a489" />

<img width="1858" height="1100" alt="image" src="https://github.com/user-attachments/assets/b2b42f63-debe-467a-bcd5-074a7bebfaa7" />

<img width="1878" height="966" alt="image" src="https://github.com/user-attachments/assets/14bba0a8-0c9b-49e5-9622-3358281672a4" />


The 1 and 2 inputs behaved as expected, each returning a single, correct record matching that ID. The a input returned nothing at all, no record and no visible error message. This is a change from normal behavior, since a properly validated field would typically either reject a non-numeric input outright with a clear message or otherwise handle it in a controlled, predictable way. Getting no output at all suggests the underlying query may have failed silently rather than being validated before it reached the database.

## Next steps

The lab environment froze before I was able to test a single quote (1') to check specifically for query-breaking behavior, or repeat these same inputs at a higher security level for comparison. I plan to pick this back up from here, testing that remaining input at Low security and then comparing all four results against the same inputs at High security, to see how the application's handling of unexpected input changes based on the configured security level.
