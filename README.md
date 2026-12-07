# email-query

> **Archived.** This is now `kamutiv.com/talk`, a small AWS Lambda app in
> [nickumia/world, `infra/email-query`](https://github.com/nickumia/world/tree/main/infra/email-query).
> Each talk gets its own email list, its own link and its own QR code.

A simple server/client to collect email addresses to which send presentation materials.

## Why it moved

The idea was to start a local server at the end of a talk, so people in the room could leave their email to get
the slides. Running it on a laptop meant depending on whatever network the venue had: unknown Wi-Fi, client
isolation, and no reliable DNS name for people's phones to reach. A small hosted API behind the website removes
all of that: people scan a QR code and the form works on any network.
