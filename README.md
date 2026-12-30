# Mezzo instances
This is the list of public [Mezzo](https://gitfield.org/fsky/mezzo) instances. You can find the JSON representation of this list in `instances.json`. For the human-readable version, see below.

## How do I add my own instance?
Submit an issue with the URL of your instance, and it will be added to the list. Submitted instances must follow the rules listed below.

## Public instance rules

1. Instances MUST be up-to-date. An instance that hasn't been updated in a month after a new release is considered unmaintained and is removed from the list.
2. Clearnet instances MUST be served via HTTPS (this doesn't apply to Tor, I2P, and Yggdrasil instances).
3. Instances using any DDoS Protection/MITM MUST be marked as such (eg: Cloudflare, DDoS-Guard).
4. Instances MUST NOT use any type of analytics.
5. Instances MUST publish their source code and set the PATCHES_URL environment variable if they run a modified version of Mezzo.
	- Any system whose goal is to modify the content served to the user (i.e web server HTML rewrite) is considered the same as modifying the source code.
6. Instances MUST NOT serve ads NOR promote products.

## List of instances

### Clearnet

| Name/URL | Country | ISP/hosting provider | Notes |
|-|-|-|-|
| [tenor.fsky.io](https://tenor.fsky.io/) | 🇵🇱 PL | OVH | Official instance operated by [FSKY](https://fsky.io/). |
| [tenor.nadeko.net](https://tenor.nadeko.net/) | 🇨🇱 CL | Movistar | Operated by [nadeko.net](https://nadeko.net/). |
| [mezzo.libre.tw](https://mezzo.libre.tw/) | 🇫🇷 FR | Orange | Operated by [libre.tw](https://libre.tw/). May have a CAPTCHA. |
| [mezzo.notbig.business](https://mezzo.notbig.business/) | 🇵🇱 PL | 1CentHost | Operated by [notbig.business](https://notbig.business/). May have a CAPTCHA. |
| [gif.nologs.lol](https://gif.nologs.lol/) | 🇫🇮 FI | servers.guru | Operated by [nologs.lol](https://nologs.lol/). May have a CAPTCHA on clearnet. |

### Tor

| Name/URL | Country | ISP/hosting provider | Notes |
|-|-|-|-|
| [tenorxfrvzsgjde6k3f64jen7fqr5mouk7qr7c3tptab5b5ohnwpniyd.onion](http://tenorxfrvzsgjde6k3f64jen7fqr5mouk7qr7c3tptab5b5ohnwpniyd.onion/) | 🇵🇱 PL | OVH | Official instance operated by [FSKY](http://fsky42e4xj4o4q7xiyxzodqvd75iwgztywxtbugdmixamrmui5l4vhid.onion/). |
| [gif.66hax2dyhoq3wjkz3gcxeesngclsyjuwu3rxnyjrvbdu27gy2hvxpdqd.onion](http://gif.66hax2dyhoq3wjkz3gcxeesngclsyjuwu3rxnyjrvbdu27gy2hvxpdqd.onion/) | 🇫🇮 FI | servers.guru | Operated by [nologs.lol](https://nologs.lol/). |

### I2P
None yet.

### Yggdrasil

| Name/URL | Country | ISP/hosting provider| Notes |
|-|-|-|-|
| [ygg.tenor.fsky.io](http://ygg.tenor.fsky.io/) | 🇵🇱 PL | OVH | Official instance operated by [FSKY](http://ygg.fsky.io/). |
| [tenor-ygg.nadeko.net](https://tenor-ygg.nadeko.net/) | 🇨🇱 CL | Movistar | Operated by [nadeko.net](https://nadeko.net/). |
