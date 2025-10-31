# Crooked Sentry Dashboard

Flutter web application for home automation dashboard, providing a unified interface for:
- Network detection (LAN/VPN/Internet)
- Frigate NVR integration
- Home Assistant integration
- Command center with camera views

## Architecture

Clean architecture with separation of concerns:
- **lib/core/**: Business logic, models, services
- **lib/features/**: Feature-specific widgets and pages
- **lib/shared/**: Reusable widgets and utilities

See [ARCHITECTURE.md](ARCHITECTURE.md) for detailed documentation.

## Development

**Prerequisites:**
- Flutter SDK 3.24.5+
- Dart 3.5.4+

**Quick Start:**
```bash
# Install dependencies
flutter pub get

# Run tests
flutter test

# Run in Chrome (development)
flutter run -d chrome

# Build for production
flutter build web
```

## Network Detection

See [NETWORK_DETECTION.md](NETWORK_DETECTION.md) for details on the multi-layer caching strategy.

## Deployment

Built artifacts in `build/web/` are deployed to the Raspberry Pi via the infrastructure repository's Ansible playbooks.

See the [crooked-sentry](https://github.com/josephmienko/crooked-sentry) repository for deployment configuration.

## Testing

98+ unit tests covering:
- Network detection and caching
- Navigation state management
- Scroll handling
- Footer controller
- Layout management

```bash
flutter test
```

## License

See [LICENSE](LICENSE)
