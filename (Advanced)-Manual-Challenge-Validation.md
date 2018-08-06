# (Advanced) Manual Challenge Validation

- [Intro](#intro)
- [Server Selection](#server-selection)
- [Account Setup](#account-setup)
- [Create an Order](#create-an-order)
- [Authorizations and Challenges](#authorizations-and-challenges)

## Intro

The beauty of the ACME protocol is that it's a [*(draft)* open standard](https://tools.ietf.org/html/draft-ietf-acme-acme). And while Posh-ACME primarily targets users who want to avoid understanding all of the protocol complexity, it also exposes functions that allow you to do things a bit closer to the protocol level than just running `New-PACertificate` and `Submit-Renewal`. This can enable more advanced automation scenarios and allow you to support additional challenge types that the module doesn't directly support yet. This tutorial will focus on the latter and walk through how to generate a certificate using the `http-01` challenge.

From a high level, the ACME conversation looks something like this:

- Create an account
- Create a certificate order
- Prove control of the "identifiers" (names) in the requested cert by answering challenges
- Finalize the order by submitting a CSR
- Download the signed certificate

If you're curious about what's going on under the hood during this tutorial, it is advised to append `-Verbose` to your commands or run `$VerbosePreference = 'Continue'`. If you really want to get deep, you can also turn on debug logging by running `$DebugPreference = 'Continue'`. The defaults for both of those preferences are `SilentlyContinue` if you want to change them back later.

## Server Selection

It is always advised **not** to use the production Let's Encrypt server while testing code. The staging server is the easiest alternative, but still has some rate limits that you can run afoul of if you're not careful. There is also [Pebble](https://github.com/letsencrypt/pebble) which is a tiny ACME server you can self-host and is built for testing code against. For simplicity, we'll select the Let's Encrypt staging server.

```powershell
Set-PAServer LE_STAGE
```

## Account Setup

Requesting a certificate always starts with creating an account on the ACME server which is basically just a public/private key pair that is used to sign the protocol messages you send to the server along with some metadata like one or more email addresses to send expiration notifications to. If you've been previously using the module against the staging server, you likely already have an account. If so, you can either skip this section or create a second account which is also supported.

```powershell
New-PAAccount -AcceptTOS -Contact 'me@example.com'
```

## Create an Order

The only required parameter for a new order is the set of names you want included in the certificate. Optional parameters include things like `-KeyLength` to change the private key type/size, `-Install` which tells Posh-ACME to automatically store the signed cert in the Windows certificate store *(requires local admin)*, and `-PfxPass` which lets you set the decryption password for the certificate PFX file.

In this example, we're not going to create a wildcard cert because they [require using DNS challenge validation](https://community.letsencrypt.org/t/acme-v2-and-wildcard-certificate-support-is-live/55579) and we're going to be dealing with HTTP challenges.

```powershell
New-PAOrder 'site1.example.com','site2.example.com'
```

Assuming you didn't use names that were previously validated on this account, you should get output that looks something like this where the status is `pending`. If the status is `ready`, create an order with different names that haven't been previously validated.

```
MainDomain        status  KeyLength SANs              OCSPMustStaple CertExpires
----------        ------  --------- ----              -------------- -----------
site1.example.com pending 2048      site2.example.com False
```

## Authorizations and Challenges

TODO