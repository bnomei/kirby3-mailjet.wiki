**PHP**

```php
$segmentID = mailjet()->segment('VIP'); // int
```

**Panel blueprints: select field**

This plugin provides two Site-Methods which you can use in select fields to query the mailjet api.
- `site()->mailjetContactslists()`
- `site()->mailjetSegments()`

```yaml
mj_segments:
  label: Mailjet Segments
  type: select
  options: query
  query:
    fetch: site.mailjetSegments
    text: "{{ arrayItem.text }}"
    value: "{{ arrayItem.value }}"
```