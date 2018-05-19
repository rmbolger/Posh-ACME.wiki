## Invoke-WebRequest vs Invoke-RestMethod

The ACME protocol relies on sending things like 'Replay-Nonce' and 'Location' in a response header rather than part of the response body. `Invoke-RestMethod` in Windows PowerShell 5.1 has no way of capturing response headers. So we need to use `Invoke-WebRequest` instead for now, grab the nonce from the Headers property, and manually parse the Content property with `ConvertFrom-Json` rather than having PowerShell do it for us.

Ironically, PowerShell Core 6 has added `-ResponseHeadersVariable` which solves this problem. But there are other reasons we can't migrate to PowerShell Core right now. So we're left hoping they back-port the parameter or sufficient time passes that restricting people to Core is feasible.

## BouncyCastle Dependency

When I originally started this project, I was really hoping to keep everything pure .NET with no binary library dependencies. When I was initially only working with account keys, it seemed doable. But as I continued towards more heavy X509 stuff like generating cert requests, exporting PFXs and generating PEMs, it became apparent that I'd have to start relying on the legacy COM [Certificate Enrollment API](https://msdn.microsoft.com/en-us/library/windows/desktop/aa374863(v=vs.85).aspx) which is a lot harder to deal with and would make the whole project harder to maintain.

I briefly contemplated trying to fill in the gaps by shell'ing out to built-in command line tools like certreq and certutil, but they're just not flexible enough to do what I needed. So I turned to what seems to be the most common free 3rd party crypto library, BouncyCastle. And while it's certainly not perfect (particularly in the documentation department for the c# version), it's good enough for now.

And it does look like the native .NET BCL will be getting better crypto-wise soon. There's already a CertificateRequest class in .NET Core 2.0 which is supposed to also show up in .NET 4.7.2 which is in preview at the moment. So I apologize for adding a 2 MB dependency on what should be a 0.2 MB module. But I'll try to replace it with native class libraries as soon as I can.

P.S. Totally not trying to rag on BouncyCastle here. I can't imaging trying to maintain an open source crypto library, particularly one that works largely the same between two different languages. I'm hugely grateful to that team. I just wish I didn't have to spend so much time searching for examples and tracing the source in Visual Studio to figure out how to do stuff.

## Can't use EC Keys on PowerShell Core

~~In .NET Core 2.0 which is what is distributed with PowerShell Core 6, the [`ECDsaOpenSsl`](https://docs.microsoft.com/en-us/dotnet/api/system.security.cryptography.ecdsaopenssl) implementation is missing the `SignData` method which means we can't sign stuff using EC-based keys on non-Windows platforms.~~

~~Additionally, [`ECDsaCng`](https://docs.microsoft.com/en-us/dotnet/api/system.security.cryptography.ecdsacng?view=netcore-2.0) in PowerShell Core on Windows has the [`SignData`](https://docs.microsoft.com/en-us/dotnet/api/system.security.cryptography.ecdsacng.signdata?view=netcore-2.0) method, but I can't get it to work for some reason. The same code that works in Desktop edition throws an exception in Core, *"Cannot find an overload for "SignData" and the argument count: "1"."* If anyone knows what I'm doing wrong here, I'd love to hear about it.~~

Update 2018-05-19: I figured out what I was doing wrong with EC keys on Core and now I'm re-visiting whether I can make everything Core compatible. Wish me luck.

## instdev.ps1 script throws Copy-Item error

It's a known PowerShell limitation that once a DLL has been loaded into the session's AppDomain, there's no way to unload it. So if you're working on the module and using the instdev.ps1 script to synchronize changes and reload, you'll get an error because it can't overwrite the in-use BouncyCastle DLL. This should be fine to ignore because they BouncyCastle library shouldn't be changing very often. The other option is to close the existing PowerShell session and start a new one.