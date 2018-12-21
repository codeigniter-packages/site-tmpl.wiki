If you need HTTP access to something then you need add config `secure-http:false` as below

```php

{
    "require": {
        "codeigniter/framework":"3.1.4",
        "hautelook/phpass": "^1.1"
    },
    "config": {
        "secure-http": false
    },
     "repositories": {
        "local": {
            "type": "composer",
            "url": "http://satis.atbyd.com"
        },
        "packagist": {
            "type": "composer",
            "url": "https://packagist.phpcomposer.com"
        }
    }
}


```

- https://getcomposer.org/doc/06-config.md#secure-http
