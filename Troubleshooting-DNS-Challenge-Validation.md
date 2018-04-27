# Overview

One of the more common problems using DNS challenge validation with ACME is when the server thinks your TXT records either don't exist or are invalid. There are a number of reasons why this might be the case and in this guide, we'll go over some of the possibilities. But first, let's review how to query TXT records.

# Querying TXT records

`nslookup` is the primary tool most people use to do DNS queries from Windows because it's installed by default and available on every Windows OS since basically forever. PowerShell has `Resolve-DnsName` but only since Windows 8/2012. So we'll focus on `nslookup` for now.

```
TODO
```

# DNS Propagation Delays

In many environments, the DNS server you are adding records to is not the same server that the Internet is sending queries to. Depending on the server and the DNS architecture, there may be both database replication delays and DNS zone transfer delays to slave servers.

By default, Posh-ACME sleeps for 2 minutes after writing TXT records for a certificate before it tells the ACME server to try and validate them. But 2 minutes might not be long enough for your particular environment. In that case, you can use the `-DnsSleep` parameter to modify the default sleep time. It takes a value in seconds. So if you needed 5 minutes, you'd use `-DnsSleep 300`.

And rather than just blindly cranking up the delay when you're having a problem, it's a good idea to actually measure instead.

- Manually create a record
- Start a timer
- Query the record with nslookup or dig every few seconds until you see the change
- Make a note of the total time
- Add a 30 second buffer or so and use that value for `-DnsSleep`

If you never see the change, it's possible you're having a different problem.