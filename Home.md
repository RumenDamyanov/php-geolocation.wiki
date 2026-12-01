# 🌍 php-geolocation

Read a visitor's Cloudflare country header, language, and client hints from PHP 8.3 or newer.

> The package does not geocode. It does not return a city, region, currency, or coordinates. `getOs()` returns `Windows`, `Android`, `iOS`, `Mac OS`, or `Linux`. Methods outside `getCountryCode()`, `getIp()`, `getPreferredLanguage()`, `getAllLanguages()`, `getUserAgent()`, `getBrowser()`, `getOs()`, `getDeviceType()`, `getResolution()`, `getGeoInfo()`, `getLanguageForCountry()`, `shouldSetLanguage()`, `isLocalDevelopment()`, and `simulate()` are application examples, not package methods.

## 📚 Documentation

### 🚀 Getting started
- ⚡ **[Quick Start](quick-start)** — A country code in a few lines
- 📦 **[Installation](installation)** — Composer setup
- 🧩 **[Basic Usage](basic-usage)** — The everyday calls

### 🔌 Frameworks
- 🔺 **[Laravel](laravel-integration)** — Middleware and helpers
- 🎼 **[Symfony](symfony-integration)** — Listeners and services
- 🐘 **[Plain PHP](pure-php-integration)** — No framework required
- 🔥 **[CodeIgniter](codeigniter-integration)** — Hooks and controllers

### ✨ Features
- 🎭 **[Simulation](simulation)** — Fake a country without Cloudflare
- 🌐 **[Languages](language-negotiation)** — Match a country to a site language
- 💻 **[Client Detection](client-detection)** — Browser, OS, device, and resolution
- ⚙️ **[Configuration](configuration)** — Mappings and options
- 📘 **[Config Reference](config-reference)** — Every option

### 🚢 Production
- ☁️ **[Cloudflare](cloudflare-setup)** — The headers this package reads
- 🏭 **[Production](production)** — Running it on a live site
- 🩺 **[Troubleshooting](troubleshooting)** — Missing headers and local requests

### 🎯 Patterns
- 🌍 **[Multi-language Sites](multilang-websites)** — Pick a language for the visitor
- 📰 **[Geo Content](geo-content)** — Show different content by country
- 📊 **[Analytics](analytics)** — Record the country you already have
- 🔌 **[API Patterns](api-patterns)** — Return visitor info from an endpoint

### 📖 Reference
- 📚 **[API Reference](api-reference)** — Classes and methods
- ⚠️ **[Error Handling](error-handling)** — What to do when a header is missing

## 🚀 Common tasks
- 🧩 [Add it to an existing PHP app](pure-php-integration#adding-to-existing-application)
- 🎭 [Simulate a country](simulation#country-simulation)
- 🌐 [Detect a preferred language](language-negotiation#browser-language-detection)
- 💻 [Read client information](client-detection#full-client-info)
- ☁️ [Cloudflare headers](cloudflare-setup#header-configuration)
- 🔺 [Laravel middleware](laravel-integration#middleware-setup)
- 🎼 [Symfony listener](symfony-integration#event-listeners)
- 🔥 [CodeIgniter hooks](codeigniter-integration#hooks-setup)

## 🔗 Elsewhere
- 💻 [Repository](https://github.com/RumenDamyanov/php-geolocation)
- 📦 [Packagist](https://packagist.org/packages/rumenx/php-geolocation)
- 🤝 [Contributing](https://github.com/RumenDamyanov/php-geolocation/blob/master/CONTRIBUTING.md)
- 🔒 [Security](https://github.com/RumenDamyanov/php-geolocation/blob/master/SECURITY.md)

## 💡 Where to go next
1. Start with [basic usage](basic-usage).
2. Fake a country with [simulation](simulation) when you are not behind Cloudflare.
3. Read [error handling](error-handling) before you depend on a header being present.
4. Use [production](production) when the site is live.
