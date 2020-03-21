**PHP**

```php
$listID = mailjet()->contactslist('My Newsletter'); // int
```

**Panel blueprints: select field**

This plugin provides two Site-Methods/Collections which you can use in select fields to query the mailjet api.
- `site()->mailjetContactslists()` and `kirby()->collection('mailjetContactslists')`
- `site()->mailjetSegments()` and `kirby()->collection('mailjetSegments')`

```yaml
mj_contactslists:
  label: Mailjet Contactslists
  type: select
  options: query
  query:
    fetch: kirby.collection('mailjetContactslists')
    text: "{{ arrayItem.text }}"
    value: "{{ arrayItem.value }}"
```

### Managing Contactslists

```php
$email = 'client@example.com';
$listID = mailjet()->contactslist('My Newsletter'); // int
$force = false;

mailjet()->subscribeToContactslist($email, $listID, [
    'Name' => get('name')
], $force);
mailjet()->unsubscribeFromContactslist($email, $listID);
mailjet()->removeFromContactslist($email, $listID);

mailjet()->excludeContactFromAllCampaigns($email);
```

### Managing Contact Properties

```php
$email = 'client@example.com';

// get key-value array
$props = mailjet()->getContactProperties($email);

// 'name' does not exist yet 
$doesNotExistYet = A::get($props, 'name'); // => null

// create
// https://dev.mailjet.com/email/reference/contacts/contact-properties/
$success = mailjet()->createContactProperty('name', 'str');

// set
$props['name'] = 'Mr. Robot';
$success = mailjet()->setContactProperties($email, $props);
```

> IMPORTANT: The `setContactProperties()` will **not** create missing properties but fail if encountering them. You have to manually create them with `createContactProperty()` or the Mailjet dashboard.