If you want to extend the functionality this plugin offers you can do so by working with the _Mailjet client_. This will give you full access to [mailjets php api](https://github.com/mailjet/mailjet-apiv3-php). Read more about in their [online docs](https://dev.mailjet.com/email/reference/).

```php
$mj = \Bnomei\Mailjet::singleton()->client();
// or just
$mj = mailjet()->client();
```