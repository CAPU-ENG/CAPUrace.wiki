#Development Environment

> This page is mostly for development environment setup.
> You are supposed to config LAMP/MAMP environment successfully, if not, please ask Google or someone else for help. 
> And you are also supposed to use Mac OS X, if not, the path may be a little different.

## Apache configuration

Create a new configuration file `capurace.conf` with following content under `/etc/apache2/other/`.
Remember to replace `<path/to/capurace>` with the path to your local capurace codebase. e.g. For me, it's `/Users/huxuan/Code/capurace`.

```
<VirtualHost *:80>
  ServerName capurace
  DocumentRoot [path/to/capurace]
  <Directory [path/to/capurace]>
    Require all granted
  </Directory>
</VirtualHost>
```

## Custom Host

Add the following line at the end of `/etc/hosts`.

```
127.0.0.1	capurace
```