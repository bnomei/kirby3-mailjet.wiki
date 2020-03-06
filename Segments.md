**PHP**

```php
$segmentID = mailjet()->segment('VIP'); // int
```

**Panel blueprints: select field**

This plugin provides two site methods `site()->mailjetContactslists()` and `site()->mailjetSegments()` which you can use in select fields to query the mailjet api.

```yaml
mj_contactslists:
  label: Mailjet Segments
  type: select
  options: query
  query:
    fetch: site.mailjetSegments
    text: "{{ arrayItem.text }}"
    value: "{{ arrayItem.value }}"
```