# Change Log for OXID eShop Examples Module

All notable changes to this project will be documented in this file.
The format is based on [Keep a Changelog](http://keepachangelog.com/)
and this project adheres to [Semantic Versioning](http://semver.org/).

## [v2.2.2] - unreleased

### Changed
- Committed `package-lock.json` to pin JS development dependencies

## [v2.2.1] - 2026-11-10

### Changed
- Use correct WYSIWYG Editor module version in composer.json

## [v2.2.0] - 2026-11-09

### Added
- Example of DI-registered ("tagged") module migrations
- Example of a module setting help text (`HELP_SHOP_MODULE_<setting name>` language key)
- Example of typing array data with a PHPStan array shape (`@phpstan-type`) where no DTO is used, shown on the database rows in `CustomerGroupRepository`
- Example of building frontend assets (TypeScript, SCSS) with Vite, with the TypeScript organized like the PHP side:
  a service and a component behind interfaces, wired together with constructor injection in `main.ts`
- Example of TypeScript tests with Vitest, including a data provider (`it.each`) and coverage reports

### Changed
- Update module to work with OXID eShop 7.6
- Update PHPUnit to 12.5
- Module migrations moved out of the auto-detected `migration/migrations.yml` into
  `di_migrations/migrations.yaml`
- The storefront header greeting button script moved from an inline `<script>` in the template to the Vite-built `main.min.js`;
  the button got its own style, using the red from the shop logo
- Module activation/deactivation handling reworked: the deprecated `metadata.php` `onActivate`/`onDeactivate`
  events and the `Core\ModuleEvents` class were replaced by the `Core\ModuleLifecycleSubscriber` event subscriber,
  registered in `bootstrap-services.yaml`

## [v2.1.1] - 2026-05-29

### Changed
- Allow both dev and tagged versions for component dependencies

## [v2.1.0] - 2026-05-18

### Changed
- Updated for OXID eShop 7.5.x compatibility
- PHP 8.3-8.5 support (removed PHP 8.2)
- README and dev recipes now invoke the `oe-eshop-db_migrate` console binary instead of the legacy `oe-eshop-doctrine_migration` name

### Added
- `ddoe/wysiwyg-editor-module` dependency
- Example of extending another module's Twig blocks - customizing the Summernote WYSIWYG editor with additional plugins and options
- API Entrypoint examples
- Example of a Twig extension exposing a custom function (`ExampleExtension` / `ExampleLogic`) used in the greeting template

## [v2.0.0] - 2025-11-27

### Added
- Added the UserInterface with getId method to rely on
- SaveGreetingRequestInterface extracted from the Service layer
- Example of triggering an event after the vote action (new event - ProductVotedEvent)
- TrackerInterface added to not rely on the shop model directly
- Editorconfig file for more consistent coding style between devs

### Changed
- Switch to OXID eShop 7.4 as dev dependency - updated the recipe and github workflows.
- Segregate the Settings interface and moved pieces to their own domain directories:
  - LoggingSettingsInterface
  - GreetingSettingsInterface
- Reworked how the active user is accessed - do not use the getUser controller method anymore.
  - Its better to not rely on the old controller abstractions. 
- Restructured the directories in Tracker - Repository and Factory goes to Infrastructure directory.
- README improved with more information on the module Goals and more links to concrete example cases

### Fixed
- More waiting time for the acceptance tests to avoid random failures.

## [v1.0.0] - 2025-06-05

### Added
- The module is extracted from the [Module template](https://github.com/OXID-eSales/module-template) repository.

[v2.2.1]: https://github.com/OXID-eSales/examples-module/compare/v2.2.0...v2.2.1
[v2.2.0]: https://github.com/OXID-eSales/examples-module/compare/v2.1.1...v2.2.0
[v2.1.1]: https://github.com/OXID-eSales/examples-module/compare/v2.1.0...v2.1.1
[v2.1.0]: https://github.com/OXID-eSales/examples-module/compare/v2.0.0...v2.1.0
[v2.0.0]: https://github.com/OXID-eSales/examples-module/compare/v1.0.0...v2.0.0
