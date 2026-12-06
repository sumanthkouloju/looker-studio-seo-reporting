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
