---
title: Securing Wren:AM Perimeter
date: 2026-12-30
excerpt: |
  Most Wren:AM deployments use only a fraction of the endpoints the server provides.
  Learn how to expose just those and keep the rest away from the internet.
sidebar: false
---

<Post>

Wren:AM has a long history and supports many protocols, from OpenID Connect and SAML 2.0 to standards that hardly anyone uses today.
Every one of them comes with its own endpoints, and most deployments need only a few.
If your proxy forwards everything to Wren:AM, you are exposing all of them.

We recommend that you **route only the endpoints you know you use, and block everything else**.


## Upgrade First

In December, we released fixes for six vulnerabilities in Wren:AM.
If you are not running [Wren:AM 15.3.2](https://github.com/WrenSecurity/wrenam/releases/tag/15.3.2) yet, **upgrade now**.

| CVE | Affected area | Fixed in |
| --- | --- | --- |
| [CVE-2026-142005](https://github.com/WrenSecurity/wrenam/security/advisories/GHSA-qqrh-c575-4356) | Legacy user interface (JATO) | 15.3.1 |
| [CVE-2026-145776](https://github.com/WrenSecurity/wrenam/security/advisories/GHSA-wg7h-fc6p-977x) | Legacy `/authservice` endpoint | 15.3.2 |
| [CVE-2026-145777](https://github.com/WrenSecurity/wrenam/security/advisories/GHSA-qv76-xvqj-fh88) | Legacy `/jaxrpc` endpoint | 15.3.2 |
| [CVE-2026-146485](https://github.com/WrenSecurity/wrenam/security/advisories/GHSA-cgxp-jh6x-pv6v) | Legacy `/jaxrpc` endpoint | 15.3.2 |
| [CVE-2026-146980](https://github.com/WrenSecurity/wrenam/security/advisories/GHSA-gjr2-ph6j-4q4h) | Policy agent `/cdcservlet` endpoint | 15.3.2 |
| [CVE-2026-152671](https://github.com/WrenSecurity/wrenam/security/advisories/GHSA-cwrx-m6rw-cfcx) | OAuth 2.0 client authentication | 15.3.2 |

Five of the six are in legacy or policy agent endpoints that many deployments do not use at all.
Where those endpoints were not reachable from the internet, an attacker on the internet could not call them directly.


## Why It Matters Now

AI tools have made it much faster to search large codebases for vulnerabilities.
Code that nobody had looked at for years is now being examined, by security researchers and by attackers.
This helps us find and fix problems sooner, but it also shortens the time you have to react.

We are working on further fixes and will publish them as usual, together with security advisories.
A restricted perimeter reduces your exposure to problems that are not fixed, or not even known, yet.


## Allow Only What You Use

Put a reverse proxy, load balancer or web application firewall in front of Wren:AM and deny all paths by default.
Then allow the endpoints that your users and applications need.
For a typical deployment, the list is short:

* **Login pages:** `/XUI/`, `/UI/Login` and `/UI/Logout`
* **REST API for the login pages:** `/json/authenticate`, `/json/sessions`, `/json/serverinfo` and `/json/users`
* **OAuth 2.0 and OpenID Connect:** the endpoints that your clients call, such as `/oauth2/authorize` and `/oauth2/access_token`
* **SAML 2.0:** the endpoints from the metadata you share with your partners

Make the administration endpoints reachable only from your management network, for example through a separate internal hostname.
Policy agents and other Wren:AM servers may need some of the legacy endpoints, so let them connect from known addresses or over the internal network.

The following nginx configuration shows the idea for Wren:AM deployed under `/auth`.
Use it as a starting point and adjust it to your deployment:

```nginx
# Reject paths that the proxy and the web container could interpret differently
if ($request_uri ~* "^[^?]*(;|\\\\|%2f|%5c|%3b|%25|%00)") {
    return 400;
}

# Deny everything by default
location /auth/ {
    return 403;
}

# Login pages
location /auth/XUI/ {
    proxy_pass http://wrenam;
}
location ~ ^/auth/UI/(Login|Logout)$ {
    proxy_pass http://wrenam;
}

# REST API used by the login pages
location ~ ^/auth/json/(realms/root/(realms/[^/]+/)*)?(authenticate|sessions|serverinfo/[^/]+|users(/.*)?)$ {
    proxy_pass http://wrenam;
}

# OAuth 2.0 and OpenID Connect
location ~ ^/auth/oauth2/(realms/root/(realms/[^/]+/)*)?(authorize|access_token|userinfo|connect/(jwk_uri|endSession)|\.well-known/openid-configuration)$ {
    proxy_pass http://wrenam;
}

# SAML 2.0, only if you use it
location ~ ^/auth/(SSORedirect|SSOPOST|Consumer)/metaAlias/ {
    proxy_pass http://wrenam;
}
```

A few things to watch for:

* **Do not skip the first rule.** Web containers ignore path parameters, so a proxy and Wren:AM can disagree on what the path actually points to.
* **Make sure the proxy cannot be bypassed.** Wren:AM itself must not be reachable from the internet.
* **Log before you block.** Check the access logs for endpoints missing from your list, and test login, logout and federation before you enforce the rules.

The [Security Hardening](https://docs.wrensecurity.org/wrenam/latest/deployment/hardening.html) guide lists the endpoints by purpose with the recommended access for each group.
It also covers default accounts, keys, cookies and other settings worth reviewing.

Restricting access does not replace updates.
The endpoints you do expose still need to be patched, so watch our [security advisories](https://github.com/WrenSecurity/wrenam/security/advisories) and install new releases promptly.


## What Comes in Wren:AM 16

The best way to protect an endpoint nobody uses is not to have it.
For the upcoming Wren:AM 16 release, we have decided to be more aggressive with legacy components and either remove them or disable them by default.

If you still depend on a legacy protocol or endpoint, now is a good time to plan the migration.
[Let us know](/community/contact) what you use, so that we can take it into account.

</Post>
