**PHP**

```php
$segmentID = mailjet()->segment('VIP'); // int
```

**Panel blueprints: select field**

This plugin provides two Site-Methods/Collections which you can use in select fields to query the mailjet api.
- `site()->mailjetContactslists()` and `kirby()->collection('mailjetContactslists')`
- `site()->mailjetSegments()` and `kirby()->collection('mailjetSegments')`

```yaml
mj_segments:
  label: Mailjet Segments
  type: select
  options: query
  query:
    fetch: kirby.collection('mailjetSegments')
    text: "{{ arrayItem.text }}"
    value: "{{ arrayItem.value }}"
```