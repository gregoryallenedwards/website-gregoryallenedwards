# website-gregoryallenedwards

Static single-page site for `https://gregoryallenedwards.com`, hosted free on GitHub Pages.

## Deploy

Push to `main`; GitHub Pages (Settings → Pages → Deploy from branch `main`, `/ (root)`) publishes `index.html`. `CNAME` holds the custom domain and `.nojekyll` disables Jekyll. No build step.

## DNS (GoDaddy) — GitHub Pages records

| Type | Name | Value |
|---|---|---|
| A | @ | 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153 |
| AAAA | @ | 2606:50c0:8000::153, 2606:50c0:8001::153, 2606:50c0:8002::153, 2606:50c0:8003::153 |
| CNAME | www | gregoryallenedwards.github.io |

## Pre-change GoDaddy DNS backup (2026-12-06, no credentials)

| Type | Name | Data |
|---|---|---|
| A | @ | 15.197.225.128 (GoDaddy forwarding) |
| A | @ | 3.33.251.168 (GoDaddy forwarding) |
| A | hossupport | 15.197.225.128 |
| A | hossupport | 3.33.251.168 |
| NS | @ | ns13.domaincontrol.com. |
| NS | @ | ns14.domaincontrol.com. |
| CNAME | e-mail | email.secureserver.net. |
| CNAME | www | ghs.googlehosted.com. |
| CNAME | _googlehosted | ghs.googlehosted.com. |
| MX | @ | mx1.improvmx.com. (priority 10) |
| MX | @ | mx2.improvmx.com. (priority 20) |
| TXT | @ | google-site-verification=17ssOfi2EfnZdr5ySp2uYRuifTLV6cXUn7SgqSWKGdU |
| TXT | @ | v=spf1 include:secureserver.net -all |
| SOA | @ | ns13.domaincontrol.com. (managed) |

Forwarding before the change: `gregoryallenedwards.com` → `https://gregoryallenedwards.substack.com/` (301); `hossupport.gregoryallenedwards.com` → `https://gregoryallenedwards.substack.com/p/history-of-servitude-privacy-policy` (301).

## Warning

**Never delete or change** the `hossupport` subdomain forwarding/records (live Privacy Policy URL for *History of Servitude* on Apple App Store and Google Play) or any `MX`/`TXT`/email records (`support@gregoryallenedwards.com` is the live App Support contact). `this60.com` is a separate domain and out of scope.
