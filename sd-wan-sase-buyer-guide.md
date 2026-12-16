# SD-WAN & SASE, Explained for Buyers

*By Paul Dooley — enterprise technology sales (Verizon Enterprise, AT&T, Comcast Business); MS, IT Auditing & Cyber Security, Temple University. At AT&T I sold Dedicated Ethernet WAN, SASE, perimeter security, and hosted voice, so this is the buyer-side version: what these technologies replace, where the money actually moves, and the questions that separate a real proposal from a slide deck.*

## The one-sentence version

**SD-WAN** decides how traffic travels between your sites and the cloud. **SASE** adds cloud-delivered security — firewall, secure web gateway, zero-trust access — on top of that traffic. SD-WAN is about the road; SASE is about who gets stopped and checked along it.

## Why companies move

The classic design backhauled everything to a data center over private circuits (MPLS), where a central firewall inspected it. That worked when applications lived in the data center. It breaks when applications live in Microsoft 365, Salesforce, and AWS: branch traffic takes a long detour to headquarters and back, users feel it, and the private circuits are the most expensive bandwidth you own.

SD-WAN lets each site break traffic out locally over cheaper internet circuits while software — not a truck roll — decides, application by application, which path each flow takes. Voice gets the cleanest path; bulk backups get the cheap one; if a circuit degrades, traffic moves before users call the help desk.

The catch: local breakout means the central firewall no longer sees that traffic. That is the gap SASE fills, by moving inspection into a cloud security stack that follows the user and the site instead of sitting in one building.

## Where the savings actually come from

Be skeptical of any proposal that leads with a percentage. In practice, savings come from four places:

1. **Circuit mix.** Replacing or downsizing private circuits with business internet, sometimes keeping one private circuit for the traffic that truly needs it.
2. **Consolidated appliances.** One edge device (or a managed service) instead of separate router, firewall, and VPN concentrator refresh cycles at every site.
3. **Fewer truck rolls.** Central policy and zero-touch provisioning mean a new site or a policy change is a template push, not a site visit.
4. **Avoided downtime.** Application-aware failover across two circuits is usually worth more than the circuit savings — but only if someone has priced what an hour of downtime costs each site.

And where savings leak away: keeping the old circuits "just in case" past the migration, licensing tiers that jump when you turn on the security features you actually bought it for, and professional-services fees for a design that was never documented well enough to run.

## SD-WAN, SASE, or both?

- **Mostly site-to-site traffic, strong central security team:** SD-WAN alone may be enough, with inspection kept where it is.
- **Heavy SaaS use, many small sites, remote workforce:** SASE earns its keep — security policy follows people, not buildings.
- **Regulated data or strict inspection requirements:** the deciding question is where traffic is decrypted and inspected, and whether that satisfies your auditors. Get that answer in writing, not in a demo.

## Questions to ask any vendor

1. Which traffic breaks out locally, and what inspects it when it does?
2. What happens to voice calls when the primary circuit degrades — measured how, in the contract or in the brochure?
3. What is the all-in per-site cost at month 13 and month 37, including license tier changes?
4. Who runs this day to day — my team, or your NOC? What does the SLA actually commit to: circuit uptime, or application performance?
5. How do we exit? What configurations, policies, and logs do we keep if we leave?
6. Can you show me a customer with my site count and my application mix — and let me call them?

## The bottom line

SD-WAN and SASE are not magic; they are a reallocation — money moves from private circuits and site hardware to software, licensing, and whoever operates it. The deals that work start with an honest inventory: sites, circuits, contracts and their expiry dates, where traffic really goes, and what downtime costs. The deals that disappoint start with a discount percentage.

*Next in this series: hosted VoIP / UCaaS per-seat economics, and where telecom expense audits actually find money.*
