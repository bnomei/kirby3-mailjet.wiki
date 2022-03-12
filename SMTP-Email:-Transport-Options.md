This plugin comes with [sensible defaults](https://github.com/bnomei/kirby3-mailjet/blob/master/index.php#L10) for your Mailjet SMTP configuration. If needed you can override them using your `site/config/config.php` File.

```php
$smtpTransportOptions = mailjet()->transport();
```

## Sending Kirby Panel emails via Postmark

If you want to make Kirby use Postmark to send emails like the *password reset* from panel you have to set global `auth` and `email` config values. Thanks to @texnixe for your [support on this one](https://github.com/bnomei/kirby3-postmark/issues/2).

**site/config/config.php**
```php
return [
    // …other settings
    'auth' => [
        'methods' => ['password', 'password-reset'],
        'challenge' => [
            'email' => [
                'from'     => 'mailjet@example.com', // your verified mailjet sender
                'fromName' => 'Example Name',
            ]
        ]
    ],
    'email' => [
        'transport' => [
            'type' => 'smtp',
            'host' => 'in-v3.mailjet.com',
            'port' => 587,
            'security' => 'tsl',
            'auth' => true,
            'username' => 'username',
            'password' => 'password',
        ]
    ]
];
```

## Settings

| bnomei.mailjet.              | Default        | Description               |            
|---------------------------|----------------|---------------------------|
| email | `array` | mailjet specific default transport options for Kirbys mail helper |