# Structured Data Debug Notes

The validation error is caused by the top-level entity:

- `@type: "LegalService"` is treated as a local business entity.
- Local business entities are expected to include an `address`.
- In your original graph, the root `#firm` node did not have an `address`, so validators report:
  `A value for the address field is required.`

## Fix applied

Add a valid `PostalAddress` to the root `#firm` node (or change the root type to `Organization` if you do not want it treated as a local business).

Below is the corrected root node with an address:

```json
{
  "@type": "LegalService",
  "@id": "https://youhurtwefight.com/#firm",
  "name": "The Law Offices of Ron Sholes, P.A.",
  "url": "https://youhurtwefight.com/",
  "telephone": "+1-904-805-1500",
  "slogan": "You Hurt? We Fight!",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "4981 Atlantic Boulevard",
    "addressLocality": "Jacksonville",
    "addressRegion": "FL",
    "postalCode": "32207",
    "addressCountry": "US"
  },
  "areaServed": [
    { "@type": "AdministrativeArea", "name": "Northeast Florida" },
    { "@type": "City", "name": "Jacksonville" },
    { "@type": "City", "name": "Orange Park" },
    { "@type": "City", "name": "Palatka" },
    { "@type": "City", "name": "Starke" }
  ],
  "knowsAbout": [
    "personal injury law",
    "car accident attorney",
    "truck crash lawyer",
    "motorcycle accident lawyer",
    "wrongful death attorney",
    "slip and fall lawyer",
    "injury claim help"
  ],
  "department": [
    { "@id": "https://youhurtwefight.com/#office-jacksonville-atlantic-4981" },
    { "@id": "https://youhurtwefight.com/#office-jacksonville-norwood-4608" },
    { "@id": "https://youhurtwefight.com/#office-jacksonville-103rd-6850" },
    { "@id": "https://youhurtwefight.com/#office-orange-park-blanding-637-ste4" },
    { "@id": "https://youhurtwefight.com/#office-palatka-reid-700" },
    { "@id": "https://youhurtwefight.com/#office-starke-north-temple-486" }
  ]
}
```

## Optional hardening

- Ensure each page only outputs one consistent LocalBusiness/LegalService graph.
- Avoid mixing plugin-generated LocalBusiness schema with custom JSON-LD unless merged carefully.
- Re-test in Google Rich Results Test and Schema Markup Validator after deployment.
