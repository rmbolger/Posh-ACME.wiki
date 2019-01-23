# (Advanced) Using an Alternate Config Location

As of version 3.2.0, you can now configure Posh-ACME to use a different config location than the default path in the current user's profile folder. To do so, just set an environment variable called `POSHACME_HOME` prior to running `Import-Module` or calling your first function. This can be done directly in the PowerShell session or any other standard way of setting environment variables in your OS or config management system. If the module was already imported before setting the environment variable, can re-import with the `-Force` parameter to pick up the new location as follows:

```powershell
$env:POSHACME_HOME = 'C:\my\path'
Import-Module Posh-ACME -Force
```

## Why Bother?

The default config location is specific to the OS the module is running on.

- Windows: `%LOCALAPPDATA%\Posh-ACME`
- Linux: `$HOME/.config/Posh-ACME`
- MacOS: `$HOME/Library/Preferences/Posh-ACME`

While the default config location is fine for most standard use-cases, there are legitimate reasons to host the config in a more central location. A common one is to enable multiple different users to manage certificates. Another might simply be easier integration with the application using the certificate.

## IMPORTANT: Encrypted Plugin Parameters

On Windows OSes, most DNS plugins default to using "secure" versions of various plugin parameters like passwords and API tokens. These secure parameters are encrypted when saved such that only the current user on the current computer can decrypt them. But most plugins also have "insecure" versions of those parameters because the encryption doesn't currently work on non-Windows OSes. If you are using an alternate config location so that multiple users on the system can manage certificates, **you must use the insecure plugin parameter versions in order to allow different users to access the same account config**. See the plugin's readme for specific details on the insecure parameter versions.

Though not recommended, you could also share a config location with encrypted plugin parameters as long as each user creates their own ACME accounts. However if one user tried to use another user's account, errors would be thrown.