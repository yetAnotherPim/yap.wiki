## Demo Data

YAP provides a console command to generate demo data for testing and demonstration purposes.

### Generate demo data

```bash
php bin/console yap:demo-data
```

By default, 100 additional products are generated.

Use the `--count` option to specify a different number of products:

```bash
php bin/console yap:demo-data --count=10000
```

### Notes

- The `--count` option specifies the number of additional products to generate.
- Existing reference data (locales, field types and product types) is reused.
- Each invocation generates additional products; existing products are not replaced.
- When running in the `dev` environment, set `APP_DEBUG=0` to reduce memory consumption when generating large amounts of data:

```bash
APP_DEBUG=0 php bin/console yap:demo-data --count=10000
```