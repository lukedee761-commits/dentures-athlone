# Athlone Dental Repair Service (Dentures Dental Laboratories) — Demo Homepage

Demo website built to pitch web design services to **Dentures Dental Laboratories**, trading as **Athlone Dental Repair Service**, 17 Church Street, Athlone, Co. Westmeath.

- **Live demo:** https://dentures-athlone.vercel.app
- **Status:** UNAPPROVED DEMO — `noindex` meta + `robots.txt Disallow: /` are ON deliberately. Remove both only when the business approves a real launch.
- **Local preview:** `powershell -ExecutionPolicy Bypass -File serve.ps1` → http://localhost:8086

## Verified facts used (public sources, July 2026)
| Fact | Source |
|---|---|
| Trading name "Athlone Dental Repair Service" | Golden Pages |
| Registered/directory name "Dentures Dental Laboratories" | irelands-advisor, ireland-bd directories |
| Address 17 Church Street, Athlone ("Church st" on Golden Pages, "17" from directories) | Golden Pages + directories — CONFIRM number with client |
| Phone (090) 647 2714 | Golden Pages |
| Mobile (086) 248 9092 | Golden Pages |
| Email athlonedentalrepair@gmail.com | Golden Pages |
| Serves Dublin and Westmeath areas | Golden Pages description |

## To confirm with the client before launch
- Street number (17) and premises details
- Turnaround times — NO same-day/one-hour claim was made (site says "call for turnaround")
- Exact services (repairs core is verified; relines/adjustments phrased as "ask us")
- Whether they serve dental practices as well as the public
- Opening hours (none published — omitted)
- Owner/technician name and qualifications (IDC registration if applicable)

## Launch checklist
1. Client approves content and supplies corrections/photos.
2. Remove `<meta name="robots" content="noindex, nofollow">` from index.html.
3. Replace robots.txt with one that allows crawling + add sitemap.
4. Point their domain at Vercel; update canonical/og URLs.
