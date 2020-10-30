# Frequently Asked Questions (FAQ)

## Where is my config? Where is my cert?

Unless you have [[changed the default|(Advanced) Using an Alternate Config Location]],  all Posh-ACME config is in your user profile depending on the OS:

- Windows: `%LOCALAPPDATA%\Posh-ACME`
- Linux: `$HOME/.config/Posh-ACME`
- MacOS: `$HOME/Library/Preferences/Posh-ACME`

The full paths to all cert files for the current order is in the detailed output of `Get-PACertificate`.

```powershell
Get-PACertificate | fl
```

## The underlying connection was closed: Cloud not establish trust relationship for the SSL/TLS secure channel.

This shouldn't ever happen when using a publicly trusted certificate authority such as Let's Encrypt. If it does, an attacker or malware might be trying to [MitM](https://en.wikipedia.org/wiki/Man-in-the-middle_attack) your connection.

However if you're doing development against a test ACME server like [Pebble](https://github.com/letsencrypt/pebble) or a private instance of [Boulder](https://github.com/letsencrypt/boulder), this is normal because the server is likely using a self-signed certificate. You can work around the problem by adding the `-SkipCertificateCheck` parameter to `Set-PAServer`.

If the error seems to be originate from one of the plugins, submit an [issue](https://github.com/rmbolger/Posh-ACME/issues) and we can figure it out.

## Access is denied

The most common reason this error shows up is that you used the `-Install` parameter with `New-PACertificate` and you're not running PowerShell as an elevated process (Run as Administrator). Both the original call to `New-PACertificate` and any subsequent calls to `Submit-Renewal` need to run elevated for the module to install the resulting certificate.

## Refer to sub-problems for more information.

This is generally part of a longer error message and most often shows up when you're trying to create a certificate with multiple names. It means that the error body has additional detail that can help identify what went wrong. You can access the sub-problem data from the Exception object like this.

```powershell
# If you haven't caught the error in a try/catch block, it should be in the first index in the error object
$Error[0].Exception.Data.subproblems | Format-List

# If you did catch the error, it will be in the $_ object
catch {
    $_.Exception.Data.subproblems | Format-List
}
```