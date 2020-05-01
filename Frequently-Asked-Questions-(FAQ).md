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

## Does Posh-ACME work cross platform on PowerShell Core?

Yes as of 2.2.0!...with a few caveats. 

The `-Install` parameter in `New-PACertificate` is not supported on non-Windows platforms and will throw an error if used because there's no certificate store equivalent to install to.

On non-Windows OSes running PowerShell 6.0-6.1.3, there's a [known issue](https://github.com/PowerShell/PowerShell/issues/1654) that breaks the ability to save `[securestring]` and `[pscredential]` parameters on DNS plugins. Most plugins have "Insecure" alternative parameter sets that can be used. See the plugin's guide for details (links on the [[List of Supported DNS Providers]] wiki page).

PowerShell 6.2 [fixes](https://github.com/PowerShell/PowerShell/pull/9199) the bug and allows you to use the secure parameter sets. However when serialized to disk, the values are only obfuscated rather than encrypted.

## Azure Automation or my environment only supports .NET 4.6

I'm currently maintaining a custom Posh-ACME build (primarily for Azure Automation customers) that reduces the .NET requirement down to .NET 4.6.1. It's also distributed via the PowerShell Gallery under the name, [Posh-ACME.net46](https://www.powershellgallery.com/packages/Posh-ACME.net46/2.8.0). The limitations in that version are that it won't run on PowerShell Core and you can't use ECC-based keys. But everything else should work the same. It will be maintained for at least as long as it takes Azure to upgrade their supported .NET Framework to .NET 4.7.1+.

## The underlying connection was closed: Cloud not establish trust relationship for the SSL/TLS secure channel.

This shouldn't ever happen when using a publicly trusted certificate authority such as Let's Encrypt. If it does, an attacker or malware might be trying to [MITM](https://en.wikipedia.org/wiki/Man-in-the-middle_attack) your connection.

However if you're doing development against a test ACME server like [Pebble](https://github.com/letsencrypt/pebble) or a private instance of [Boulder](https://github.com/letsencrypt/boulder), this is normal because the server is likely using a self-signed certificate. You can work around the problem by adding the `-SkipCertificateCheck` parameter to `Set-PAServer`.

If the error seems to be originate from one of the DNS plugins, submit an [issue](https://github.com/rmbolger/Posh-ACME/issues) and we can figure it out.

## Key not valid for use in specified state

This can happen if you try to copy the Posh-ACME profile folder to a different Windows computer or a different user's profile on the same computer. The underlying APIs used to encrypt plugin parameters using `SecureString` and `PSCredential` objects are tied to both the current computer and user and are not portable. Currently, this should only affect saved `PluginArgs` values. So if you re-request a certificate using new `PluginArgs`, it should work and re-save them for the new user/computer.

## Unable to load DLL 'CRYPT32.dll'

This error is currently generated in PowerShell Core 6.0-6.1.3 on non-Windows OSes due to [this PowerShell issue](https://github.com/PowerShell/PowerShell/issues/1654). Upgrade to PowerShell Core 6.2 or use the plugin's "Insecure" parameter sets. Details can be found in the usage guides linked from the [[List of Supported DNS Providers]] wiki page.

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