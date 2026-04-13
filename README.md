# e-facture-dz Examples

Sample invoices for [Algeria's e-invoicing open standard](https://github.com/e-facture-dz/spec).

## Invoices

| File | Description |
|------|-------------|
| [minimal-invoice.json](invoices/minimal-invoice.json) | Minimum required fields only |
| [complete-invoice.json](invoices/complete-invoice.json) | All fields populated |
| [credit-note.json](invoices/credit-note.json) | Credit note (avoir) example |

## Validation

Validate any example against the schema:

```bash
# Using the reference validator
npx @e-facture-dz/validator invoices/minimal-invoice.json

# Using ajv CLI
npx ajv validate -s ../spec/schemas/efacture-dz-1.0.schema.json -d invoices/minimal-invoice.json
```

## Related

- [spec](https://github.com/e-facture-dz/spec) — Protocol specification
- [validator](https://github.com/e-facture-dz/validator) — Reference TypeScript validator

## License

[Apache 2.0](LICENSE)
