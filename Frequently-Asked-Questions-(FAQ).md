# Frequently Asked Questions (FAQ)

## Does Posh-ACME work cross platform on PowerShell Core?

Soon! I have a very promising [development branch](https://github.com/rmbolger/Posh-ACME/tree/core-compat) that's almost ready for release. I'm still working through some issues mostly with non-Windows OSes. But I may release it anyway partially broken for non-Windows. Windows will continue to be the primary target for this module because there are a *ton* of great non-Windows ACME clients out there already. [acme.sh](https://github.com/Neilpang/acme.sh) is one of my favorites and was a big influence in how I designed this module.

## The underlying connection was closed: Cloud not establish trust relationship for the SSL/TLS secure channel.

This shouldn't ever happen when using a publicly trusted certificate authority such as Let's Encrypt. If it does, an attacker or malware might be trying to [MITM](https://en.wikipedia.org/wiki/Man-in-the-middle_attack) your connection.

However if you're doing development against a test ACME server like [Pebble](https://github.com/letsencrypt/pebble) or a private instance of [Boulder](https://github.com/letsencrypt/boulder), this is normal because the server is likely using a self-signed certificate. You can work around the problem using a helper function the module exposes like this:

```powershell
[CertValidation]::Ignore()
```

## Key not valid for use in specified state

This can happen if you try to copy the Posh-ACME profile folder to a different Windows computer or a different user's profile on the same computer. The underlying APIs used to encrypt plugin parameters like `SecureString` and `PSCredential` objects are tied to both the current computer and user and are not portable. Currently, this should only affect saved `PluginArgs` values. So if you re-request a certificate using new `PluginArgs`, it should work and re-save them for the new user/computer.

## Unable to load DLL 'CRYPT32.dll'

This error is currently generated in PowerShell Core 6.0.x on non-Windows OSes due to [this PowerShell issue](https://github.com/PowerShell/PowerShell/issues/1654). It should only affect a subset of the DNS plugins. Check the [[List of Supported DNS Providers]] for more info on Core compatibility.