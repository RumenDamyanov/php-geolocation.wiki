# php-geolocation Wiki

Welcome to the documentation for **php-geolocation**. The package requires PHP 8.3. It reads Cloudflare visitor headers and the user agent. It does not geocode, and it does not return a city, region, currency, or coordinates.

The public methods are `getCountryCode()`, `getIp()`, `getPreferredLanguage()`, `getAllLanguages()`, `getUserAgent()`, `getBrowser()`, `getOs()`, `getDeviceType()`, `getResolution()`, `getGeoInfo()`, `getLanguageForCountry()`, `shouldSetLanguage()`, `isLocalDevelopment()`, and `simulate()`. `getOs()` returns `Windows`, `Android`, `iOS`, `Mac OS`, or `Linux`.

Longer pages show application code built around that API. A method that is not in the list above is application code, not a method of this package.

## 📚 Documentation Index

### Getting Started
• [Quick Start Guide](quick-start) - Get up and running in minutes
• [Installation & Setup](installation) - Detailed installation instructions and configuration
• [Basic Usage Examples](basic-usage) - Simple examples to understand core functionality

### Framework Integration
• [Laravel Integration](laravel-integration) - Complete examples with middleware, service providers, and helpers
• [Symfony Integration](symfony-integration) - Event listeners, services, and bundle patterns
• [Pure PHP Integration](pure-php-integration) - Framework-agnostic usage patterns for any PHP application
• [CodeIgniter Integration](codeigniter-integration) - Hooks, controllers, and helper integration

### Advanced Features
• [Local Development Simulation](simulation) - Testing without Cloudflare in development
• [Language Negotiation](language-negotiation) - Advanced multi-language support
• [Client Information Detection](client-detection) - Browser, OS, device, and resolution detection
• [Custom Configuration](configuration) - Advanced configuration options and customization

### Deployment & Production
• [Cloudflare Setup](cloudflare-setup) - Configuring Cloudflare for geolocation
• [Production Best Practices](production) - Performance, security, and monitoring
• [Troubleshooting](troubleshooting) - Common issues and solutions

### Use Cases & Patterns
• [Multi-language Websites](multilang-websites) - Building international applications
• [Geographic Content Delivery](geo-content) - Location-based content serving
• [Analytics & Tracking](analytics) - User analytics and geographic insights
• [API Development](api-patterns) - RESTful APIs with geolocation data

### Reference
• [API Reference](api-reference) - Complete class and method documentation
• [Configuration Reference](config-reference) - All configuration options explained
• [Error Handling](error-handling) - Comprehensive error handling patterns

## 🚀 Quick Navigation

### Common Tasks
• [Add geolocation to existing PHP application](pure-php-integration#adding-to-existing-application)
• [Simulate different countries in development](simulation#country-simulation)
• [Detect user's preferred language](language-negotiation#browser-language-detection)
• [Get comprehensive client information](client-detection#full-client-info)
• [Set up Cloudflare headers](cloudflare-setup#header-configuration)

### Framework-Specific Quick Links
• [Laravel middleware setup](laravel-integration#middleware-setup)
• [Symfony event listener integration](symfony-integration#event-listeners)
• [CodeIgniter hooks configuration](codeigniter-integration#hooks-setup)
• [Plain PHP custom middleware](pure-php-integration#custom-middleware)

## 🔗 External Resources
• [Main Repository](https://github.com/RumenDamyanov/php-geolocation) - Source code and issues
• [Packagist Package](https://packagist.org/packages/rumenx/php-geolocation) - Official Composer package
• [Contributing Guidelines](https://github.com/RumenDamyanov/php-geolocation/blob/master/CONTRIBUTING.md) - How to contribute
• [Security Policy](https://github.com/RumenDamyanov/php-geolocation/blob/master/SECURITY.md) - Security guidelines

## 💡 Tips for Success
1. **Start Simple**: Begin with [basic usage examples](basic-usage) before exploring advanced features
2. **Use Simulation**: Leverage [local development simulation](simulation) for testing without production setup
3. **Follow Patterns**: Check framework-specific integration guides for best practices
4. **Handle Errors**: Review [error handling patterns](error-handling) for robust applications
5. **Optimize Performance**: See [production best practices](production) for scalable deployments

## 📝 Contributing to the Wiki
Found an error or want to add examples? Please see our [Contributing Guidelines](https://github.com/RumenDamyanov/php-geolocation/blob/master/CONTRIBUTING.md) for information on how to improve this documentation.

---

**Last Updated**: July 2025
**Package Version**: Compatible with php-geolocation v1.x
**PHP Requirements**: PHP 8.3+
