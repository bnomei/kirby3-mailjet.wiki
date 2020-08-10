**Sending a SMTP E-Mail with Authentification**

Read more about [sending E-Mails with Kirby 3](https://getkirby.com/docs/guide/emails) in the docs. To send emails via SMTP you need to use [special transport options](https://github.com/bnomei/kirby3-mailjet/wiki/SMTP-Email:-Transport-Options).

```php
$success = kirby()->email([
    'from' => new \Kirby\Cms\User([
        'email' => 'mailjet@example.com', // your verified mailjet sender
        'name' => 'Roger Rabbit', // your name
    ]),
    'to' => 'roger@rabbit.us', // regular or Mailjets "magic" Contactlist-E-Mail
    'subject' => 'Subject Text',
    'body' => [
        'html' => '<h1>Headline</h1><p>Text</p>',
        'text' => "Headline\n\nText",
    ],
    'transport' => mailjet()->transport(), // <---- Mailjet SMTP Servers
])->isSent();
```

**Sending E-Mails on development Servers**

A common solution for catching all out going emails in development servers is setting the SMTP transport to a service like [Mailtrap](https://mailtrap.io). Alternatively you can use the `bnomei.mailjet.trap` option on your development server specific config file to set an email address and in code check for it's existence.

```php
$success = kirby()->email([
    'from' => ...,
    'to' => mailjet()->trap() ?? 'roger@rabbit.us',
    ...
```