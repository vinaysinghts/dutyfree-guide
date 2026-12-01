# Research: duty-free price sources we are allowed to use

_Researched 2026-12-01. Status: findings and a recommendation; no code changes yet.
Not legal advice: quotes are from each site's own terms on the date above, and terms change._

## The question

Which duty-free liquor price sources do the owners **let** us use in a free web and mobile app,
without scraping around a block (ADR-0004, ADR-0011) and without breaking a site's terms
(problems log #19)? Candidates: published price lists or catalogues, affiliate or partner
programmes, official APIs, open datasets, and aggregators that license their data.

Priority airports: AMS, BLR, DXB, BSL, then large Indian and European hubs and Gulf or Asian
transit hubs.

## The short answer

1. **No airport retailer we checked publishes a licence that lets a third party reuse its prices.**
   The best case is silence on scraping plus "written consent needed to reproduce content". The
   worst case (Adani One, which runs Mumbai and five other Indian airports) names price
   collection as forbidden.
2. **No price-comparison aggregator licenses duty-free prices.** Every "duty-free comparison" we
   found is editorial (travel blogs, magazines) and is itself copyrighted.
3. **The one source that says yes today is open data: Open Food Facts and its Open Prices
   project** (ODbL, commercial use allowed). It has almost no duty-free prices, but it fits our
   crowdsourced pipeline and our cross-airport product matching.
4. So the legitimate supply has three parts: **open data for product identity, our own crowd
   prices, and written permission from individual retailers.** Nothing else on the list survives
   a terms read.

## Ranked sources

Ranked by how practical they are for us now: legal certainty first, then the airports covered,
then effort.

| Rank | Source | Airports | Terms say | Cost or how to get it | Data quality |
|---|---|---|---|---|---|
| 1 | **Open Food Facts + Open Prices** | Any (crowd) | Allowed, incl. commercial, with attribution and share-alike | Free. Daily dumps, Parquet, REST API | Product data strong. Duty-free prices near zero today |
| 2 | **Written permission, retailers with no anti-scraping clause**: BIAL (BLR), Heinemann (FRA, VIE, BER, DUS…), iShopChangi (SIN), GMR (DEL, HYD) | BLR, FRA, VIE, SIN, DEL, HYD + more | Reuse needs prior written consent; nothing forbids asking | Free if granted. One email each | High: retailer's own live prices, often INR |
| 3 | **Avolta affiliate (World Duty Free, impact.com and FlexOffers)** | UK airports (LHR, LGW, MAN…) | Linking for commission is the point of the programme | Free to apply. 4% to 5.6% commission | Links, not a confirmed product feed |
| 4 | **Written permission, retailers whose terms forbid price collection**: Adani One (BOM, AMD, JAI, LKO, IXE, TRV), Fraport (FRA portal), Dubai Duty Free (DXB) | BOM and Adani group, DXB | Forbidden without written consent | Only by partnership | High if granted; low odds |
| 5 | **Editorial price lists** (e.g. Esquire India's Delhi Duty Free lists) | DEL | Publisher's copyright; secondhand copy of the retailer's data | n/a | Months old, no SKU or barcode |
| 6 | **Travel-retail research firms** (Generation Research, m1nd-set and similar) | Market level | Licensed reports | Paid subscription | Market sizes and shopper surveys, not shelf prices |

Airports not covered by any of the above: **AMS** (see notes), **BSL** (Avolta, so it rides on
the separate Avolta feed request), **DOH** (terms not yet read).

## Source details

### 1. Open Food Facts and Open Prices (use now)

- **What it holds.** Open Prices records one price per product per shop per day: barcode
  (`product_code`) or category, `price`, `currency`, `date`, discount flags, and the shop as an
  OpenStreetMap object (`location_osm_id`, `location_osm_type`). Each price can point to a
  **proof**: a photo of a receipt or a price tag. That is the same evidence our photo-first
  review queue already asks for (ADR-0006, ADR-0007). About 352k prices today, mostly
  supermarkets in France, Italy and Germany
  ([Hugging Face dataset](https://huggingface.co/datasets/openfoodfacts/open-prices)).
- **Terms.** Open Food Facts [terms of use](https://world.openfoodfacts.org/terms-of-use): the
  database is under the [ODbL](https://opendatacommons.org/licenses/odbl/1.0/), and "the
  licences are free licences that authorize the use and reproduction of the content for all
  purposes, including commercial use", subject to "attribution and the sharing under the same
  condition of derivative works". Photos are CC BY-SA. The Open Prices
  [data guide](https://openfoodfacts.github.io/open-prices/guides/data/) says to "comply with the
  OdBL licence, mentioning the source of your data". API use needs an identifying User-Agent and
  is rate-limited per endpoint
  ([support FAQ](https://support.openfoodfacts.org/help/en-gb/12-api-data-reuse/94-are-there-conditions-to-use-the-api)).
- **How to get it.** Daily gzipped JSONL dumps at `prices.openfoodfacts.org/data/` (prices,
  proofs, locations, products), Parquet on Hugging Face, and a REST API
  ([API guide](https://openfoodfacts.github.io/open-prices/guides/API/)); writes need a free
  account token.
- **Quality.** Strong for product identity: barcodes, brand, volume. This is what cross-airport
  matching needs (see the BIAL note in the outreach plan: our BLR data mixes real EAN-13 codes
  with SAP codes). Weak for duty-free prices: we found no airport shops in the sample.
- **The catch: share-alike.** If we merge Open Prices rows into our price table and show the
  result publicly, the merged table is a "derivative database" and must also be offered under
  ODbL. That is fine for crowd data (we would want to share it anyway) but **not** for data a
  retailer gives us under a private permission. Design implication below.
- **Unverified.** Whether Open Prices accepts an airport duty-free shop as a location. The data
  shows `shop=*` OSM objects, so a duty-free shop mapped in OSM probably works. Ask the
  maintainers before relying on it.

### 2. Retailers whose terms need consent but don't forbid asking

These sites say "don't reproduce our content without written permission" and say nothing
specific against an identified, low-rate feed. A yes from them is a clean source.

- **BIAL, bengaluruairport.com (BLR).** Already drafted as B2 in the project's outreach plan
  (`outreach/avolta-data-access-plan.md`, kept outside the public repo). Co-owns the shop
  with Avolta and already syndicates the catalogue. Still the best single ask.
- **Gebr. Heinemann, heinemann-shop.com.** Covers BER, DTM, DUS, FRA, HAM, HAJ, GRZ, VIE, SZG,
  BUD, BLQ, KUN, VNO in its airport picker; partners listed at IST, SYD and others
  ([partner page](https://www.heinemann-shop.com/en/global/heinemann-and-me-partner-benefits)).
  [T&Cs](https://www.heinemann-shop.com/en/global/terms-and-conditions) section I para 5: "All
  image rights and trademarks are held by Gebr. Heinemann… Use of these without express permission
  is prohibited." We found no scraping or data-mining clause in the parts read verbatim.
  Prices are EUR, Click & Collect at the airport. **Ask for a feed; do not scrape.** Best
  European ask because one yes covers about 15 airports.
- **iShopChangi (SIN).** [T&Cs](https://www.ishopchangi.com/en/support/faq/terms-and-conditions)
  clause 19.2: any "republication" of website material "without CAG's prior written consent is
  prohibited". Clause 18.5 pulls in separate Terms of Use we have not read yet. Good transit-hub
  ask for India to Europe and Australia routes.
- **GMR: Delhi Duty Free (DEL) and Hyderabad Duty Free (HYD).** Delhi's site lists liquor with INR
  price filters and a Shop and Collect service for international passengers
  ([FAQ](https://delhidutyfree.co.in/default/shop-and-collect-faq)). We found no terms-of-use page,
  only "© GMR Airports Ltd. All Rights Reserved". **No terms page is not permission.** Copyright
  is reserved, so ask. One GMR contact may cover DEL and HYD, and GMR also has Goa.

### 3. Avolta affiliate: World Duty Free (UK)

- Active on [impact.com and FlexOffers](https://www.affilitizer.com/programs/worlddutyfree.com),
  4% to 5.6% commission and a 30-day cookie
  ([FlexOffers listing](https://www.flexoffers.com/affiliate-programs/world-duty-free-uk-affiliate-program/)).
- An affiliate programme is permission to **link and earn**, not to copy the catalogue. A feed
  is only usable if the network offers one in the programme terms; the listings do not mention one.
- Useful for us as **an Avolta relationship that already exists**: once approved, the network
  account manager is a named contact inside Avolta, which helps the separate Avolta feed request.
  UK airports are off our priority list, so this is a door-opener, not a data source.
- Recap from the earlier plan: the shopdutyfree programme for India (Cuelinks) is paused and
  Spain-only, and "Shop Duty Free CA" is Canada-only.
- Same caution as ADR-0019 (Reddit): taking commission makes the
  app commercial, which changes what other sources allow. Decide this before applying.

### 4. Retailers whose terms forbid it

- **Adani One (BOM, AMD, JAI, LKO, IXE, TRV).** The platform terms
  ([clause 4, Licence and access](https://www.adanione.com/terms-and-conditions/food-and-beverages))
  exclude "any collection and use of any product listings, descriptions, or prices" and "any use
  of data mining, robots, or similar data gathering and extraction tools". Clause 14 bars using
  the site "for any revenue-generating endeavour". The
  [duty-free terms](https://www.adanione.com/terms-and-conditions/duty-free) say Adani Digital
  Labs is only an aggregator for the shops. Prices are INR, pre-order prices with a 10% saving.
  **No scraper.** Only a partnership with Adani Digital Labs would work, which is a long shot
  for a free app.
- **Frankfurt (Fraport) shop.** The portal terms
  ([section 4.1 and 6](https://www.frankfurt-airport.com/en/footer/termsofuse.html)) allow
  access "only… using an Internet browser" and need "written consent" to reproduce content. The
  shop's own GTC is unread. Heinemann (rank 2) covers FRA anyway, so go there.
- **Dubai Duty Free (DXB).** Settled in ADR-0016: commercial use forbidden, traveller-only.

### 5 and 6. Editorial lists and research firms

- **Esquire India** publishes dated Delhi Duty Free price lists (for example a whisky list
  updated 15 Jul 2026), "sourced directly from the official Delhi Duty Free… price list". They are
  the publisher's copyrighted articles about someone else's data, and stale within weeks.
  Usable only as a sanity check when reviewing crowd submissions, never as a source.
- **Generation Research, m1nd-set and similar** sell market sizing and shopper research to
  brands and operators, not shelf-price feeds. Not a fit.

### Notes on the priority airports

- **AMS.** Schiphol's [disclaimer](https://schiphol.com/en/disclaimer/) section 4: "The
  availability of this information implies no licence for the reproduction and/or distribution of
  this information", with an exception only for "personal, non-commercial use". Combined with the
  Cloudflare wall, the only route is permission from the shop operator. We have not confirmed who
  operates Schiphol's liquor shops today. Check that first: if it is Heinemann, the rank-2 ask
  covers AMS too.
- **BLR.** BIAL ask (rank 2) plus the existing shopdutyfree scraper.
- **DXB.** Crowd only (ADR-0016).
- **BSL.** basel.shopdutyfree.com is Avolta, so it waits on the Avolta feed request.
- **DOH.** Qatar Duty Free's site terms were not found on the pages read. Next to check.

## Decision rationale (staff-engineer view)

**Recommendation: build on open data plus crowd prices now, and run permission asks in
parallel, starting with the asks that cover the most airports per yes.**

1. **Optimise for "airports covered per yes", not "sources found".** One Heinemann yes covers
   about 15 airports; one Adani One yes would cover six but has the lowest odds; a single-airport
   ask covers one. Send asks in this order: BIAL (already drafted), Heinemann, GMR, iShopChangi.
2. **Separate rights at the storage layer.** Each price row already carries a retailer and
   source. Add a `licence` column (`odbl`, `permission:<partner>`, `own-crowd`) and keep
   ODbL-imported rows in their own table or partition. Then share-alike applies only where it
   should, and a partner who withdraws permission becomes one `DELETE … WHERE licence = …`
   instead of an audit. This is the kind of decision that is cheap now and painful later.
3. **Make our crowd pipeline Open Prices-compatible.** Our proofs are price-tag photos with
   location checks, which is the Open Prices model. If we license our own crowd submissions as
   ODbL (needs a consent line in the submission screen), we can both import and contribute back,
   and travellers' photos keep being useful beyond our app. This is a product decision for you:
   it makes the crowd data public.
4. **Use Open Food Facts for product identity first.** It is the lowest-risk, highest-value
   piece: valid GTINs plus brand and volume fix the cross-airport matching problem (ADR-0005)
   regardless of where prices come from.
5. **Hold the affiliate decision.** Commission turns the app commercial. That changes what
   Reddit (our non-commercial prototype decision) and several retailer terms allow. Decide
   monetisation once, deliberately, not as a side effect of joining a programme.

### What this taught us

"Is there an API?" is the wrong first question. The better question is "who has the right to
give us this data, and what do they get in return?" Retailers own the prices and gain traffic;
airports co-own some shops and want pre-orders; open-data projects want contributions back. Each
legitimate route is one of those trades. Scraping skips the trade, which is why it keeps failing
both technically (bot walls) and legally (terms).

## Open questions and gaps

- Open Prices: confirm airport duty-free shops are accepted as locations (ask maintainers).
- Read iShopChangi's Terms of Use, Fraport shop GTC, and Qatar Duty Free's site terms.
- Confirm who operates Schiphol's liquor shops.
- Confirm whether the World Duty Free affiliate programmes include a product feed (visible only
  after joining the network).
- All of the above was read on 2026-12-01; re-check terms before building any adapter.

## Suggested next steps

1. Add a `licence` field to price rows and an Open Food Facts product lookup by barcode
   (small PR, no new data obligations; product data is ODbL with attribution).
2. Send BIAL draft B2 if not sent, then a Heinemann ask (draft to follow on request).
3. Decide whether crowd submissions become ODbL (product decision, see rationale point 3).
