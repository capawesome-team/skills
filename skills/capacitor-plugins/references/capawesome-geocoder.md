# Geocoder

Capacitor plugin for geocoding (address to coordinates) and reverse geocoding (coordinates to address).

**Package:** `@capawesome-team/capacitor-geocoder`

**Platforms:** Android, iOS, Web
**Documentation:** https://capawesome.io/docs/sdks/capacitor/geocoder.md

**Availability:** [Premium SDK](https://capawesome.io/sdks/). Needs a Capawesome Cloud plan and a license key.

## Installation

The registry and the license key are set up in Step 4 of `SKILL.md`. Then install the package:

```bash
npm install @capawesome-team/capacitor-geocoder@9 universal-geocoder@0.14
npx cap sync
```

This installs version 9, the version for Capacitor 9. In a Capacitor 8 project, use `@8`. For Capacitor 7 or 6, see the Compatibility table on the Documentation page.

Keep the version of `universal-geocoder`. The plugin only accepts version 0.14 (`^0.14.2`).

No platform-specific configuration required.

## Usage

### Geocode (Address to Coordinates)

```typescript
import { Geocoder } from '@capawesome-team/capacitor-geocoder';

const geocode = async () => {
  const result = await Geocoder.geocode({
    address: '1600 Amphitheatre Parkway, Mountain View, CA',
  });
  console.log(result.latitude, result.longitude);
};
```

### Reverse Geocode (Coordinates to Address)

```typescript
const geodecode = async () => {
  const result = await Geocoder.geodecode({
    latitude: 37.422,
    longitude: -122.084,
  });
  console.log(result.addresses);
};
```

## Key Options

### Geocode Options

- `address`: The address to geocode.
- `locale`: BCP 47 language tag for the request.
- `webProvider`: `'googlemaps'` or `'openstreetmaps'` (default, Web only).
- `webApiKey`: API key for web geocoding service (Web only).

### Geodecode Options

- `latitude` / `longitude`: Coordinates to reverse geocode.
- `limit`: Maximum number of results (default: 5).
- `webProvider`: `'googlemaps'` or `'openstreetmaps'` (default, Web only).

## Notes

- On Android and iOS, native geocoding services are used.
- On an Android device without a geocoder service, `geocode(...)` and `geodecode(...)` reject with the error code `UNAVAILABLE`. The plugin has no `isAvailable()` method. Handle the error code where these methods are called.
- On Web, Google Maps or OpenStreetMap (Nominatim) can be used as providers.
- When using OpenStreetMap on Web, set `webUserAgent` to identify your application per Nominatim usage policy.
- Returned address fields include `adminArea`, `countryCode`, `countryName`, `postalCode`, `subAdminArea`, `addressLines`, and more.
