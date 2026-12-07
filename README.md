# Looker Studio SEO Reporting (GA4 + Search Console)

A write-up of the multi-site SEO dashboard I built at The Akshaya Patra Foundation (2026), which combined **GA4** and **Google Search Console** across five websites and replaced manual monthly reporting for leadership. Organisation data and screenshots are not included.

## Problem
Five properties, two data sources each, and monthly numbers compiled by hand in spreadsheets.

## How I structure it
The layout below is my standard approach; the exact pages varied by site.

**Data sources**
- Search Console (site and URL impression tables) for each property
- GA4 for each property (sessions, engaged sessions, key events by landing page and channel)

**Pages**
1. **Overview:** clicks, impressions, CTR, average position and organic sessions, with period-over-period comparison, plus a property selector.
2. **Queries:** top queries, branded vs non-branded split (regex on brand terms), striking-distance queries (positions 8–20).
3. **Landing pages:** organic sessions and key events by page, joined with Search Console clicks.

**Techniques**
- Blended data on landing page / date
- Calculated fields: CTR, branded flag, content-group from URL path
- Date-range and property controls

## Result
One shared dashboard instead of a manual monthly report, so leadership could check SEO performance for all five sites at any time.

## Skills shown
Looker Studio · GA4 · Google Search Console · data blending · KPI design · stakeholder reporting

---

## Sample: quarterly Search Console review (Jun–Aug 2026)
A three-month review of three sites I managed: **Site A** (main organisation site), **Site B** (temple site) and **Site C** (new project site). Sites are anonymised and only percentage changes are shown. It's an example of how I read and report search data, not a claim that these changes came from my work.

**Method**
- Google Search Console → Performance → Web search, 1 Jun – 31 Aug 2026, no filters.
- Monthly clicks and impressions summed from the device breakdown (more precise than the rounded summary cards); CTR recalculated as clicks ÷ impressions.
- Each finding comes with a recommended action, ordered by how much traffic is at stake.

**Headline numbers (June → August)**
| | Clicks | Avg position |
|---|---|---|
| Site A | −4.1% | 6.7 → 7.6 |
| Site B | −6.1% | 4.4 → 4.6 |
| Site C | **+22.0%** (grew every month; CTR +17%) | 6.3 → 6.6 |
| All three | −0.4% (flat) | 5.9 → 6.5 |

**Findings and actions**
- **Seasonality, not decline:** impressions spiked about 16% in July around a major festival, then fell back in August. Action: compare against Sept–Oct before treating it as a ranking problem.
- **Desktop slipping:** desktop average position worsened on Site A (9.3 → 12.5) and dropped sharply on Site C in August (7.3 → 11.4) while mobile held. Action: check desktop rendering, templates and Core Web Vitals.
- **Structural win:** the careers page on Site A grew impressions +279% and clicks +197%, and kept growing after July, so the gain looks durable.
- **Brand demand:** Site C's brand query clicks rose +37.5% at a steady position of about 1.3.
