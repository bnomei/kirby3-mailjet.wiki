**Sending a SMTP E-Mail with Authentification**

Read more about [sending E-Mails with Kirby 3](https://getkirby.com/docs/guide/emails) in the docs. To send emails via SMTP you need to use [special transport options](https://github.com/bnomei/kirby3-mailjet/wiki/SMTP-Email:-Transport-Options).

```php
$success = kirby()->email([
    'from' => 'mailjet@example.com', // you verified mailjet sender
    'to' => 'roger@rabbit.us', // regular or Mailjets "magic" Contactlist-E-Mail
    'subject' => 'Subject Text',
    'body' => [
        'html' => '<h1>Headline</h1><p>Text</p>',
        'text' => "Headline\n\nText",
    ],
    'transport' => mailjet()->transport(), // <---- Mailjet SMTP Servers
])->isSent();
```