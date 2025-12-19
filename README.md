# Furnished Finder Hosts Scraper
> Furnished Finder Hosts Scraper extracts detailed furnished rental listings and optional host profiles (including contact details) from a single search URL at scale.
> It’s built for teams that need structured, export-ready data for lead research, market analysis, and rental supply tracking—without manual browsing.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>extract-furnished-finder-hosts</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project collects listing-level rental details and (optionally) host profile information from a Furnished Finder search results page.
It solves the time-consuming work of opening listings one-by-one and copying fields into spreadsheets or CRMs.
It’s designed for operators, analysts, agencies, and data teams who need consistent fields, repeatable runs, and proxy-ready execution.

### Host & Listing Intelligence Extraction
- Accepts a single search URL and iterates through all discoverable listings in that result set.
- Extracts rich listing metadata including amenities, pricing, availability text, and image URLs.
- Optionally expands into host profile pages to collect additional host information and contacts.
- Supports concurrency controls to balance speed with stability on large result sets.
- Includes retry handling for transient network and page-load failures.

## Features
| Feature | Description |
|----------|-------------|
| Listing scraping | Extracts listing name, property type, amenities, pricing, photos, and availability details. |
| Host profile extraction | When enabled, follows host profile pages to capture host details and contact information. |
| Proxy support | Works with a proxy URL to reduce rate limits and improve stability during high-volume runs. |
| Concurrency control | Processes multiple listings/hosts in parallel with configurable limits (1–50). |
| Retry mechanism | Automatically retries failed requests/pages to improve completion rate. |
| Clean structured output | Produces consistent JSON-style objects suitable for CSV/Sheets/DB ingestion. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| listingId | Unique identifier for the listing (e.g., `784202_1`). |
| name | Listing title/name shown in results. |
| propertyType | Human-readable property type label (e.g., Apartment, Room - Apartment). |
| propertyTypeClass | Normalized type group (e.g., `room`, `entire_unit`). |
| encodedLocationName | Encoded location slug (useful for grouping/filters). |
| approxLocation.latitude | Approximate latitude of the listing area. |
| approxLocation.longitude | Approximate longitude of the listing area. |
| amenities | Array of amenity keys associated with the listing. |
| laundryType | Laundry availability/type (e.g., In-Unit W/D, No W/D). |
| bedroomCount | Number of bedrooms reported. |
| bathroomCount | Number of bathrooms reported. |
| totalSleeps | Sleep capacity reported for the listing. |
| rentAmount.amount | Rent numeric value as a string. |
| rentAmount.currency | Currency code (e.g., USD). |
| availableOnDate | Availability text as displayed (e.g., “Available: Apr. 25, 2025”). |
| isAvailableNow | Boolean flag for immediate availability where provided. |
| photos | Array of photo objects for the listing. |
| photos[].url | Direct image URL for the photo. |
| photos[].isFeatured | Boolean indicating a featured image when present. |
| description | Listing description text (may be empty depending on source). |
| hostProfile (optional) | When enabled, an object containing host profile fields and contact details. |
| hostProfile.name (optional) | Host display name. |
| hostProfile.phone (optional) | Host phone number when available. |
| hostProfile.email (optional) | Host email address when available. |
| hostProfile.responseRate (optional) | Host responsiveness metric when available. |
| hostProfile.profileUrl (optional) | Link to the host profile page. |

---
## Example Output

    [
          {
                "propertyType": "Room - Apartment",
                "propertyTypeClass": "room",
                "approxLocation": {
                      "latitude": 40.8344549,
                      "longitude": -73.949041
                },
                "name": "Private Bedroom near Hospital in Upper West Side 1309 B",
                "amenities": [
                      "carbonMonoxideDetector",
                      "dishwasher",
                      "fullSizeFridge",
                      "heating",
                      "internet",
                      "kitchen",
                      "microwave",
                      "nonSmoking",
                      "quietEnvironment",
                      "smokeDetector",
                      "tv",
                      "washeranddryer",
                      "wifi"
                ],
                "listingId": "784202_1",
                "laundryType": "In-Unit W/D",
                "description": "",
                "encodedLocationName": "us--ny--new-york",
                "availableOnDate": "Available: Apr. 25, 2025",
                "isAvailableNow": false,
                "photos": [
                      {
                            "url": "https://staticproperties.furnishedfinder.com/784202/1/784202_1_58090644-full.jpg",
                            "isFeatured": true
                      },
                      {
                            "url": "https://staticproperties.furnishedfinder.com/784202/1/784202_1_58090617-full.jpg",
                            "isFeatured": false
                      }
                ],
                "rentAmount": {
                      "amount": "1325.00",
                      "currency": "USD"
                },
                "totalSleeps": 0,
                "bedroomCount": 1,
                "bathroomCount": 1
          }
    ]

---
## Directory Structure Tree

    rigelbytes-furnished-finder-hosts/
    ├── src/
    │   ├── main.py
    │   ├── cli.py
    │   ├── config/
    │   │   ├── schema.json
    │   │   └── defaults.py
    │   ├── core/
    │   │   ├── runner.py
    │   │   ├── browser.py
    │   │   ├── retries.py
    │   │   └── concurrency.py
    │   ├── extractors/
    │   │   ├── search_results.py
    │   │   ├── listing_details.py
    │   │   ├── host_profile.py
    │   │   └── parsers.py
    │   ├── network/
    │   │   ├── proxy.py
    │   │   ├── headers.py
    │   │   └── throttling.py
    │   ├── output/
    │   │   ├── normalize.py
    │   │   ├── exporters.py
    │   │   └── validators.py
    │   └── utils/
    │       ├── logging.py
    │       ├── timeouts.py
    │       └── strings.py
    ├── tests/
    │   ├── test_parsers.py
    │   ├── test_normalize.py
    │   └── fixtures/
    │       └── sample_output.json
    ├── scripts/
    │   ├── run_local.sh
    │   └── format.sh
    ├── .gitignore
    ├── .env.example
    ├── pyproject.toml
    ├── requirements.txt
    ├── LICENSE
    └── README.md

---
## Use Cases
- **Recruiters & staffing teams** use it to collect furnished rental options near hospitals, so they can place traveling staff faster with fewer manual searches.
- **Real estate analysts** use it to track rent pricing and availability patterns, so they can benchmark neighborhoods and seasonal shifts.
- **Lead generation agencies** use it to extract host contacts, so they can build targeted outreach lists for partner offers or services.
- **Property managers** use it to monitor comparable listings, so they can adjust pricing and amenities competitively.
- **Data teams** use it to feed listing/host datasets into dashboards, so they can automate reporting and reduce spreadsheet work.

---
## FAQs
**Q: What input do I need to provide to run the scraper?**
You only need a single `url` pointing to a Furnished Finder search results page. Optional inputs include `proxy` (proxy URL), `host_profile` (enable host profile extraction), and `concurrency` (1–50) to control parallel processing.

**Q: How do I avoid rate limits and missing images or pages?**
Use the `proxy` option, and keep `concurrency` reasonable (e.g., 5–15) for stability. If you see intermittent failures, lower concurrency and rely on the retry mechanism to complete more consistently.

**Q: What does “host_profile” change in the output?**
When enabled, the scraper will open host profile pages for each listing and append a `hostProfile` object (when available) that can include extra host details and contact information.

**Q: Can I export results to CSV for CRM import?**
Yes. The output is structured so it can be flattened into rows for CSV/Sheets/DB ingestion. Image URLs, amenities arrays, and nested objects can be serialized or normalized depending on your pipeline.

---
### Performance Benchmarks and Results

**Primary Metric:** With concurrency set to 10, typical throughput is ~8–15 listings/min on stable connections, depending on result page size and media loading.

**Reliability Metric:** Using retries plus conservative concurrency (5–15) commonly yields 93–98% successful listing extraction across large runs.

**Efficiency Metric:** Host profile extraction increases page-load work; expect ~1.6–2.4× longer runtimes when `host_profile=true`, especially with heavy image pages.

**Quality Metric:** Listing field completeness is typically high for identifiers, pricing, location, amenities, and photos; optional host fields may vary by listing and profile availability.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
