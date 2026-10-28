## Full CRUD API

YAP provides a full CRUD API for interacting with its resources.

For a complete reference of the available API endpoints and their details, see the [YAP API Documentation](https://yet-another-pim.eu/api-docs/index.html).

## Product Type Templates

Product Type Templates allow you to define reusable structures for your products. Each product type specifies which fields are available for products of that type and how these fields are configured.

### Managing Product Types

Create and manage product types by defining a unique code and a title.

![Product Type configuration](https://github.com/user-attachments/assets/10e38ba1-457b-4352-a3cb-0767e95d5c4e)

<img width="1386" height="643" alt="Bildschirmfoto 2026-10-28 um 12 33 21" src="https://github.com/user-attachments/assets/10e38ba1-457b-4352-a3cb-0767e95d5c4e" />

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

<img width="1378" height="852" alt="Bildschirmfoto 2026-10-28 um 12 33 50" src="https://github.com/user-attachments/assets/a01dc400-2155-4b0a-a725-90629850aa61" />

<img width="1392" height="573" alt="Bildschirmfoto 2026-10-28 um 12 40 06" src="https://github.com/user-attachments/assets/d27fcfb3-eb8e-4227-b123-4734fca32d9a" />


Centralized Product Data Management
Powerful Plugin Interface


Define reusable product templates with predefined fields and default values to ensure consistent product data from the start.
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