Code Configuration
===
Some information about the database and the encryption of cookies are not provided in the code, so after cloning the code, we have to do the following configurations.

Run `cp application/config/database.sample.php application/config/database.php` in your root directory, open `database.php`, and find the following lines.
```
$db['default']['username'] = '';
$db['default']['password'] = '';
```
Write in the username and password of the database.


Run `cp application/config/config.sample.php application/config/config.php` in your root directory, open `config.php`, and find the following lines.
- `$config['sess_encrypt_cookie'] = FALSE;` Change `FALSE` into `TRUE`;
- `$config['encryption_key'] = '';` Insert the ecryption key into the quotes;


