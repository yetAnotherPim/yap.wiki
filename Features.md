## Full CRUD API

YAP provides a full CRUD API for interacting with its resources.

For a complete reference of the available API endpoints and their details, see the [YAP API Documentation](https://yet-another-pim.eu/api-docs/index.html).

## Product Type Templates

Product Type Templates allow you to define reusable structures for your products. Each product type specifies which fields are available for products of that type and how these fields are configured.

### Managing Product Types

Create and manage product types by defining a unique code and a title.

![Product Type configuration](https://github.com/user-attachments/assets/10e38ba1-457b-4352-a3cb-0767e95d5c4e)

### Configuring Fields

Add fields to a product type and configure each field individually:

* **Field Types**: Select the field type that determines how the field is represented and handled, such as text, number, checkbox, or select.

* **Default Values**: Define a default value for each field.

* **Default Translations**: Provide default translated values for fields in the configured locales.

* **Selection Options**: For select and multi-select fields, define the available options.

* **Required Fields**: Specify whether a field is required.

* **Field Ordering**: Arrange fields in the desired order using drag and drop.

* **Sections**: Group related fields into sections to organize the product form.

These templates provide a consistent structure for products of the same type while allowing you to customize field configurations to meet your requirements.

![Configuring Fields](https://github.com/user-attachments/assets/a01dc400-2155-4b0a-a725-90629850aa61)

![Configuring Field options](https://github.com/user-attachments/assets/d27fcfb3-eb8e-4227-b123-4734fca32d9a)

## Centralized Product Data Management

YAP provides a central place to manage product information, combining product master data, identifiers, and configurable fields in a single interface.

### Product Master Data

Manage essential product information such as the product type, identifiers, and timestamps. Identifiers such as GTIN and INT can be maintained alongside the product's other data.

![Product Master Data](https://github.com/user-attachments/assets/f88c49cb-4605-41f0-addc-1315f24d9fd4)

### Dynamic Product Fields

The Fields tab displays the fields defined by the selected product type. This allows different product types to have their own product data structures without requiring a separate form for each type.

Fields can include text, descriptions, colors, checkboxes, and other supported field types. Related fields can be organized into sections, making product data easier to navigate.

![Dynamic Product Fields](https://github.com/user-attachments/assets/a3cec71f-3322-4d2d-96f1-e87c73639fc8)

### Multilingual Product Data

YAP supports translations of product fields for different locales. Select a locale to view or edit the corresponding translated values alongside the default field values.

This helps you manage product information for multiple languages in one central interface.

## Powerful Plugin Interface

YAP provides a flexible plugin system that allows you to extend the application with additional functionality and integrate custom components.

Plugins can provide their own services.yaml to register services, Twig template directories for custom templates, translation directories for localized messages, and assets for their frontend components.

The Plugin Manager provides an overview of installed plugins, including their versions and activation status. Plugins can be enabled or disabled, and assets can be compiled when required.

![Plugin Manager](https://github.com/user-attachments/assets/db49475b-f7dd-494d-9d3c-9a43ca145198)

### Example Plugins

The following plugins demonstrate how YAP's plugin system can be used to extend the application:

[JsConsumer Plugin](https://github.com/yetAnotherPim/yap/tree/main/src/plugins/JsConsumer) — Provides JavaScript consumer functionality.

[Scheduler Plugin](https://github.com/yetAnotherPim/yap/tree/main/src/plugins/Scheduler) — Integrates scheduled task functionality.

These examples illustrate how plugins can integrate additional functionality into YAP while keeping their implementation organized in separate plugin directories.

Multilingual Content
Create and manage translations for product content across multiple languages.
UI Localization
Translate the user interface into 40 languages, making YAP accessible to users worldwide.
Custom Product Identifiers
Define and manage product identifiers such as GTIN, EAN, and other industry-specific codes.
Advanced Field Filtering
Personalized Table Views
Let each user customize visible columns to create a product overview tailored to their workflow.
Seamless Software Updates
Keep YAP up to date with a maintainable architecture designed to support smooth upgrades and ongoing improvements.
Comprehensive Automated Testing
Continuously test the entire codebase with automated tests throughout development to ensure reliability and maintainability.
Role Management
Product Variants & Inherited Attributes
Digital Asset Management
Automated Data Cleansing
Automatically clean and standardize product data to improve consistency and data quality.
EE
External File Storage
Store and serve product files, including images and datasheets, from external storage providers.
EE
Real-Time Update Notifications
Get notified about product data changes through message brokers such as AMQP or Amazon SQS.
EE
Event-Driven Updates
Publish product data updates to message brokers such as AMQP or Amazon SQS for downstream systems to consume.
Flexible Data Import & Export
Configurable Product Feed Generator
Generate product feeds for different channels with extensive control over fields, filters, and output formats.
Channel-Specific Exports
EE
Custom Data Entities
Create custom entities, such as manufacturers, with dedicated fields to manage entity-specific information.
EE
Scalable Search & Caching
Integrate technologies such as Redis and Elasticsearch to optimize performance when handling large product datasets.
Rich Demo Data
EE
AI-Powered Enrichment & Translation
Use AI to fill in missing product information, generate content, and translate product data into multiple languages.