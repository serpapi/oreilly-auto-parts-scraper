# O'Reilly Auto Parts Scraper

Scrape O'Reilly Auto Parts search results with SerpApi's O'Reilly Auto Parts Search API. Search auto parts by keyword or part number, for a vehicle and at the O'Reilly store of your choice, sorted by relevance, price, best selling, or brand, with O'Reilly's filters for brands, availability, categories, and part attributes. Get each part's title, link, product ID, part number, line code, category, thumbnail, rating, reviews, price at the store, regular price when it's on sale, core deposit, unit of measure, deals, rebates, warranty, specifications, and fitment notes for the vehicle, and whether it's in stock, can be picked up at the store and when, can be shipped, or is a special order, plus the filters available for the search.

## How to scrape O'Reilly Auto Parts search results

Search O'Reilly Auto Parts with a simple GET request:

```text
https://serpapi.com/search?engine=oreilly_auto_parts&q=brake+pads&vehicle_id=130919&api_key=SERPAPI_API_KEY
```

- `q` is the search query: anything you'd use in a regular O'Reilly Auto Parts search, such as a part, e.g., `brake pads` or `5w-30 oil`, or a part number, e.g., `26PUV`.
- `api_key` is your SerpApi API key. Replace `SERPAPI_API_KEY` with it.
- `vehicle_id` sets the vehicle to find parts for, e.g., `130919` for a 2015 Honda Civic. It's the number after `/v/a/` in the links of O'Reilly's pages once you select a vehicle, e.g., `/v/a/130919/automotive-car-2015-honda-civic`. The parts then have `fitment_notes` for the vehicle, e.g., Front or Manual Transmission.
- `store_id` sets the O'Reilly store of the prices and availability, by the store number at the end of its page on O'Reilly, e.g., `6463` for `https://locations.oreillyauto.com/en-us/fl/temple-terrace/autoparts-6463.html`. It defaults to `135`, in Springfield, Missouri.
- `sort` sorts the parts: `relevance` (default), `price_low`, `price_high`, `best_selling`, or `brand`.
- `facet` filters the parts, e.g., by brand, availability, category, or attribute, such as `Brands:Bosch` or `Availability:STORE_PICKUP`. Set `include_filters` to `true` to get the available filters with their `facet` values.
- `page` gets the next pages of results, with 24 parts per page, up to page 20.

Prices and availability are those of the store: at store `6463` in Temple Terrace, Florida, 6 of the 24 alternators on the first page were in stock, and the other 18 could be picked up later the same day, e.g., the Ultima 140 Amp Alternator - Remanufactured, at $172.99 with a $40.00 core deposit, by 10 AM today.

With `vehicle_id`, the results include related parts for the vehicle. The first page of the 45 results for brake pads for a 2015 Honda Civic only had brake pads, but with `sort=price_low`, it had 12 brake caliper bolts and pins, 10 brake pads, and 2 brake shoes, so check the `category` of each part.

[Register at SerpApi](https://serpapi.com?utm_source=github_oreilly_auto_parts_scraper) to get your API key, and keep it private.

### Playground

Try the request live in the [SerpApi Playground](https://serpapi.com/playground?engine=oreilly_auto_parts&q=brake+pads&vehicle_id=130919&utm_source=github_oreilly_auto_parts_scraper).

[![O'Reilly Auto Parts Search API results in the SerpApi Playground](images/playground.png)](https://serpapi.com/playground?engine=oreilly_auto_parts&q=brake+pads&vehicle_id=130919&utm_source=github_oreilly_auto_parts_scraper)

## Code examples

The code examples read your API key from the `SERPAPI_API_KEY` environment variable:

```bash
export SERPAPI_API_KEY="SERPAPI_API_KEY"
```

Each example searches O'Reilly Auto Parts for brake pads that fit a 2015 Honda Civic and prints the title, price, and fitment notes of each part on the first page.

### curl integration

Send the request with curl, which prints the full JSON response:

```bash
curl --get https://serpapi.com/search \
 --data-urlencode engine="oreilly_auto_parts" \
 --data-urlencode q="brake pads" \
 --data-urlencode vehicle_id="130919" \
 --data-urlencode api_key="$SERPAPI_API_KEY"
```

### JavaScript integration

Install the [SerpApi JavaScript library](https://github.com/serpapi/serpapi-javascript) and set your project to use ES modules:

```bash
npm install serpapi
npm pkg set type=module
```

Create an `index.js` file:

```javascript
import { getJson } from "serpapi";

const results = await getJson({
  engine: "oreilly_auto_parts",
  api_key: process.env.SERPAPI_API_KEY,
  q: "brake pads",
  vehicle_id: "130919",
});

for (const part of results.organic_results ?? []) {
  const fitmentNotes = (part.fitment_notes ?? []).join(" | ");
  console.log(part.title, part.price ?? "", fitmentNotes);
}
```

Run it with `node index.js`.

### Python integration

Install the [SerpApi Python library](https://github.com/serpapi/serpapi-python):

```bash
pip install serpapi
```

Create a `main.py` file:

```python
import os
import serpapi

client = serpapi.Client(api_key=os.getenv("SERPAPI_API_KEY"))
results = client.search({
    "engine": "oreilly_auto_parts",
    "q": "brake pads",
    "vehicle_id": "130919",
})

for part in results.get("organic_results", []):
    fitment_notes = " | ".join(part.get("fitment_notes", []))
    print(part["title"], part.get("price"), fitment_notes)
```

Run it with `python main.py`.

### Ruby integration

Install the [SerpApi Ruby library](https://github.com/serpapi/serpapi-ruby):

```bash
gem install serpapi
```

Create a `main.rb` file:

```ruby
require "serpapi"

client = SerpApi::Client.new(engine: "oreilly_auto_parts", api_key: ENV.fetch("SERPAPI_API_KEY"))
results = client.search(q: "brake pads", vehicle_id: "130919")

results.fetch(:organic_results, []).each do |part|
  fitment_notes = part.fetch(:fitment_notes, []).join(" | ")
  puts "#{part[:title]} #{part[:price]} #{fitment_notes}"
end

client.close
```

Run it with `ruby main.rb`.

### PHP integration

Install the [SerpApi PHP library](https://github.com/serpapi/serpapi-php):

```bash
composer require serpapi/serpapi-php
```

Create an `index.php` file:

```php
<?php
require 'vendor/autoload.php';

use SerpApi\Client;

$client = new Client(getenv('SERPAPI_API_KEY'), 'oreilly_auto_parts');
$results = $client->search([
  'q' => 'brake pads',
  'vehicle_id' => '130919',
]);

foreach ($results->organic_results ?? [] as $part) {
  $fitmentNotes = implode(' | ', $part->fitment_notes ?? []);
  echo $part->title . ' ' . ($part->price ?? '') . ' ' . $fitmentNotes . PHP_EOL;
}
```

Run it with `php index.php`.

### Go integration

Create a Go module and install the [SerpApi Go library](https://github.com/serpapi/serpapi-golang):

```bash
go mod init example.com/oreilly
go get github.com/serpapi/serpapi-golang
```

Create a `main.go` file:

```go
package main

import (
	"fmt"
	"os"
	"strings"

	"github.com/serpapi/serpapi-golang"
)

func main() {
	setting := serpapi.NewSerpApiClientSetting(os.Getenv("SERPAPI_API_KEY"))
	setting.Engine = "oreilly_auto_parts"
	client := serpapi.NewClient(setting)

	results, err := client.Search(map[string]string{
		"q":          "brake pads",
		"vehicle_id": "130919",
	})
	if err != nil {
		panic(err)
	}

	parts, _ := results["organic_results"].([]interface{})
	for _, item := range parts {
		part := item.(map[string]interface{})
		price, _ := part["price"].(string)
		var fitmentNotes []string
		notes, _ := part["fitment_notes"].([]interface{})
		for _, note := range notes {
			fitmentNotes = append(fitmentNotes, note.(string))
		}
		fmt.Println(part["title"], price, strings.Join(fitmentNotes, " | "))
	}
}
```

Run it with `go run .`.

### Rust integration

Create a Cargo project and add the [SerpApi Rust library](https://github.com/serpapi/serpapi-rust) and Tokio:

```bash
cargo new oreilly && cd oreilly
cargo add serpapi tokio --features tokio/full
```

Replace `src/main.rs` with:

```rust
use serpapi::serpapi::Client;
use std::collections::HashMap;
use std::env;

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut default = HashMap::new();
    default.insert("api_key".to_string(), env::var("SERPAPI_API_KEY")?);
    default.insert("engine".to_string(), "oreilly_auto_parts".to_string());
    let client = Client::new(default)?;

    let mut parameter = HashMap::new();
    parameter.insert("q".to_string(), "brake pads".to_string());
    parameter.insert("vehicle_id".to_string(), "130919".to_string());

    let results = client.search(parameter).await?;
    if let Some(parts) = results["organic_results"].as_array() {
        for part in parts {
            let fitment_notes: Vec<&str> = part["fitment_notes"]
                .as_array()
                .map(|list| list.iter().filter_map(|note| note.as_str()).collect())
                .unwrap_or_default();
            println!(
                "{} {} {}",
                part["title"].as_str().unwrap_or_default(),
                part["price"].as_str().unwrap_or_default(),
                fitment_notes.join(" | ")
            );
        }
    }
    Ok(())
}
```

Run it with `cargo run`.

### Other programming languages

Official libraries are also available for [Java](https://github.com/serpapi/serpapi-java), [.NET](https://github.com/serpapi/serpapi-dotnet), [Swift](https://github.com/serpapi/serpapi-swift), and [C++](https://github.com/serpapi/serpapi-cpp). See [SerpApi integrations](https://serpapi.com/integrations?utm_source=github_oreilly_auto_parts_scraper) for setup guides, or use a simple GET request from any programming language.

### Errors

Failed requests return an HTTP error status and a JSON body with an `error` message. The most common are `401` for an invalid API key, `400` for a missing or invalid parameter, such as a missing `q`, and `429` when you exceed your hourly throughput limit or run out of searches. Invalid values also return `400`, e.g., "`store_id` parameter must be the number of an O'Reilly Auto Parts store (e.g., `135`).", "`vehicle_id` parameter must be the ID of an O'Reilly Auto Parts vehicle (e.g., `130919`).", "Unsupported `newest` sort parameter.", or "`page` parameter must be an integer between 1 and 20." See [API status and error codes](https://serpapi.com/api-status-and-error-codes?utm_source=github_oreilly_auto_parts_scraper) for the full list.

A search without results still returns `200`, with `search_metadata.status` set to `Success`, `search_information.organic_results_state` set to `Fully empty`, and the error "O'Reilly Auto Parts hasn't returned any results for this query.", so check for `error` before reading `organic_results`. This happens for a query O'Reilly has no parts for, e.g., `qwxzvbnmplk`, and for filters that no part matches, e.g., `facet=Brands:Bosch||/attributes/prodAttr_32769:1379322` for Bosch carbon fiber ceramic brake pads. A store or vehicle that O'Reilly doesn't have, e.g., `store_id=99999999` or `vehicle_id=999999999`, also returns `200`, without `search_information`, and the error "O'Reilly Auto Parts doesn't have a store with this `store_id`." or "O'Reilly Auto Parts doesn't have a vehicle with this `vehicle_id`."

## Output formats: JSON and Markdown

Choose structured JSON for applications or Markdown for LLMs and AI agents:

- JSON is the default output and is useful when you need individual result fields.
- Add `output=md` to receive Markdown instead, which is more token-efficient.

Markdown is plain text, not JSON: YAML front matter with the search metadata and parameters, followed by the search information with the store and the vehicle, a table of the parts with a column for each field, with the title linked to O'Reilly, the thumbnail as an image, the specifications as name and value pairs, and the titles of the deals and rebates, and links to the other pages in Markdown. With `facet`, it also has a table of the applied filters, and with `include_filters`, a table of the options of each filter, with their `facet` values. The `serpapi_link` of each part, applied filter, and filter option, the prices as numbers, in the `extracted_` fields, the descriptions, end dates, and terms of the deals, and the descriptions of the rebates are only in the JSON response. Read the response body as text instead of parsing it.

| Client | Markdown request |
|--------|------------------|
| curl | `--data-urlencode output="md"` |
| Python | `client.search({..., "output": "md"})` |
| PHP | `$client->md([...])` |
| Go | `client.Md(map[string]string{...})` |
| Rust | `client.md(parameter).await?` |

If your SDK doesn't have a Markdown helper yet, send a plain HTTP request with `output=md` and read the body as text. Learn more about [Markdown output](https://serpapi.com/markdown-output?utm_source=github_oreilly_auto_parts_scraper).

## O'Reilly Auto Parts Search API parameters

See the [O'Reilly Auto Parts Search API documentation](https://serpapi.com/oreilly-auto-parts-search-api?utm_source=github_oreilly_auto_parts_scraper) for more details, with examples of [filtering](https://serpapi.com/oreilly-auto-parts-filtering?utm_source=github_oreilly_auto_parts_scraper), [sorting](https://serpapi.com/oreilly-auto-parts-sorting?utm_source=github_oreilly_auto_parts_scraper), and [pagination](https://serpapi.com/oreilly-auto-parts-pagination?utm_source=github_oreilly_auto_parts_scraper).

| Name | Description | Requirement |
|------|-------------|-------------|
| **Search query** | | |
| `q` | The search query: anything you'd use in a regular O'Reilly Auto Parts search (e.g., `brake pads`, `5w-30 oil`, or a part number like `26PUV`). When the query matches a category of O'Reilly (e.g., `brake pads` or `alternator`), you get the parts of the category, named in `search_information.category`. | Required |
| **Localization** | | |
| `store_id` | The O'Reilly store to get prices and availability for, as the store number at the end of the store's page on O'Reilly (e.g., `6463` for `https://locations.oreillyauto.com/en-us/fl/temple-terrace/autoparts-6463.html`). Defaults to `135`, at 1425 N Kansas Expressway, Springfield, MO. `search_information` shows the address of the store. A store number that O'Reilly doesn't have (e.g., `99999999`) returns an error. | Optional |
| **Advanced filters** | | |
| `vehicle_id` | The vehicle to find parts for, like the vehicle selected on O'Reilly (e.g., `130919` for a 2015 Honda Civic). It's the number after `/v/a/` in the links of O'Reilly's pages once you select a vehicle (e.g., `https://www.oreillyauto.com/search/v/a/130919/vehicle?q=brake+pads`). Adds the vehicle to `search_information` and the `fitment_notes` of each part. The results include related parts, e.g., brake caliper bolts and brake shoes for `brake pads`. A vehicle ID that O'Reilly doesn't have (e.g., `999999999`) returns an error. | Optional |
| `sort` | The sort order: `relevance` for Relevance (default), `price_low` for Price: low to high, `price_high` for Price: high to low, `best_selling` for Best selling, or `brand` for Brand. Other values (e.g., `newest`) return a `400` error. | Optional |
| `facet` | Filters as a list of filter values separated by `\|\|` (e.g., `/attributes/prodAttr_32769:104088\|\|Brands:Wagner_ThermoQuiet` for Wagner ThermoQuiet ceramic brake pads). The filter values are in `filters[].options[].facet` of a search with `include_filters` set to `true`, e.g., `Brands:Bosch` for a brand, `Availability:STORE_PICKUP` for the parts you can pick up at the store, or `Categories:03300` for wiper blades. A value that isn't in `filters` (e.g., `Nonsense:xyz`) doesn't return an error and is ignored, so take the values from `filters`. | Optional |
| **Pagination** | | |
| `page` | The page number (e.g., `1` (default) for the first page, `2` for the second). Each page has up to 24 parts, and O'Reilly shows up to 20 pages, i.e., 480 parts. Other values (e.g., `0` or `21`) return a `400` error. | Optional |
| **SerpApi parameters** | | |
| `engine` | Set to `oreilly_auto_parts`. | Required |
| `api_key` | Your private SerpApi API key. | Required |
| `no_cache` | Set to `true` to request fresh results instead of using the one-hour cache. Can't be combined with `async`. | Optional |
| `async` | Set to `true` for later retrieval through the [Searches Archive API](https://serpapi.com/search-archive-api?utm_source=github_oreilly_auto_parts_scraper). Can't be combined with `no_cache` or used with Ludicrous Speed enabled. | Optional |
| `zero_trace` | Enterprise only. Set to `true` to skip storing search parameters, files, and metadata on SerpApi servers. | Optional |
| `output` | Set to `json` (default), `html` for the raw HTML of the O'Reilly search page, or `md` for Markdown. | Optional |
| `json_restrictor` | Limit the JSON response to the fields you need. See the [JSON Restrictor](https://serpapi.com/json-restrictor?utm_source=github_oreilly_auto_parts_scraper) documentation. | Optional |
| `include_filters` | Set to `true` to include the `filters` of the search in the response, with the values to use in `facet`, or `false` (default). Searches with `facet` have `applied_filters` either way. | Optional |

## Available data on O'Reilly Auto Parts search results (JSON response)

Each item in `organic_results` is a part or another product sold by O'Reilly, such as motor oil, with its price and availability at the store. `search_information` describes the search, the store, and the vehicle, `applied_filters` lists the filters applied with `facet`, and with `include_filters` set to `true`, `filters` lists the filters of the search. The field guides below describe the possible fields and their types; they aren't literal API responses.

### What you get depends on the search and the part

Some fields appear only in some searches or for some parts:

| Search or part | Fields |
|----------------|--------|
| A search for a vehicle, with `vehicle_id` | `search_information.vehicle`, e.g., 2015 Honda Civic, and `fitment_notes` on the parts, e.g., Front; Ceramic; Manual Transmission; Except Latin America; Includes Hardware; OE Pad Material Is Ceramic |
| A query that matches a category of O'Reilly, e.g., `brake pads` or `alternator` | `search_information.category`, e.g., Brake Pads. Other queries, e.g., `5w-30 oil` or `wiper blades`, have none |
| A search with `facet` | `applied_filters`, with the filters applied with `facet`, with or without `include_filters` |
| A search with `include_filters` set to `true` | `filters`, with the `facet` value of each option |
| A part with reviews | `rating` and `reviews`, e.g., 4.6 and 635 for the Bosch Pure Vision 26 Inch Wiper Blade. 197 of the 638 parts in the responses had them |
| A part on sale | `old_price` with the regular price and `on_sale`, e.g., $42.95 instead of $44.99 for Pennzoil Platinum Full Synthetic Motor Oil 5W-30 5 Quart |
| A part with a core, e.g., an alternator | `core_deposit`, the refundable core deposit, e.g., $40.00 for the Ultima 140 Amp Alternator - Remanufactured |
| A part with deals or rebates | `deals`, e.g., Get 5 quarts for $42.95, with an end date and terms, and `rebates`, e.g., Box of Royal Purple Nitrile Work Gloves |
| A part that isn't in stock at the store | `fulfillment.pickup_time` when it can be brought to the store, e.g., by 9:55 AM today, or `fulfillment.special_order` set to `true` for a special order |

`product_id` is the ID of the part for the [O'Reilly Auto Parts Product API](https://serpapi.com/oreilly-auto-parts-product-api?utm_source=github_oreilly_auto_parts_scraper), e.g., BSG0-SC1578, and `serpapi_link` links to the details of the part with this API, at the same store. Prices are strings as displayed, e.g., $72.99, and floats in the `extracted_` fields, e.g., 72.99, for the quantity in `unit_of_measure`, e.g., Each, per Set, or Set of 3. `search_metadata.oreilly_auto_parts_url` links to the same search on O'Reilly.

Each page has up to 24 parts. To get the next page, increase `page` or follow `serpapi_pagination.next`. `serpapi_pagination.other_pages` links to up to 10 nearby pages, e.g., pages 2 to 11 from page 1, and page 20, the last one O'Reilly shows, has no `next`.

### Organic results

Each part in `organic_results` can include these fields:

```json
{
  "organic_results": [
    {
      "title": "String - Title of the part, e.g., BrakeBest Select Front Ceramic Brake Pads",
      "link": "String - Link to the part on O'Reilly, for the vehicle with vehicle_id",
      "product_id": "String - ID of the part for the O'Reilly Auto Parts Product API, e.g., BSG0-SC1578",
      "serpapi_link": "String - SerpApi link to the details of the part with the O'Reilly Auto Parts Product API, at the same store",
      "part_number": "String - Part number, e.g., SC1578",
      "line_code": "String - O'Reilly line code of the brand, e.g., BB",
      "category": "String - Category of the part, e.g., Brake Pads",
      "thumbnail": "String - Link to the image of the part",
      "rating": "Float - Average rating out of 5, e.g., 4.6",
      "reviews": "Integer - Number of reviews, e.g., 635",
      "price": "String - Price at the store, as displayed, the sale price for a part on sale, e.g., $72.99",
      "extracted_price": "Float - Price as a number, e.g., 72.99",
      "old_price": "String - Regular price of a part on sale, as displayed, e.g., $44.99",
      "extracted_old_price": "Float - Regular price as a number, e.g., 44.99",
      "on_sale": "Boolean - true for a part on sale",
      "core_deposit": "String - Refundable core deposit, as displayed, e.g., $40.00",
      "extracted_core_deposit": "Float - Core deposit as a number, e.g., 40.0",
      "unit_of_measure": "String - Quantity of the price, e.g., Each, per Set, or Set of 3",
      "deals": [
        {
          "title": "String - Title of the deal, e.g., FREE* with Purchase of 2 Rotors",
          "description": "String - Description of the deal",
          "end_date": "String - End date of the deal, in YYYY-MM-DD format, e.g., 2026-12-31",
          "terms": "String - Terms and conditions of the deal"
        }
      ],
      "rebates": [
        {
          "title": "String - Title of the rebate, e.g., Box of Royal Purple Nitrile Work Gloves",
          "description": "String - Description of the rebate"
        }
      ],
      "warranty": "String - Warranty of the part, e.g., Limited Lifetime Warranty or 1 Year Limited Warranty",
      "specifications": [
        {
          "name": "String - Name of the specification, e.g., Brake Pad Material",
          "value": "String - Value of the specification, e.g., Ceramic"
        }
      ],
      "fitment_notes": "Array[String] - Fitment notes for the vehicle, only with vehicle_id, e.g., Front; Ceramic; Except Latin America; Includes Hardware; OE Pad Material Is Ceramic",
      "fulfillment": {
        "in_stock": "Boolean - true if the part is in stock at the store",
        "pickup": "Boolean - true if the part can be picked up at the store",
        "pickup_time": "String - When the part can be picked up, if it isn't in stock at the store, e.g., by 9:55 AM today",
        "shipping": "Boolean - true if the part can be shipped",
        "free_shipping": "Boolean - true if the part ships for free, only when it can be shipped",
        "special_order": "Boolean - true for a special order part"
      }
    }
  ]
}
```

Every part has `title`, `link`, `product_id`, `serpapi_link`, `part_number`, `line_code`, `category`, `thumbnail`, `price`, `unit_of_measure`, `warranty`, and `fulfillment`, and almost every part has `specifications`. Of the 638 parts in the responses, 303 were in stock at the store, 156 could be picked up later, with a `pickup_time`, and 116 were special orders, which can't be picked up or shipped. The other 63 could only be shipped, or neither be picked up nor shipped.

### Filters

`applied_filters` lists the filters applied with `facet`, and with `include_filters` set to `true`, `filters` lists the filters available for the search, with the `facet` value of each option:

```json
{
  "applied_filters": [
    {
      "name": "String - Name of the filter, e.g., Brands",
      "value": "String - Applied option, e.g., Wagner ThermoQuiet",
      "facet": "String - Value of the option for the facet parameter, e.g., Brands:Wagner_ThermoQuiet",
      "serpapi_link": "String - SerpApi link to the search without this filter"
    }
  ],
  "filters": [
    {
      "name": "String - Name of the filter, e.g., Availability, Brands, or Brake Pad Material",
      "options": [
        {
          "name": "String - Name of the option, e.g., Ceramic",
          "facet": "String - Value of the option for the facet parameter, e.g., /attributes/prodAttr_32769:104088",
          "serpapi_link": "String - SerpApi link to the search with the option added to the applied filters"
        }
      ]
    }
  ]
}
```

For `brake pads`, `filters` had Availability, with Ship to Home and Pick Up in Store, Brands, with 38 brands, and the attributes of brake pads: Brake Pad Material, Installation Hardware Included, Noise-Reducing Shim Included, and Wear Sensor Type. Searches across categories, e.g., `wiper blades`, have a Categories filter instead of attributes. The options have no counts. The `serpapi_link` of an option adds its `facet` value to those of the search, joined with `||`, so options add up, e.g., Ceramic and Wagner ThermoQuiet returned 156 brake pads. Applied options move from `filters` to `applied_filters`, with the option's name in `value`, e.g., Wagner ThermoQuiet, except Pick Up in Store, whose `value` is STORE_PICKUP, from its `facet` value.

### Search information and pagination

`search_information` describes the search, the store, and the vehicle, and `serpapi_pagination` links to the other pages:

```json
{
  "search_information": {
    "total_results": "Integer - Number of parts O'Reilly has for the search, e.g., 45",
    "query_displayed": "String - Query O'Reilly searched for, e.g., brake pads",
    "category": "String - Category of O'Reilly that the query matches, e.g., Brake Pads",
    "vehicle": {
      "year": "Integer - Year of the vehicle, e.g., 2015",
      "make": "String - Make of the vehicle, as named on O'Reilly, e.g., Honda",
      "model": "String - Model of the vehicle, as named on O'Reilly, e.g., Civic"
    },
    "store_id": "String - Store number of the O'Reilly store of the prices and availability, e.g., 135",
    "store_address": "String - Address of the store, e.g., 1425 N Kansas Expressway, Springfield, MO 65802",
    "organic_results_state": "String - Fully empty when the search has no parts"
  },
  "serpapi_pagination": {
    "current": "Integer - Current page",
    "previous": "String - SerpApi link to the previous page",
    "next": "String - SerpApi link to the next page",
    "other_pages": {
      "2": "String - SerpApi link to page 2"
    }
  }
}
```

A search without results has `query_displayed`, the store, and `organic_results_state`, but no `total_results`, `organic_results`, or `serpapi_pagination`.

## AI agents and no-code

### MCP

Give AI agents and assistants an O'Reilly Auto Parts search tool with the hosted [SerpApi MCP server](https://github.com/serpapi/serpapi-mcp) at `https://mcp.serpapi.com/mcp`.

Claude Code:

```bash
claude mcp add --transport http serpapi https://mcp.serpapi.com/mcp --header "Authorization: Bearer $SERPAPI_API_KEY"
```

Codex, which reads the key from `SERPAPI_API_KEY`:

```bash
codex mcp add serpapi --url https://mcp.serpapi.com/mcp --bearer-token-env-var SERPAPI_API_KEY
```

Other MCP clients:

```json
{
  "mcpServers": {
    "serpapi": {
      "type": "http",
      "url": "https://mcp.serpapi.com/SERPAPI_API_KEY/mcp"
    }
  }
}
```

The server's engine catalog doesn't include the `oreilly_auto_parts` engine yet, but its `search` tool passes any engine through to SerpApi. Ask your agent to search O'Reilly Auto Parts for parts that fit a vehicle with the `oreilly_auto_parts` engine, e.g., brake pads for a 2015 Honda Civic, vehicle ID 130919. The resulting tool call looks like this:

```json
{
  "name": "search",
  "arguments": {
    "params": {
      "engine": "oreilly_auto_parts",
      "q": "brake pads",
      "vehicle_id": "130919"
    }
  }
}
```

See the [MCP integration guide](https://serpapi.com/integrations/mcp?utm_source=github_oreilly_auto_parts_scraper) for more clients and self-hosting.

### CLI

Search O'Reilly Auto Parts from your terminal or from AI agent workflows with the [SerpApi CLI](https://github.com/serpapi/serpapi-cli):

```bash
brew tap serpapi/homebrew-tap
brew install serpapi-cli
```

The CLI picks up `SERPAPI_API_KEY` from your environment. You can also run `serpapi login` to save a key.

```bash
serpapi search engine=oreilly_auto_parts q="brake pads" vehicle_id=130919
serpapi search engine=oreilly_auto_parts q="brake pads" vehicle_id=130919 sort=price_low --fields "organic_results[].{title, category, price, unit_of_measure}"
serpapi search engine=oreilly_auto_parts q="brake pads" vehicle_id=130919 output=md
```

### No-code tools

Use SerpApi APIs without writing code:

- [NoCodeSerpApi](https://nocodeserpapi.com/)
- [SerpApi with n8n](https://serpapi.com/blog/tag/n8n/)
- [SerpApi with Make](https://serpapi.com/blog/tag/make/)
- [More integrations](https://github.com/serpapi/serpapi-integrations/)

## Use cases

- Compare the prices of the parts that fit a vehicle with `sort=price_low`, e.g., brake pads for a 2015 Honda Civic from $32.99 per Set, keeping the parts whose `category` is Brake Pads and checking their `fitment_notes`, e.g., Front or Rear.
- Check which parts you can pick up today at an O'Reilly store, and when, e.g., 6 alternators in stock at store 6463 in Temple Terrace, Florida, and 18 more by 10 AM or 12:15 PM today.
- Monitor where your brand's parts rank in O'Reilly searches, with their ratings and reviews, e.g., the Bosch Pure Vision 26 Inch Wiper Blade, first of the 859 results for `wiper blades`, with 4.6 stars from 635 reviews.
- Track sales, deals, and rebates, e.g., 5-quart full synthetic 5W-30 motor oils from Valvoline and Pennzoil at $42.95 instead of $44.99, and an Oil & Filter Special on Mobil 1 until 2026-12-29.
- Compare brands within a category with `facet` and `total_results`, e.g., 156 Wagner ThermoQuiet ceramic brake pads at the store in Springfield, Missouri.
- Look up parts by part number, e.g., `26PUV`, and get their `product_id` for the O'Reilly Auto Parts Product API.
- Give AI agents and car repair assistants an auto parts search tool with prices and availability at a store.

## Related scrapers

- [O'Reilly Auto Parts Product Scraper](https://github.com/serpapi/oreilly-auto-parts-product-scraper): product pages by product ID
- [AutoZone Scraper](https://github.com/serpapi/autozone-scraper): AutoZone search results
- [AutoZone Product Scraper](https://github.com/serpapi/autozone-product-scraper): AutoZone product pages by product ID
- [NAPA Scraper](https://github.com/serpapi/napa-scraper): NAPA Auto Parts search results
- [Google Shopping Scraper](https://github.com/serpapi/google-shopping-scraper): products and prices from Google Shopping

## Contact

Feel free to reach out at [contact@serpapi.com](mailto:contact@serpapi.com).
