### Sending Campaigns: Basic

You can send a campaign via [SMTP](https://github.com/bnomei/kirby3-mailjet/wiki/SMTP-Email:-Sending-Transactional-E-Mails) to Mailjets "magic" contactlist e-mail address. You can find that e-mail address in the Mailjet dashboard when managing a specific contactslist. They look like this `abcdefghi@lists.mailjet.com`.

### Sending Campaigns: Segmentation and Schedules

Sending more complex campaigns consists of creating and/or updating a campaign object using the Mailjet API identified by an unique ID, setting the [contactslist](https://github.com/bnomei/kirby3-mailjet/wiki/Mailjet:-Contactslists), adding optional [segmentation](https://github.com/bnomei/kirby3-mailjet/wiki/Mailjet:-Segments) or schedules and later issuing tests or the publication. This plugin provides a [few helpers](https://github.com/bnomei/kirby3-mailjet/tree/master/examples/campaigndraft.php) to get you started.
