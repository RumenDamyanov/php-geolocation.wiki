# Quick Start Guide

Get up and running with php-geolocation in under 5 minutes! This guide will walk you through installation and your first geolocation detection.

## Installation

```bash
composer require rumenx/php-geolocation
```

## Basic Usage

### 1. Simple Country Detection

```php
<?php
require_once 'vendor/autoload.php';

use Rumenx\Geolocation\Geolocation;

// Initialize with current request
$geo = new Geolocation();

// Get visitor's country
$country = $geo->getCountryCode(); // e.g., 'US', 'CA', 'DE'

echo "Visitor is from: {$country}";
```

### 2. Get All Information

```php
// Get comprehensive visitor information
$info = $geo->getGeoInfo();

print_r($info);
// Output:
// [
//     'country_code' => 'US',
//     'ip' => '192.168.1.1',
//     'preferred_language' => 'en-US',
//     'all_languages' => ['en-US', 'en'],
//     'browser' => ['browser' => 'Chrome', 'version' => '91.0'],
//     'os' => 'Windows 10',
//     'device' => 'desktop',
//     'resolution' => ['width' => 1920, 'height' => 1080]
// ]
```

### 3. Language Detection

```php
// Country to language mapping
$countryToLanguage = [
    'US' => ['en'],
    'CA' => ['en', 'fr'],
    'DE' => ['de'],
    'FR' => ['fr'],
];

$geo = new Geolocation($_SERVER, $countryToLanguage);

// Get detected language
$language = $geo->getLanguageForCountry($geo->getCountryCode());
echo "Suggested language: {$language}"; // e.g., 'en', 'fr', 'de'
```

## Local Development

The package automatically detects local development environments and provides simulation:

```php
// This works in local development without Cloudflare
$geo = new Geolocation();

if ($geo->isLocalDevelopment()) {
    // Simulate a specific country for testing
    $geo = Geolocation::simulate('DE'); // German visitor
}

$country = $geo->getCountryCode(); // Returns 'DE' in simulation
```

## Framework Integration Examples

### Laravel (Quick Example)
```php
// In a controller
public function index(Request $request)
{
    $geo = new Geolocation();
    $country = $geo->getCountryCode();

    return view('welcome', compact('country'));
}
```

### Symfony (Quick Example)
```php
// In a controller
public function index(): Response
{
    $geo = new Geolocation();
    $country = $geo->getCountryCode();

    return $this->render('home.html.twig', [
        'country' => $country
    ]);
}
```

## What's Next?

- 📖 **[Basic Usage Examples](basic-usage)** - More detailed examples and patterns
- ⚡ **[Laravel Integration](laravel-integration)** - Complete Laravel setup with middleware
- 🎭 **[Local Development Simulation](simulation)** - Advanced testing capabilities
- 🌍 **[Language Negotiation](language-negotiation)** - Multi-language website support

## Need Help?

- 📚 Check the [troubleshooting guide](troubleshooting)
- 🐛 [Report issues](https://github.com/RumenDamyanov/php-geolocation/issues) on GitHub
- 💬 See [examples directory](https://github.com/RumenDamyanov/php-geolocation/tree/master/examples) for working code

---

**Next**: [Installation & Setup](installation) for detailed configuration options.
