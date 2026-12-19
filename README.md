# Despegar & Decolar Reviews: Python & JavaScript examples

Download hotel reviews from Despegar and Decolar as JSON, CSV or Excel, with separate positive and negative comments.

These examples use the [Despegar Reviews Scraper](https://apify.com/knagymate/despegar-reviews-scraper), a hosted Actor on Apify. You need a free Apify account and an API token; you don't have to host anything. The repository holds client examples only, the Actor itself runs on Apify.

> **Disclosure:** I am the author and maintainer of this Actor. This project is independent and is not affiliated with or endorsed by Despegar or Decolar.

## What you get

- Overall rating, month of the review and language
- Positive and negative comments in separate fields
- Reviewer country and traveler type
- Hotel scores for service, staff, location, cleanliness, value and internet
- Despegar and Expedia reviews as listed on Despegar (`enabledProviders`)

All fields are described in [FIELDS.md](FIELDS.md). [sample/sample.csv](sample/sample.csv) has 60 real rows. Reviewer, host and review identifiers, links and reply texts are removed, dates are cut to the day and long texts are shortened.

## Who it is for

- **Reputation management:** follow new guest reviews of your own hotels and react to complaints quickly
- **Revenue management:** read scores next to your prices and see where guests feel they got poor value
- **Academic NLP and sentiment research:** collect review text with ratings and dates as labels
- **Competitor monitoring:** compare what guests praise and criticise at nearby hotels

## Quick start

Set your token first. You find it in the [Apify Console](https://console.apify.com/settings/integrations).

```bash
export APIFY_TOKEN=your_token
```

### Python

```bash
cd examples
pip install -r requirements.txt
python quickstart.py
```

```python
import os
from decimal import Decimal

from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])

run_input = {
    "startUrls": [
        {
            "url": "https://www.us.despegar.com/hotels/h-352691/bluebay-grand-esmeralda-all-inclusive-riviera+maya"
        }
    ],
    "enabledProviders": [
        "DESPEGAR"
    ],
    "maxReviewsPerHotel": 50
}

# max_total_charge_usd stops the run before it can cost more than this.
run = client.actor("knagymate/despegar-reviews-scraper").call(run_input=run_input, max_total_charge_usd=Decimal("0.50"))

for item in client.dataset(run.default_dataset_id).iterate_items():
    print(item.get("reviewDate"), item.get("ratings"), item.get("reviewerCommentPositive"))

print("Dataset ID for to_csv.py:", run.default_dataset_id)
```

### JavaScript

```bash
cd examples
npm install
node quickstart.js
```

```js
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });

const input = {
  startUrls: [
    {
      url: "https://www.us.despegar.com/hotels/h-352691/bluebay-grand-esmeralda-all-inclusive-riviera+maya"
    }
  ],
  enabledProviders: [
    "DESPEGAR"
  ],
  maxReviewsPerHotel: 50
};

// maxTotalChargeUsd stops the run before it can cost more than this.
const run = await client.actor('knagymate/despegar-reviews-scraper').call(input, { maxTotalChargeUsd: 0.5 });

const { items } = await client.dataset(run.defaultDatasetId).listItems();
for (const item of items) {
  console.log(item.reviewDate, item.ratings, item.reviewerCommentPositive);
}
```

### Save as CSV or Excel

```bash
python to_csv.py <dataset ID> results.csv
python to_csv.py <dataset ID> results.xlsx
```

## What it costs

You pay per result plus a small start fee. ~1,000 reviews ≈ $5.00 on the Free plan.

| Results | Free plan | Gold plan and above, about |
|---|---|---|
| 50 reviews | $0.25 | $0.15 |
| 1,000 reviews | $5.00 | $3.00 |
| 10,000 reviews | $50.00 | $30.00 |

Prices as of December 2026; the [Store page](https://apify.com/knagymate/despegar-reviews-scraper) always shows the current ones. The examples stop at 50 reviews, and the quick start scripts also set a $0.50 limit per run.

## Use cases

Paste one of these inputs into the Actor's JSON input in Apify Console, or use it as the input in the scripts above.

| Use case | What it does | Input | Store |
|---|---|---|---|
| Monitor new reviews | Reviews from a month onwards. Despegar only stores the month of a review. | [monitor-new-reviews.json](examples/monitor-new-reviews.json) | [Run it](https://apify.com/knagymate/despegar-reviews-scraper) |
| Build a Spanish review sample | Only reviews by Despegar guests. Positive and negative comments work as ready sentiment labels; filter on `language` afterwards. | [spanish-nlp-sample.json](examples/spanish-nlp-sample.json) | [Run it](https://apify.com/knagymate/despegar-reviews-scraper) |
| Compare hotels | Two resorts in one run, with their category scores. | [compare-hotels.json](examples/compare-hotels.json) | [Run it](https://apify.com/knagymate/despegar-reviews-scraper) |
| Collect reviews from Decolar | The Brazilian site works with the same input. `enabledProviders` keeps only reviews by its own guests. | [decolar-brazil.json](examples/decolar-brazil.json) | [Run it](https://apify.com/knagymate/despegar-reviews-scraper) |

## FAQ

**What are the limits?** Add as many hotel URLs as you need. `maxReviewsPerHotel` applies to each hotel and is 100 by default.

**Which languages are covered?** Every language that guests used; mostly Spanish and Portuguese, with the code in `language`. There is no language filter in the input.

**Why do some reviews have no text?** Reviews that come from Expedia usually have a score only. Set `enabledProviders` to `["DESPEGAR"]` to get reviews by Despegar and Decolar guests.

**Why is there a record without a review?** With `alwaysReturnSummary` the Actor returns a record with `recordType` `summary` for hotels that have no matching reviews.

**Which formats can I export?** JSON, CSV, Excel, XML, HTML and RSS from Apify Console or the API, or CSV and Excel with `to_csv.py`.

**How fresh is the data?** Every run reads the site when it starts, so the results show what was public at that moment. Schedule the Actor in Apify Console to keep a dataset current. The sample file is a fixed snapshot.

**Am I allowed to use the data?** The Actor returns publicly visible data. You are responsible for complying with the terms of Despegar or Decolar and with the privacy laws that apply to you, especially if you store fields marked as personal in FIELDS.md.

## Part of the Hotel Review Suite

The same author maintains review Actors for other hotel sites. Each one keeps the field names of its own site, so map the fields you need before you merge the results.

- [Agoda Reviews Scraper](https://apify.com/knagymate/fast-agoda-reviews-scraper): guest reviews of Agoda hotels and apartments, with ratings, room type, length of stay and reviewer country.
- [Trip.com & Ctrip Reviews Scraper](https://apify.com/knagymate/trip-com-reviews-scraper): hotel reviews from Trip.com and Ctrip (携程), with original and translated text and sub-ratings.
- [Traveloka Reviews Scraper](https://apify.com/knagymate/traveloka-reviews-scraper): hotel and activity reviews from Traveloka, with original and translated text and business replies.
- [Hostelworld Reviews Scraper](https://apify.com/knagymate/hostelworld-reviews-scraper): hostel reviews from Hostelworld, with reviewer country, age range, trip type and category ratings.
- [HRS Reviews Scraper](https://apify.com/knagymate/hrs-reviews-scraper): hotel reviews from HRS, with separate positive and negative comments and category ratings.
- [TripAdvisor Reviews Scraper](https://apify.com/knagymate/tripadvisor-reviews-scraper): hotel, restaurant and attraction reviews from TripAdvisor, with exact timestamps and owner replies.
- [Zoover Reviews Scraper](https://apify.com/knagymate/zoover-reviews-scraper): hotel reviews and scores from Zoover.nl, with travel dates and hotel replies.

## License

The example code is available under the [MIT license](LICENSE). The license does not cover the sample data in `sample/` or the Apify Actor itself. Sample data is included only to show the output format.
