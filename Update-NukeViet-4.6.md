### Update action_mysql.php:

* Update reCaptcha v3

```php
INSERT INTO nv4_vi_download_config (config_name, config_value) VALUES ('captcha_type', 'captcha')

DELETE FROM nv4_config WHERE lang = 'vi' AND module = 'down' AND config_name = 'captcha_type'
```