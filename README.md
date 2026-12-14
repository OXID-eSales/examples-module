# OXID eShop Examples Module

[![Development](https://github.com/OXID-eSales/examples-module/actions/workflows/trigger.yaml/badge.svg?branch=b-7.6.x)](https://github.com/OXID-eSales/examples-module/actions/workflows/trigger.yaml)
[![Latest Version](https://img.shields.io/packagist/v/OXID-eSales/examples-module?logo=composer&label=latest&include_prereleases&color=orange)](https://packagist.org/packages/oxid-esales/examples-module)
[![PHP Version](https://img.shields.io/packagist/php-v/oxid-esales/examples-module)](https://github.com/oxid-esales/examples-module)

[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=OXID-eSales_examples-module&metric=alert_status)](https://sonarcloud.io/dashboard?id=OXID-eSales_examples-module)
[![Coverage](https://sonarcloud.io/api/project_badges/measure?project=OXID-eSales_examples-module&metric=coverage)](https://sonarcloud.io/dashboard?id=OXID-eSales_examples-module)
[![Technical Debt](https://sonarcloud.io/api/project_badges/measure?project=OXID-eSales_examples-module&metric=sqale_index)](https://sonarcloud.io/dashboard?id=OXID-eSales_examples-module)


The examples module contains examples for the most common use cases (see below)
like OXID suggests it could be implemented.

This module also comes with all the quality tools OXID recommends to use.

## Table of contents
1. [Branch compatibility](#branch-compatibility)
2. [The Idea](#the-idea)
3. [Goals](#goals)
4. [Examples](#examples)
5. [Install and try it out](#install-and-try-it-out)
6. [Development installation](#development-installation)
7. [Development installation on OXID eShop SDK](#development-installation-on-oxid-eshop-sdk)
8. [Things to be aware of](#things-to-be-aware-of)
9. [Building the frontend assets](#building-the-frontend-assets)
10. [Running tests and quality tools](#running-tests-and-quality-tools)
11. [Additional info](#additional-info)

## Branch compatibility

* b-7.6.x branch and v2.2+ releases - compatible with OXID eShop compilation 7.6.x and the respective branch
* b-7.5.x branch and v2.1+ releases - compatible with OXID eShop compilation 7.5.x and the respective branch
* b-7.4.x branch and v2.0.x releases - compatible with OXID eShop compilation 7.4.x and the respective branch
* b-7.3.x branch and v1.x releases - compatible with OXID eShop compilation 7.3.x and the respective branch

## The Idea

OXID eSales would like to provide a lightweight reusable example module incorporating
our best practices recommendations to be used for developing own module solutions.

Story:
- Module will extend a block on shop start page to show a greeting message (visible when module is active).
- Module will have a setting to switch between generic greeting message for a logged in user and a personal custom greeting. The Admin's choice which way it will be.
- A logged in user will be able to set a custom greeting depending on module setting. Press the button on start page and be redirected to a module controller which handles the input.
- User custom greetings are saved via shop model save method. We subscribe to BeforeModelUpdate to track how often a user changed his personal greeting.
- Tracking of this information will be done in a new database table to serve as an example for module's own shop model.
- Module will extend the shop's basket model to add info to module specific log file when an item is added into basket. Logging  can be enabled or disabled depending on module setting.
- Module will have console command `oeexamples:logger:read` to read log file.

```bash
./vendor/bin/oe-console oeexamples:logger:read
```

## Goals

Install and try out the module with simple examples to most common development questions.

We would like to encourage following ideas and principles in module development:

* Separate contexts into their own folders (e.g. Greeting, Tracker, ProductVote)
  * Basics of DDD in module development
  * Controllers are our use cases and entry points
  * Services contain business logic
  * Infrastructure contains shop framework/database related code
* Layered architecture within those contexts (e.g. Infrastructure, Service, Controller, Subscriber)
  * Changing the implementation should not affect other layers
  * Interfaces are the contracts between layers
  * Data Transfer Objects (DTOs) used for data exchange between layers
  * Factories are responsible for creating DTOs (e.g. from database rows)
    * Centralizes mapping logic and makes it reusable and testable
* Hexagonal architecture ideas
  * Ports (interfaces here) and adapters (implementations here)
  * Adapters depend on ports, not the other way round
  * Application core is independent of external systems (as much as possible in the current context)
* Dependency injection
  * Allows awesome testability and flexibility
  * Avoids usage of global state (Registry, oxNew, static calls)
    * Use factories to create model objects instead of oxNew directly
* SOLID principles
  * SRP and DIP in focus
* Clean architecture ideas
  * Dependencies point inwards
  * Business logic is independent of frameworks, databases, UIs
* Avoid the extension of shop core classes as much as possible
  * Prefer event listeners, DI service decoration/replacement
  * If extension is necessary, follow minimal invasion principle
* Tests are a good example of Unit usage

## Examples

The repository contains examples of following cases and more:

* [Extending of shop controllers and models](https://github.com/OXID-eSales/examples-module/blob/b-7.6.x/metadata.php#L25)
  * extending a shop model (`OxidEsales\ExamplesModule\Extension\Model\User`) / (`OxidEsales\ExamplesModule\Extension\Model\Basket`)
  * extending a shop controller (`OxidEsales\ExamplesModule\Extension\Controller\StartController`)

* [Controllers as service](https://github.com/OXID-eSales/examples-module/blob/b-7.6.x/src/Greeting/services.yaml#L34)
  * own module controller (`oeem_greeting` with own template and own translations)
  * own module admin controller (`oeem_admin_greeting` with own template and own translations)

* [Using Symfony DI](services.yaml)
  * [Injection of Registry classes with bind](https://github.com/OXID-eSales/examples-module/blob/b-7.6.x/services.yaml#L16)
  * [Service decoration](src/Greeting/Service/Decorator/GreetingValidationDecorator.php) - shows how to decorate services
    * Note: While the example uses validation/truncation for simplicity, better use cases include logging, caching, performance monitoring, or audit trails
    * [Decorator registration](src/Greeting/services.yaml) - using `decorates:` in DI configuration

* [Migrations](di_migrations)
  * extending a shop database table (`oxuser`)
  * DI-registered ("tagged") migrations via a [`MigrationPathProvider`](src/Core/MigrationPathProvider.php) registered in [`bootstrap-services.yaml`](bootstrap-services.yaml) - an alternative to the auto-detected `migration/migrations.yml`, 
    so the migrations can be run for the installed module even while it is deactivated

* [Module lifecycle events](bootstrap-services.yaml)
  * reacting to this module's own activation/deactivation with a [`ModuleLifecycleSubscriber`](src/Core/ModuleLifecycleSubscriber.php) - a DI event subscriber registered in [`bootstrap-services.yaml`](bootstrap-services.yaml) so it is in the container before activation, instead of the deprecated `metadata.php` `onActivate`/`onDeactivate` events

* Accessing the database
  * Model with a database (`OxidEsales\ExamplesModule\Tracker\Model\TrackerModel`)
  * ``oxNew`` object factory example (`OxidEsales\ExamplesModule\Greeting\Infrastructure\Factory\UserModelFactory`)
  * [DAO examples](src/ProductVote/Dao) - lower level abstraction for database access
  * Repository examples - higher level abstraction for data access
    * [GreetingRepository](src/Greeting/Infrastructure/Repository/GreetingRepository.php) - direct database query with QueryBuilder example (consider making DAO instead for cases like this)
    * [UserRepository](src/Greeting/Infrastructure/Repository/UserRepository.php) - loading shop user with model example
    * [TrackerRepository](src/Tracker/Infrastructure/Repository/TrackerRepository.php) - more comprehensive example showing dependencies and DTO usage

* [Various types of module settings](https://github.com/OXID-eSales/examples-module/blob/b-7.6.x/metadata.php#L38)
  * [Help text for a module setting](views/admin_twig/en/module_options.php#L23) - add a `HELP_SHOP_MODULE_<setting name>` key to the admin translations and a help icon with this text is shown next to the setting

* Templates
  * [creating templates for your module](views/twig/templates/greetingtemplate.html.twig)
    * demonstrates usage of a [custom Twig function](src/Greeting/Twig/Extension/ExampleExtension.php) registered via `twig.extension` tag — `{{ example('some param') }}`
    * the function delegates to [ExampleLogicInterface](src/Greeting/Twig/Extension/ExampleLogicInterface.php) — a dedicated service registered in DI, meaning it can have its own dependencies injected
  * [extending of oxid theme templates or blocks](views/twig/extensions/themes)
    * extending a shop admin template block (`admin_user_main_form` - only an extension of a block, without functionality)
    * extending a shop template block (`start_newest_articles`)
  * [extending another module's template blocks](views/twig/extensions/modules/ddoewysiwyg/ddoewysiwyg.html.twig)
    * extending the `ddoe/wysiwyg-editor-module` (Summernote editor) to add custom plugins and options
    * `ddoe_wysiwyg_plugins` block - load additional Summernote plugin scripts via `{{ script() }}`
    * `ddoe_wysiwyg_summernote_options` block - customize editor options (toolbar, fonts, etc.) via `Object.assign()`

* [Building frontend assets with Vite](vite.config.js)
  * TypeScript and SCSS sources live in [node_build](node_build) and are built into `assets/out/build` with `npm ci && npm run build` (or `npm run watch` during development), see [Building the frontend assets](#building-the-frontend-assets)
  * the TypeScript is split into ES modules ([user info service](node_build/js/User/UserInfoService.ts) behind an [interface](node_build/js/User/UserInfoServiceInterface.ts), [greeting button component](node_build/js/Greeting/GreetingButtonComponent.ts) that gets the service injected through its constructor); the [entry file](node_build/js/main.ts) creates and wires them together, like the DI container does in PHP; Vite compiles and bundles them into one `main.min.js`
  * the build checks the types first and stops on errors; `npm run typecheck` runs only the check (settings in [tsconfig.json](tsconfig.json))
  * the built files are included in the [header template](views/twig/extensions/themes/default/layout/header.html.twig) via `{{ style() }}` and `{{ script() }}`; template values (like the session token) are passed to the script through `data-` attributes

* Using the translations for your module specific phrases
  * [in admin](views/admin_twig)
  * [in frontend](translations)

* Events and listeners
  * [Subscribing to shop events](src/Tracker/Subscriber/BeforeModelUpdate.php) - listening to `BeforeModelUpdateEvent`
  * [Creating and dispatching custom module events](src/ProductVote/Event/ProductVotedEvent.php)
    * [Dispatching the event](src/ProductVote/Service/VoteService.php) - triggering events from services

* Testing your module backend and frontend part
  * [Composer aliases for easy running of tests and quality tools](https://github.com/OXID-eSales/examples-module/blob/b-7.6.x/composer.json#L49)
  * [PHPStan array shape type](src/ApiEntrypoint/CustomerInfo/Infrastructure/CustomerGroupRepository.php#L17) - in case data is passed around as arrays instead of type-strict DTOs (for example, rows fetched from the database), describe the array structure with `@phpstan-type`, so static analysis knows its keys and value types
  * [Using the github actions as CI tool with all recommended tools preconfigured for you.](.github)

* [Using variables from .env file](.env)
  * [Access via `getenv()` function](src/Extension/Controller/StartController.php)
    * Note: Changes to environment variables take effect immediately — no cache clearing is required.
  * [Access via DI container](src/Greeting/services.yaml)
    * Note: After updating environment variables, you must clear the cache for changes to take effect.

* [API Entrypoint examples](src/ApiEntrypoint) — four endpoints demonstrating the four authentication models
  * **Public endpoint** — [ProductInfo](src/ApiEntrypoint/ProductInfo/Controller/ProductInfoApiController.php): `GET /api/product-info`
    * No authentication required
    * Returns JSON with active product count of current shop and translated greeting message
    * Demonstrates:
      * `#[Route]` attribute
      * service injection
      * shop/language-aware database view via `ShopAdapterInterface::generateDatabaseViewName()`
      * translation via `ShopAdapterInterface`
  * **JWT-protected endpoints** — [CustomerInfo](src/ApiEntrypoint/CustomerInfo/):
    * Requires `oxid-esales/jwt-authentication-component` — obtain a token via `POST /api/login` (see [JWT component README](https://github.com/OXID-eSales/jwt-authentication-component#login) for details)
    * [`GET /api/customer-groups`](src/ApiEntrypoint/CustomerInfo/Controller/CustomerGroupApiController.php) — requires `ROLE_ADMIN`, returns customer counts per user group
    * [`GET /api/customer-info`](src/ApiEntrypoint/CustomerInfo/Controller/CustomerInfoApiController.php) — requires `ROLE_USER`, returns the authenticated user's ID and email directly from the token; demonstrates `#[CurrentUser]` attribute injecting `ApiUser` as a method parameter without a service layer
  * **Frontend session endpoint** — [UserInfo](src/ApiEntrypoint/UserInfo/Controller/UserInfoApiController.php): `GET /api/user-info`
    * Requires `#[SessionUser]` — active frontend session (`sid` cookie)
    * Requires `oxid-esales/session-authentication-component`
    * Returns logged-in user's first name and greeting controller URL
    * Demonstrates storefront AJAX use case: [header button](views/twig/extensions/themes/default/layout/header.html.twig) fetches endpoint and shows personalized greeting link
  * **Admin session endpoint** — [AdminInfo](src/ApiEntrypoint/AdminInfo/Controller/AdminInfoApiController.php): `GET /api/admin-info`
    * Requires `#[AdminSessionUser(roles: ['ROLE_ADMIN'])]` — active admin session (`admin_sid` cookie)
    * Requires `oxid-esales/session-authentication-component`
    * Returns translated greeting with admin email (e.g. "Hello, Admin admin@example.com")
    * Demonstrates admin AJAX use case: [admin header greeting](views/twig/extensions/themes/admin_twig/include/header_links.html.twig)
  * Each example follows a layered structure with interfaces at every boundary (Controller → Service → Repository → DTO where applicable)
  
**HINTS**:
* Only extend the shop core if there is no other way like listen and handle shop events,
  decorate/replace some DI service.
* Your module might be one of many in the class chain and you should act accordingly (always ensure
  to call the parent method and return the result).
* When extending shop classes with additional methods, best prefix those methods in order to not end
  up with another module picking the same method name and wreacking havoc.
* In case there is no other way than to extend existing shop methods try the minimal invasion principle.
  Put module business logic to a service (which make it easier to test as well) and call the service in the extended shop class.
  If you need to extend the shop class chain by overwriting, try to stick to the public methods.

#### Not yet in here but might come later:
* example for payment gateway extension
* seo url for module controller
* to redirect or not to redirect from inside the shop core
* graphql query/mutation example
* extending the internal part

## Install and try it out

Note: This installation method fits for trying out the module development basics,
its not meant to be used as development base for your own module. Check further
installation/usage methods.

This module is in working state and can be directly installed via composer:
```
composer require oxid-esales/examples-module
./vendor/bin/oe-console oe:database:migrate
```

and [activate the module](https://docs.oxid-esales.com/developer/en/latest/development/modules_components_themes/module/installation_setup/setup.html#setup-activation).

## Customizable parameters

There is a parameter in the `services.yaml` that can be customized for the module:
* `app.log_file_path` - Path to the log file where example log message will be stored.

To modify the parameters, create the `configurable_services.yaml` file in the `var/configuration` folder as
described in the [Documentation](https://docs.oxid-esales.com/developer/en/latest/development/tell_me_about/service_container.html#replacing-oxid-eshop-services-in-a-project),
and overwrite the parameters you want to change. Ex.:

```yaml
parameters:
  app.log_file_path: '/my/custom/filepath/to.log'
```

## Development installation

To be able running the tests and other preconfigured quality tools, please install the module as a [root package](https://getcomposer.org/doc/04-schema.md#root-package).

The next section shows how to install the module as a root package by using the OXID eShop SDK.

In case of different environment usage, please adjust by your own needs.

## Development installation on OXID eShop SDK

The installation instructions below are shown for the current [SDK](https://github.com/OXID-eSales/docker-eshop-sdk)
for shop 7.6. Make sure your system meets the requirements of the SDK.

0. Ensure all docker containers are down to avoid port conflicts

1. Clone the SDK for the new project
```shell
echo MyProject && git clone https://github.com/OXID-eSales/docker-eshop-sdk.git $_ && cd $_
```

2. Clone the repository to the source directory
```shell
git clone --recurse-submodules https://github.com/OXID-eSales/examples-module.git --branch=b-7.6.x ./source
```

3. Run the recipe to setup the development environment, you can decide which shop edition to install. Omitting the flag installs EE.
```shell
./source/recipes/setup-development.sh -e CE
```

You should be able to access the shop with http://localhost.local and the admin panel with http://localhost.local/admin
(credentials: noreply@oxid-esales.com / admin)

## Things to be aware of

The examples module is intended to act as a tutorial module so keep your eyes open for comments in the code.

**NOTES:**
* Acceptance tests are way easier to write if you put an id on relevant fields and buttons in the templates.
* If you can, try to develop on OXID eShop Enterprise Edition to get shop aware stuff right from the start.

### Module migrations

* migrations are intended to bump the database (and eventual existing data) to a new module version (this also goes for first time installation).
* ensure migrations are stable against rerun

This module registers its migrations through the DI container instead of relying on the
auto-detected `migration/migrations.yml`: the migration configuration lives in
[`di_migrations/migrations.yaml`](di_migrations/migrations.yaml) and is exposed by a
[`MigrationPathProvider`](src/Core/MigrationPathProvider.php) tagged
`oxid_esales.migration_path_provider` in [`bootstrap-services.yaml`](bootstrap-services.yaml).
Because it is a bootstrap service, the provider is available for the installed module regardless of
activation, so the migrations run even before the module is activated.

Run all pending migrations (shop + all tagged providers, including this module) via console command:

```bash
./vendor/bin/oe-console oe:database:migrate
```

NOTE: Existing migrations must not be changed. If the database needs a change, add a new migration file. Generate one by calling Doctrine Migrations directly against this module's configuration:

```bash
./vendor/bin/doctrine-migrations migrations:generate \
    --configuration=vendor/oxid-esales/examples-module/di_migrations/migrations.yaml
```

For more information, check the [developer documentation](https://docs.oxid-esales.com/developer/en/latest/development/tell_me_about/migrations.html).


### Where the module namespace points to
As already mentioned above, in the 7.x versions of OXID eShop, the module code only resides in the vendor directory so the
namespace needs to point there. In our case this looks like

```bash
    "autoload": {
        "psr-4": {
            "OxidEsales\\ExamplesModule\\": "src/"
        }
    },
    "autoload-dev": {
        "psr-4": {
            "OxidEsales\\ExamplesModule\\Tests\\": "tests/",
            "OxidEsales\\EshopCommunity\\Tests\\": "./vendor/oxid-esales/oxideshop-ce/tests"
        }
    },
```


## Building the frontend assets

### Requirements

> [!NOTE]
> If the environment was prepared with `recipes/setup-development.sh`, the node container is
> built with the correct versions, so everything is already prepared for you.

Otherwise, make sure the following versions are used:

- Node 26
- npm 11.21

On the SDK, set `NODE_VERSION=26` in the SDK's `.env` file and rebuild the container with
`docker compose build node`.

Everyone working on the module should use the same versions, so builds behave the same for everyone
and upgrades happen deliberately, not whenever a container gets rebuilt.

### Installing the dependencies

The SDK's node container opens in the module root, so the commands can run there directly:

```shell
make node
npm ci
```

`npm ci` installs exactly the versions from the committed `package-lock.json` and never changes the file.
Run it after cloning, after pulling, and when switching branches.

### Building

```shell
npm run build
```

To rebuild automatically on SCSS and TypeScript changes during development, start the watcher:

```shell
npm run watch
```

### Updating the dependencies

Dependency updates are a separate change, not part of feature work:

```shell
npm outdated                  # list the outdated packages
npm update [<package>]        # update within the ranges from package.json
npm install <package>@latest  # move to a new major version
npm audit fix                 # apply security fixes
```

Commit `package.json` and `package-lock.json` together in their own commit. If a merge conflict
occurs in `package-lock.json`, resolve the conflicts in `package.json` first, then run `npm install`
to regenerate the lock file. Do not edit the lock file by hand.

## Running tests and quality tools

Check the ``scripts`` section in the composer.json of the module to get more insight of
preconfigured quality tools available. Example:

```bash
$ composer phpcs
$ composer phpstan
$ composer phpmd
```

### TypeScript tests

The TypeScript sources in `node_build/js` are tested with [Vitest](https://vitest.dev/) in a simulated browser environment (jsdom).
The tests are in [tests/Js](tests/Js), the configuration in [tests/vitest.config.js](tests/vitest.config.js):

```bash
$ npm ci
$ npm run typecheck
$ npm test
$ npm run test:coverage
```

### Integration/Acceptance tests

- install this module into a running OXID eShop
- run `composer update` in module root directory

```bash
$ composer update
```

After this done, check the "scripts" section of module `composer.json` file to see how we run tests.

```bash
$ composer tests-unit
$ composer tests-integration
$ composer tests-codeception
```

NOTE: From OXID eShop 7.0.x on database reset needs to be done with this command (please fill in your credentials)

```bash
$ bin/oe-console oe:database:reset --db-host=mysql --db-port=3306 --db-name=example --db-user=root --db-password=root --force
```

And just in case you need it, admin user can now also be created via commandline
```bash
$ bin/oe-console oe:admin:create-user --admin-email <admin-email> --admin-passowrd <admin-password>
```
for example
```bash
$ bin/oe-console oe:admin:create-user --admin-email admin@oxid-esales.com --admin-password admin
```


### Writing Codeception tests

As a rule of thumb, use codeception tests to ensure the frontend is behaving as expected.
Codeception tests take a while to run, so try to navigate the way between covering the relevant
cases and overtesting.

We definitely need some acceptance tests if the module affects the
frontend like in our example. If the module breaks the frontend, we need to see it asap.

In our case, we cover the reaction of the startpage to the different possibilities
* generic greeting mode (with/without logged in user)
* personal greeting mode (with/without logged in user)
* updating the greeting mode
* ensure module can be activated/deactivated without destroying the shop
* ensure edge case safety like not logged in user directly calling module controller

The great thing about codeception tests is - they can create screenshot and html
output in failure case, so you literally get a picture of the fail (`tests/Coreception/_output/`).

### Github Actions Workflow

The examples-module comes complete with a github actions workflow. No need to rig up some separate continuous integration
infrastructure to run tests, it's all there in [github](https://github.com/OXID-eSales/examples-module/actions).
You will see three files in `.github/workflow` directory. The workflow from
`.github/workflow/trigger.yaml` starts on every `push` and `pull_request` to run the code quality checks and all the module tests.

In our experience it is useful to run the shop tests with the module installed and activated from time to time.
For sure those shop tests have been written with only the shop itself in mind. Your module, depending on what it is doing,
might completely change the shop behaviour. Which means those shop tests with a module might just explode in your face.
Which is totally fine, as long as you can always explain WHY those tests are failing.

Real life example:  There is one shop acceptance test case `OxidEsales\EshopCommunity\Tests\Acceptance\Frontend\ShopSetUpTest:`
which is testing the frontend shop setup. Very good chance this test will fail if a module is around which extends
the class chain. That test is for setting up a shop from scratch so it will simply not expect a module to be around.
And we only need our module to safely work with a working shop. We definitely will decide to skip that `ShopSetUpTest`
as we have a good explanation as to why it will not work. And having this special test case work with our module will give no benefit.

This is only one example, there might be other tests that fail with your module but fail because your module is changing the shop.
In that case the suggestion would be to exclude the original test from the github actions run, copy that test case to your module tests and
update to work with your module. This was for example the strategy used for our reverse proxy modules which are mandatory to not make the shop's
acceptance tests fail. Unless those test cases that somehow bypass reverse proxy cache invalidation. To be on the safe side, we took over those
few test cases to the module and plan to improve the shop tests as soon as possible. We'll gladly also take your PR with improved shop tests ;)

And then there are some few shop tests marked as `@group quarantine` in the doc block. Test in that group have stability issues so they'd better
be excluded as well.

Ps: a failing shop test might also turn up issues in your module, in that case fix the module and let the test live ;)

## Additional info

### Useful links

* Vendor home page - https://www.oxid-esales.com
* Bug tracker - https://bugs.oxid-esales.com
* Developer Documentation - https://docs.oxid-esales.com/developer/en/latest/
* Quality Tools and Requirements - https://docs.oxid-esales.com/developer/en/latest/development/modules_components_themes/quality.html
* Docker SDK - https://github.com/OXID-eSales/docker-eshop-sdk

### Contact us

* In case of issues / bugs, use "Issues" section on github, to report the problem.
* [Join our community forum](https://forum.oxid-esales.com/)
* [Use the contact form](https://www.oxid-esales.com/en/contact/contact-us.html)

In case you have any complaints, suggestions, business cases you'd like an example for
please contact us. Pull request are also welcome.  Every feedback we get will help us improve.
