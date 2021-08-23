# Public CAs Offering Free ACME Certs

As more and more public certificate authorities hop on the [ACME][rfc00] bandwagon, it is important to understand the details and limitations of their implementations. This page will attempt to keep track of that data.

## ACME CA Info

| Name                       | Free [DV][wk01] Cert Types            | Chain Info     | Rate Limits    | Directory Endpoint                                                                     | Notes                                                    |
| ----                       | --------------------------            | ----------     | -----------    | ------------------                                                                     | -----                                                    |
| [Let's&nbsp;Encrypt][le01] | SAN *(100 names)* and Wildcard        | [Chains][le06] | [Policy][le02] | https://acme-v02.api.letsencrypt.org/directory                                         | [Service Status][le09]<br />[Staging Environment][le03]  |
| [BuyPass][bp01]            | SAN *(5 names)*, **no Wildcard**      | [Roots][bp04]  | [Policy][bp02] | https://api.buypass.com/acme/directory                                                 | [Test Environment][bp03]                                 |
| [ZeroSSL][z01]             | SAN *(name limit?)* and Wildcard      | ??             | ??             | https://acme.zerossl.com/v2/DV90                                                       |                                                          |
| [SSL.com][ss01]            | SAN *(1 name + www)*, **no Wildcard** | ??             | ??             | https://acme.ssl.com/sslcom-dv-rsa (RSA)<br />https://acme.ssl.com/sslcom-dv-ecc (ECC) | See Warning below                                        |

* *All listed CAs currently issue free certs with 90-day lifetimes.*
* *Wildcard names (if supported) count towards Subject Alternative Name (SAN) limits.*
* *"1 name + www" means one domain name plus its www name variant such as `example.com` and `www.example.com`*
* **SSL.com Warning:** If your SSL.com account has funds available, you will be charged for and recieve a paid 1-year certificate instead of a free 90-day certificate. There is no known way to explicitly request only a free certificate.

## ACME Spec and Feature Support

Some of the features in the ACME protocol are optional. Others are mandatory, but not implemented yet by some implementations. Here is the status of those various features in each CA.

| Name                       | [External<br />Account Binding][rfc01] | [Multi-perspective<br />Validation][le05] | [Account<br />Key Rollover][rfc02] | [Account<br />Deactivation][rfc03] | [Account<br />Orders][rfc04] | [IP Address<br />Identifiers][rfc05] | [Pre-Authorization][rfc06] | [Authorization<br />Deactivation][rfc07] | [Cert<br />Revocation][rfc08]             | [Challenge<br />Retrying][rfc09]             |
| ----                       | :------------------------------------: | :---------------------------------------: | :--------------------------------: | :--------------------------------: | :--------------------------: | :----------------------------------: | :------------------------: | :--------------------------------------: | :---------------------------:             | :------------------------------:             |
| [Let's&nbsp;Encrypt][le01] | n/a                                    | :heavy_check_mark:                        | :heavy_check_mark:                 | :heavy_check_mark:                 | :x: *([Planned][le07])*      | :x: *([Planned][le08])*              | :x:                        | :heavy_check_mark:                       | :heavy_check_mark:                        | :x:                                          |
| [BuyPass][bp01]            | n/a                                    | :x:                                       | :heavy_check_mark:                 | :heavy_check_mark:                 | :x:                          | :x:                                  | :heavy_check_mark:         | :heavy_check_mark:                       | :warning:<br />*(Only using account key)* | :warning:<br />*(Client must request retry)* |
| [ZeroSSL][z01]             | Required                               | :x:                                       | :x:                                | :heavy_check_mark:                 | :x:                          | :x:                                  | :x:                        | :heavy_check_mark:                       | :heavy_check_mark:                        | :heavy_check_mark:                           |
| [SSL.com][ss01]            | Required                               | :x:                                       | :x:                                | :x:                                | :x:                          | :x:                                  | :x:                        | :heavy_check_mark:                       | :heavy_check_mark:                        | :warning:<br />*(Client must request retry)* |


* :heavy_check_mark: = Feature supported
* :x: = Feature unsupported
* :warning: = Feature partially supported.
* :question: = Support unknown or untested

[wk01]: https://en.wikipedia.org/wiki/Domain-validated_certificate
[le01]: https://letsencrypt.org/
[le02]: https://letsencrypt.org/docs/rate-limits/
[le03]: https://letsencrypt.org/docs/staging-environment/
[le04]: https://acme-v02.api.letsencrypt.org/directory
[le05]: https://letsencrypt.org/2020/02/19/multi-perspective-validation.html
[le06]: https://letsencrypt.org/certificates/
[le07]: https://github.com/letsencrypt/boulder/issues/3335
[le08]: https://github.com/letsencrypt/boulder/issues/2706
[le09]: https://letsencrypt.status.io/
[rfc00]: https://datatracker.ietf.org/doc/html/rfc8555
[rfc01]: https://datatracker.ietf.org/doc/html/rfc8555#section-7.3.4
[rfc02]: https://datatracker.ietf.org/doc/html/rfc8555#section-7.3.5
[rfc03]: https://datatracker.ietf.org/doc/html/rfc8555#section-7.3.6
[rfc04]: https://datatracker.ietf.org/doc/html/rfc8555#section-7.1.2.1
[rfc05]: https://datatracker.ietf.org/doc/html/rfc8738
[rfc06]: https://datatracker.ietf.org/doc/html/rfc8555#section-7.4.1
[rfc07]: https://datatracker.ietf.org/doc/html/rfc8555#section-7.5.2
[rfc08]: https://datatracker.ietf.org/doc/html/rfc8555#section-7.6
[rfc09]: https://datatracker.ietf.org/doc/html/rfc8555#section-8.2
[bp01]: https://www.buypass.com/
[bp02]: https://community.buypass.com/t/m2r5cj/rate-limits
[bp03]: https://api.test4.buypass.no/acme/directory
[bp04]: https://www.buypass.com/security/buypass-root-certificates
[z01]: https://zerossl.com/
[ss01]: https://www.ssl.com/
