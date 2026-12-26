# Thon Becker Status

Public status page for [status.thonbecker.biz](https://status.thonbecker.biz), powered by [Upptime](https://upptime.js.org).

Configuration lives in [`.upptimerc.yml`](./.upptimerc.yml). Setup CI rewrites this README with live status after the first successful run.

Monitored servers and services:

| Service    | URL                                    |
| ---------- | -------------------------------------- |
| Website    | https://thonbecker.biz                 |
| App        | https://app.thonbecker.biz             |
| Booking    | https://booking.thonbecker.biz         |
| Vault      | https://vault.thonbecker.biz/alive     |
| Photos API | https://photos-api.thonbecker.biz/ping |
| Photos     | https://photos.thonbecker.biz          |
| Search     | https://search.thonbecker.biz          |
| n8n        | https://n8n.thonbecker.biz             |

Search and n8n sit behind Cloudflare Access. Their checks treat the Access login redirect as up and do not prove the backends behind login answered.
