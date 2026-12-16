# Mehedi Hassan

**WordPress infrastructure, hosting and incident response**

I'm a WordPress support engineer in managed hosting (Rocket.net, now part of Hosting.com). Since 2017 I've worked on more than 20,000 WordPress sites. Most of my day is tracing a slow page, a 5xx or a broken checkout through Cloudflare, nginx, PHP-FPM and MySQL, then proving the fix holds.

The tools below come out of that work. Each one runs against real WordPress, WooCommerce, nginx or PHP-FPM in CI, uses synthetic data only, and states what it does not cover.

## Tools for WordPress hosting

| Tool | What it answers | Try it |
| --- | --- | --- |
| [wp-bisect](https://github.com/iammehedi1/wp-bisect) | Which plugin, plugin pair or theme breaks this page? A WP-CLI package that bisects with signed per-request plugin skips, so visitors never see a deactivated plugin. | [Explainer](https://iammehedi1.github.io/wp-bisect/) |
| [cache-blockers](https://github.com/iammehedi1/cache-blockers) | Why is this page not cached, and which plugin did it? Attributes Set-Cookie, no-cache headers, sessions and DONOTCACHEPAGE to the plugin that sent them. | [Demo](https://iammehedi1.github.io/cache-blockers/) |
| [slowlog-lens](https://github.com/iammehedi1/slowlog-lens) | Which plugin is holding the PHP workers? Reads PHP-FPM slowlogs, names the plugin or theme, classifies the wait (HTTP, DB, disk) and draws a flame graph. | [Analyzer](https://iammehedi1.github.io/slowlog-lens/) |
| [fpm-capacity-planner](https://github.com/iammehedi1/fpm-capacity-planner) | How many PHP-FPM workers does this server need? Measured worker memory plus an Erlang C queueing model and an access-log replay that estimates 504 risk. | [Planner](https://iammehedi1.github.io/fpm-capacity-planner/) |
| [edge-log-triage](https://github.com/iammehedi1/edge-log-triage) | Who is hitting wp-login and xmlrpc, and what rule stops them? Turns access logs into reviewed Cloudflare WAF, nginx limit_req and fail2ban rules. | [Analyzer](https://iammehedi1.github.io/edge-log-triage/) |
| [nginx-wp-lint](https://github.com/iammehedi1/nginx-wp-lint) | Will this nginx config break WordPress? A rule pack for what `nginx -t` misses, plus a location-matching simulator checked against real nginx. | [Linter](https://iammehedi1.github.io/nginx-wp-lint/) |
| [wp-hosting-doctor](https://github.com/iammehedi1/wp-hosting-doctor) | Is this site healthy from the hosting side? `wp hosting doctor` checks autoload, OPcache, object cache, cron and Action Scheduler queues, read-only. | [Sample report](https://iammehedi1.github.io/wp-hosting-doctor/) |
| [woo-cache-check](https://github.com/iammehedi1/woo-cache-check) | Is the page cache safe for a WooCommerce store? A GitHub Action that fails when one shopper's cart or session leaks to another. | [Report](https://iammehedi1.github.io/woo-cache-check/) |
| [dns-cutover-workbench](https://github.com/iammehedi1/dns-cutover-workbench) | Is it safe to switch DNS yet? Compares authoritative and recursive answers, plans TTL changes and checks HTTPS on the new IPs. | [Workbench](https://iammehedi1.github.io/dns-cutover-workbench/) |
| [wp-migration-verify](https://github.com/iammehedi1/wp-migration-verify) | Did the migration lose anything? Compares snapshots and catches serialized data broken by a naive search-replace. | [Report](https://iammehedi1.github.io/wp-migration-verify/) |
| [request-path-inspector](https://github.com/iammehedi1/request-path-inspector) | Where did this request go? A DevTools panel for redirect chains, cache layers, Server-Timing and cache-key headers. | [Demo](https://iammehedi1.github.io/request-path-inspector/) |

## Labs and case studies

- [WordPress Incident Lab](https://github.com/iammehedi1/wp-incident-lab): Five WordPress outages reproduced in CI under k6 load (PHP-FPM pool saturation, InnoDB row lock waits, a hung partner API, a PHP memory fatal, autoload bloat), with the logs an engineer would read and the fix verified under load. [Incident console](https://iammehedi1.github.io/wp-incident-lab/)
- [WooCommerce Performance Case Study](https://github.com/iammehedi1/woocommerce-performance-case-study): a mobile variable-product page measured before and after a small mu-plugin, with Lighthouse CI medians and the parts that did not improve. [Case study](https://iammehedi1.github.io/woocommerce-performance-case-study/)
- [WordPress VPS Blueprint](https://github.com/iammehedi1/wordpress-vps-blueprint): Ansible for isolated WordPress sites on Ubuntu 24.04 (nginx, a PHP-FPM pool per site, MariaDB, backups with a tested restore). [Walkthrough](https://iammehedi1.github.io/wordpress-vps-blueprint/)
- [Incident Timeline](https://github.com/iammehedi1/incident-timeline): turns timestamped log evidence into customer updates and blameless postmortems. [Demo](https://iammehedi1.github.io/incident-timeline/)
- [Turnstile Contact Gateway](https://github.com/iammehedi1/turnstile-contact-gateway): a contact form backend with Turnstile verification, rate limits and retried, signed delivery. [Simulation](https://iammehedi1.github.io/turnstile-contact-gateway/)

## How these are built

- Real stacks in CI: WordPress, WooCommerce, nginx, PHP-FPM and MariaDB run in GitHub Actions. Numbers on the demo pages come from those runs.
- Read-only by default. Anything that changes a site says so first.
- Synthetic data only: reserved domains, documentation IP ranges, fictional stores.
- Each README compares the tool with existing ones and lists its limits.

## Find me

[mehediwp.com](https://mehediwp.com/) · [LinkedIn](https://www.linkedin.com/in/itzmehedi/)
