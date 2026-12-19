# accessiBe WordPress plugin: is it free, what does it really cost, and will it keep ADA lawsuits away? (all 4 plans, setup steps, and the overlay debate)

The accessiBe WordPress plugin is free to install, and that is where the free part ends. Everything the plugin does runs through accessiBe's paid accessibility service: a 7-day trial with no credit card required, then plans starting at **$490 a year** for a website under 1,000 unique pages. If you came searching for a free accessibility plugin, this isn't one, and the rest of this page explains what you'd actually be paying for, plus the criticism that has followed this category of product for years.

> **Quick pick:** most small and mid-size WordPress sites fit the Standard plan at $490/year. Before paying anything, run the free 7-day trial on your own site and judge the widget yourself. 👉 [Start the 7-day free accessWidget trial](https://try.accessibe.com/nhnegj1mlx0q) (no credit card required)

## accessiBe pricing for WordPress sites: all four plans

AccessiBe publishes four plans on its help pages, and the feature list is identical across all of them. What changes is your page budget. Every plan includes an accessibility statement and certification, adjustments for screen readers and keyboard navigation, the visitor-facing interface UI, monthly compliance audits, automatic daily scans, and cloud-side updates.

| Plan | Unique URLs covered | Annual price | Monthly price | Buy |
| --- | --- | --- | --- | --- |
| Standard | under 1,000 | $490/yr | $49/mo* | [Start Standard](https://try.accessibe.com/nhnegj1mlx0q) |
| Large | under 10,000 | $1,490/yr | $149/mo | [Start Large](https://try.accessibe.com/nhnegj1mlx0q) |
| Huge | under 100,000 | $1,990/yr | $199/mo | [Start Huge](https://try.accessibe.com/nhnegj1mlx0q) |
| Jumbo | under 1,000,000 | $3,490/yr | $349/mo | [Start Jumbo](https://try.accessibe.com/nhnegj1mlx0q) |

Two billing details worth knowing before you pick a tier:

- **Pages are counted by unique URL.** accessiBe's help pages define one unique URL as one page, and parameter variants count as the same page. `domain.com/about` plus `?param=value` versions of it is still one page. If your site runs on WordPress with query strings for filters or tracking, this works in your favor.
- **The monthly price for Standard has two official figures.** AccessiBe's help center lists $49/month, while the plugin's own FAQ on wordpress.org says "$490 a year (or $59/mo)." The annual number matches in both places. For monthly billing, confirm the figure on the checkout page. The gap matters: at $49/month you'd pay $588 over a year, so annual billing saves $98; if $59 applies, the gap grows to $218.

Prices shown here come from accessiBe's official pricing pages as of December 2026, and they're worth re-confirming at checkout since promos and page wording change.

## What the plugin actually does (and what it doesn't)

Once activated and connected to your accessiBe account, the plugin loads accessWidget, the company's AI-powered accessibility service. According to accessiBe, the service runs an automated audit of your site's code, applies session-based remediations so the site works with screen readers and full keyboard navigation, and rescans every 24 hours without touching your source code. Visitors also get a floating accessibility interface for adjusting font size, contrast, and stopping animations.

The honest framing, which one 2023 review on wordpress.org stated bluntly ("The only free thing is the plugin installation"), is that the plugin itself is a connector. It has no standalone free mode. Install it without an account and a paid plan, and nothing happens on your site. If you want a genuinely free accessibility improvement for WordPress, you'd be looking at manual accessibility plugins in a different category, which require you to fix headings, labels, and contrast yourself.

## How to install it (and the cache plugin gotcha)

Installation takes a couple of minutes on either WordPress.org or WordPress.com:

1. Search "Web Accessibility by accessiBe" in your plugin directory, or download the .zip from wordpress.org.
2. Go to **Plugins > Add New > Upload Plugin** (for the .zip route), select **Install Now**, then **Activate**.
3. Sign up inside the plugin (Google sign-in or email works).
4. Select your domain to start the 7-day free trial.
5. After the trial, choose a plan, then use **Customize Widget** to match the widget's appearance to your site design.

One quirk trips people up: if your site runs a caching plugin (W3 Total Cache, WP Super Cache, WP Rocket, Hyper Cache, Cachify and similar), the widget may not appear after activation. accessiBe's own support docs tell you to refresh or clear the cache so the change takes effect. If you don't see the widget five minutes after installing, check your cache plugin before assuming the setup failed.

## The overlay debate: read this before you pay

This is the part most installation guides skip, and it directly affects whether $490 a year is money well spent for you.

accessWidget belongs to a product category called accessibility overlays: a script added on top of your site that tries to fix accessibility issues automatically. The category has accumulated serious documented criticism:

- In **April 2025, the US Federal Trade Commission finalized an order requiring accessiBe to pay $1 million** over claims that its widget could make any website WCAG-compliant. The FTC's action targeted the marketing claims, not the legality of overlays themselves.
- Industry tracking of federal ADA website lawsuits counted 2,805 filings from January through September 2026, and **675 of them (about 24%) targeted sites that already had an accessibility widget installed**, nearly identical to the share across 2025. Installing an overlay has not reliably kept sites out of litigation.
- A peer-reviewed study presented at ACM ASSETS 2024 found that blind and low-vision participants frequently experienced conflicts between overlays and their own assistive technology, and surveyed screen reader users were significantly less likely to return to a site after encountering one.
- In October 2026, two accessibility specialists published independent testing of overlays used on US state government websites and found the automated fixes failed to resolve keyboard, link, form-label, and PDF barriers, and in some cases broke features that had worked without the overlay.
- More than 1,000 accessibility professionals, including contributors to the WCAG, ARIA, and HTML specifications, have signed a public fact sheet stating that overlays do not achieve compliance.

WordPress.org reviewers have raised the same points. A September 2025 review from a site manager reported that "the widget is adding a layer of complexity for screenreader users," and concluded that "there is no shortcut in accessibility." A 2022 review accuses the company of misleading marketing and links to a WP Tavern report about WordPress.org removing fake positive reviews for the plugin. I can't independently verify the specifics behind that reviewer's claims, but the underlying WP Tavern report exists and matches the pattern documented elsewhere.

To be fair, positive reviews exist too. One April 2024 reviewer wrote, "Though pricey, we feel like this plugin is well done and it helps us create a website that is truly more accessible for all users," and another called it a good job while wishing the pricing better matched competitors. The realistic takeaway: some organizations find value in it, others report no protection and worse screen reader experiences. Test it on your own site with your own keyboard and, if possible, a screen reader before committing to a year. 👉 [Try accessWidget free for 7 days on your own site](https://try.accessibe.com/nhnegj1mlx0q)

## The plugin's own track record

The wordpress.org listing itself looks healthy on the surface: version 2.14 updated December 2, 2026, 10,000+ active installations, a 4.1/5 rating across 33 reviews, tested compatible up to WordPress 7.1.5, and available in five languages. Two things stand out if you look at the changelog:

- **Security fixes are frequent.** Releases tagged as security or vulnerability fixes shipped in February 2025 (v2.6), October 2025 (v2.11), November 2025 (v2.12), February 2026 (v2.13), and December 2026 (v2.14), five in roughly 14 months. None of the disclosed details are public in the changelog, but the cadence is worth factoring in if your security policy is strict. Bugs can be reported through the plugin's Patchstack Vulnerability Disclosure Program.
- The plugin underwent a major rewrite in January 2025 (v2.0), adding in-site widget deployment, customization, accessibility statement generation, and direct plan purchasing.

## Who should buy it, and who shouldn't

Based on the verified pricing and the documented criticism, here's how I'd decide:

- **You need a compliance statement quickly, your budget allows $490/year, and you understand automated fixes have limits.** Start with the free trial, watch how the widget behaves with a keyboard and screen reader, and only then pay. 👉 [See accessiBe's plans and start your trial](https://try.accessibe.com/nhnegj1mlx0q)
- **Your site is small, personal, or budget-sensitive.** A paid overlay is hard to justify at this price point. Free manual accessibility plugins plus your own fixes (proper headings, form labels, contrast, keyboard testing) address the machine-detectable portion of WCAG at zero cost.
- **You run a large site.** Count your unique URLs first (remember: parameter variants count as one page), then move up from Standard to Large, Huge, or Jumbo accordingly.

Three things to confirm before paying: whether the monthly price at checkout matches the $49 or $59 figure, whether your URL count fits the tier you picked, and whether the widget's 7-day trial left your site working well with a keyboard alone. An overlay is not illegal, but as the FTC order and the lawsuit data above show, it also isn't a substitute for fixing your site's actual accessibility problems.
