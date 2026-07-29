# curtisleopardo.net

Professional CEO bio page for Curtis Leopardo, Founder & CEO of Leopardo Efficiency.
One static page, no build step. Job: rank #1 for "Curtis Leopardo" and present the
CEO-of-a-real-company identity ahead of everything else.

**Live:** https://curtisleopardo.net

## The rule for this page

Everything on it is verifiable fact pulled from **leopardoefficiency.com**. Keep it that
way. No unconfirmed figures, no in-progress deals, nothing outside the Leopardo Efficiency
scope. This page may be read by public-sector buyers doing due diligence — accuracy is the
protection. If a claim can't be sourced to the company site or public record, it doesn't go on.

## Files

| File                  | Purpose                                        |
|-----------------------|------------------------------------------------|
| `index.html`          | The whole page.                                |
| `curtis-leopardo.png` | Headshot (referenced locally, no hotlinks).    |
| `CNAME`               | Binds the custom domain. Don't delete.         |
| `sitemap.xml`         | Homepage + image entry for crawlers.           |
| `robots.txt`          | Allows crawl, points to sitemap.               |

## Deploy

Static files — updating = replacing. Commit to `main`, GitHub Pages redeploys in ~1 min.

**GitHub:** Settings -> Pages -> Source: Deploy from branch, `main` / root.
Custom domain: `curtisleopardo.net`. Enable Enforce HTTPS once the cert issues.

**Namecheap DNS** (Domain List -> Manage -> Advanced DNS). Delete the default parking +
URL-redirect records first, then set:

| Type  | Host | Value                     | TTL       |
|-------|------|---------------------------|-----------|
| A     | @    | 185.199.108.153           | Automatic |
| A     | @    | 185.199.109.153           | Automatic |
| A     | @    | 185.199.110.153           | Automatic |
| A     | @    | 185.199.111.153           | Automatic |
| CNAME | www  | thevdoaigency.github.io   | Automatic |

DNS can take minutes to ~24h. If you hit a cached NXDOMAIN, flush and test on cellular.

## Index it

1. Google Search Console -> add `curtisleopardo.net` -> verify (TXT record in Namecheap).
2. URL Inspection -> https://curtisleopardo.net -> Request Indexing.
3. Sitemaps -> submit the full URL https://curtisleopardo.net/sitemap.xml

## Handoff to Curtis (Namecheap Change Ownership)

Free, near-instant, no 60-day wait, no DNS downtime.

1. Curtis creates a Namecheap account and gives you its email address.
2. Domain List -> Manage (on curtisleopardo.net) -> Sharing & Transfer tab -> Change Ownership.
3. Enter Curtis's Namecheap email/username -> Change -> enter your password ->
   select Registrant Contact.
4. Curtis accepts via the email invite (instant if he's enabled
   Profile -> Security -> Automatically accept ownership of domains).

Note: the change is final. To reverse it, the new owner has to push it back.

## Placeholder

- `REPLACE-CURTIS-LINKEDIN` in the schema `sameAs` — add Curtis's personal LinkedIn or
  delete that line.
