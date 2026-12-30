<p align="center">
  <a href="https://www.fleeticc.com"><img src="https://www.fleeticc.com/logo.png" alt="Fleeticc" height="64"></a>
</p>

# Fleeticc Status

Live health of the services behind [Fleeticc](https://www.fleeticc.com), GPS fleet tracking in Sri Lanka.

[![Uptime CI](https://github.com/m-ahmed-anwer/fleeticc-status/actions/workflows/uptime.yml/badge.svg)](https://github.com/m-ahmed-anwer/fleeticc-status/actions/workflows/uptime.yml)
[![Static Site CI](https://github.com/m-ahmed-anwer/fleeticc-status/actions/workflows/site.yml/badge.svg)](https://github.com/m-ahmed-anwer/fleeticc-status/actions/workflows/site.yml)

## [Live status](https://m-ahmed-anwer.github.io/fleeticc-status): <!--live status--> **🟩 All systems operational**

<!--start: status pages-->
<!--end: status pages-->

## What is checked

| Service | What a green result means |
| --- | --- |
| Website | [fleeticc.com](https://www.fleeticc.com) opens |
| Web App | The customer login page opens |
| API | The API used by the web and mobile apps answers |
| Main Database | Accounts, vehicles and settings can be read |
| GPS Database | Trip and location history can be read |
| GPS 1R, 5R / 8R / OBD, S5L, GS10G | The service for that tracker model accepts connections |

The database and GPS checks go through the API, so they also turn red when the API is down.

## How it works

- GitHub Actions checks every service about every 5 minutes. GitHub can delay a check when it is busy.
- An outage opens an [issue](https://github.com/m-ahmed-anwer/fleeticc-status/issues) here, and recovery closes it.
- Uptime and response times are saved in this repository and shown on the status page.

To add or change a check, edit [`.upptimerc.yml`](./.upptimerc.yml). The workflow files are generated, so don't edit them.

## Need help?

Call [076 824 2884](tel:+94768242884) or email [info@fleeticc.com](mailto:info@fleeticc.com).

Powered by [Upptime](https://github.com/upptime/upptime), under the [MIT license](./LICENSE). Uptime data is under the [Open Database License](./history/LICENSE).
