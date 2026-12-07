# Privacy Policy

_Last updated: 7 December 2026_

This policy covers the area2bg Google Home integration ("the integration"), a private, non-commercial
integration that connects a self-hosted Home Assistant instance to Google Home so its owner can control
his own home by voice.

## Who can use it

The integration is for personal use by the area2bg owner and his household only. It is not offered to
the public.

## What data is processed

- **Account linking:** an OAuth token issued by the self-hosted Home Assistant instance, so Google can
  send commands on the linked user's behalf.
- **Device data:** names, types and current state of the devices explicitly exposed to Google
  (for example a thermostat or a TV), and the commands sent to them.

No other personal data is collected.

## How it is used

Data is used only to carry out voice commands and to report device state to Google Home. It is not
used for advertising, profiling or analytics.

## Sharing

Data is exchanged only between Google (Google Home / Google Assistant) and the self-hosted Home
Assistant instance. It is never sold or shared with any other third party. Google's processing is
governed by the [Google Privacy Policy](https://policies.google.com/privacy).

## Storage and retention

Device data stays on the owner's own server. Account-linking tokens are kept until the account is
unlinked.

## Unlinking and deletion

Unlink the integration in the Google Home app at any time; this revokes the token and stops all data
exchange.

## Contact

Questions about this policy: open an issue at
[github.com/area2bg/.github](https://github.com/area2bg/.github/issues).
