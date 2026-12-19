# Output fields of the Despegar Reviews Scraper

Generated from the dataset schema of the Actor. `a.b` is a nested field, `a[].b` is a field of every element in a list. Long examples are shortened.
Fields marked **personal** can identify a person, so they have no example here. Leave them out of your export if you don't need them.

| Field | Type | Description | Example |
|---|---|---|---|
| `recordType` | string |  | `review` |
| `reviewId` | string |  | **personal** |
| `reviewDate` | string |  | `2026-10` |
| `reviewerName` | string |  | **personal** |
| `reviewerCountry` | string |  | `Mexico` |
| `reviewerCountryCode` | string |  | `MX` |
| `reviewerType` | string |  | `Family` |
| `language` | string |  | `es` |
| `reviewerCommentPositive` | string |  | `La ubicación, y es agradable` |
| `reviewerCommentNegative` | string |  | `Las toallas muy percudida, no da confianza utilizarlas.` |
| `ratings` | object |  |  |
| `ratings.overall` | number |  | `7.3` |
| `hotelSummary` | object |  |  |
| `hotelSummary.hotelId` | string |  | `320954` |
| `hotelSummary.startUrl` | string |  | `https://www.us.despegar.com/hotels/h-320954/surf-olas-altas-…` |
| `hotelSummary.numberOfReviews` | integer |  | `199` |
| `hotelSummary.ratings` | object |  |  |
| `hotelSummary.ratings.average` | number |  | `8` |
| `hotelSummary.ratings.service` | number |  | `7.9` |
| `hotelSummary.ratings.staff` | number |  | `8.5` |
| `hotelSummary.ratings.location` | number |  | `9.8` |
| `hotelSummary.ratings.cleanliness` | number |  | `8.3` |
| `hotelSummary.ratings.value` | number |  | `8.3` |
| `hotelSummary.ratings.internet` | number |  | `6.9` |
