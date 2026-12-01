---
page_title: "shellrentv3"
subcategory: "DNS Providers"
---

-> The following documentation is auto-generated from the ACME
provider's API library [lego](https://go-acme.github.io/lego/).  Some
sections may refer to lego directly - in most cases, these sections
apply to the Terraform provider as well.

# Shellrent v3 DNS Challenge Provider

The `shellrentv3` DNS challenge provider can be used to perform DNS challenges for
the [`acme_certificate`][resource-acme-certificate] resource with
[Shellrent v3](https://www.shellrent.com/).

[resource-acme-certificate]: ../resources/certificate.md

For complete information on how to use this provider with the `acme_certifiate`
resource, see [here][resource-acme-certificate-dns-challenges].

[resource-acme-certificate-dns-challenges]: ../resources/certificate.md#using-dns-challenges

## Example

```hcl
resource "acme_certificate" "certificate" {
  ...

  dns_challenge {
    provider = "shellrentv3"
  }
}
```
## Argument Reference

The following arguments can be either passed as environment variables, or
directly through the `config` block in the
[`dns_challenge`][resource-acme-certificate-dns-challenge-arg] argument in the
[`acme_certificate`][resource-acme-certificate] resource. For more details, see
[here][resource-acme-certificate-dns-challenges].

[resource-acme-certificate-dns-challenge-arg]: ../resources/certificate.md#dns_challenge

In addition, arguments can also be stored in a local file, with the path
supplied by supplying the argument with the `_FILE` suffix. See
[here][acme-certificate-file-arg-example] for more information.

[acme-certificate-file-arg-example]: ../resources/certificate.md#using-variable-files-for-provider-arguments

* `SHELLRENTV3_CLIENT_ID` - OAuth2 client ID.
* `SHELLRENTV3_CLIENT_SECRET` - OAuth2 client secret.

* `SHELLRENTV3_HTTP_TIMEOUT` - API request timeout in seconds (Default: 30).
* `SHELLRENTV3_POLLING_INTERVAL` - Time between DNS propagation check in seconds (Default: 2).
* `SHELLRENTV3_PROPAGATION_TIMEOUT` - Maximum waiting time for DNS propagation in seconds (Default: 60).

The OAuth2 client requires the scopes: `purchases:read`, `domains:read` and `domains:write`.

