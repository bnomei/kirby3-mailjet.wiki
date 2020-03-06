This plugin comes with [sensible defaults](https://github.com/bnomei/kirby3-mailjet/blob/master/index.php#L10) for your Mailjet SMTP configuration. If needed you can override them using your `site/config/config.php` File.

```php
$smtpTransportOptions = mailjet()->transport();
```

## Settings

| bnomei.mailjet.              | Default        | Description               |            
|---------------------------|----------------|---------------------------|
| email | `array` | mailjet specific default transport options for Kirbys mail helper |