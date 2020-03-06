You can set the apikey, apisecret and smstoken in the config.

**site/config/config.php**
```php
return [
    // other config settings ...
    'bnomei.mailjet.apikey' => 'YOUR-KEY-HERE',
    'bnomei.mailjet.apisecret' => 'YOUR-SECRET-HERE',
    'bnomei.mailjet.smstoken' => 'YOUR-TOKEN-HERE',
];
```

You can also set a callback if you use the [dotenv Plugin](https://github.com/bnomei/kirby3-dotenv).

**site/config/config.php**
```php
return [
    // other config settings ...
    'bnomei.mailjet.apikey' => function() { return env('MAILJET_APIKEY'); },
    'bnomei.mailjet.apisecret' => function() { return env('MAILJET_APISECRET'); },
    'bnomei.mailjet.smstoken' => function() { return env('MAILJET_SMSTOKEN'); },
];
```

## Settings

| bnomei.mailjet.              | Default        | Description               |            
|---------------------------|----------------|---------------------------|
| apikey | `null|callback` |  |
| apisecret | `null|callback` |  |
| smstoken | `null|callback` |  |