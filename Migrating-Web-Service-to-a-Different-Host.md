# Migrating Web Service to a Different Host

Recently I had to migrate a client's web service to a new host on AWS. Our goal was to move `wwww` service only while keeping everything else intact, including `mail`. More importantly, We want to leave domain name service at the current service provider as well.

For illustration purpose, I'll use `myexample.com` as the domain name, `1.2.3.4` as the current/old IP address, and `6.7.8.9` for the new host on AWS.

## Before Migration

This is the relevant part of the zone file before migration.

### A Records

    @ --> 1.2.3.4

where `@` is the root, or the zone name itself, in this case `myexample.com`.

### CNAME (Canonical Name) Records

The following aliases are defined, both pointing to the naked domain `myexample.com`.  

    www  --> myexample.com
    mail --> myexample.com

The `www` one allows anyone to type either `www.myexample.com` or `myexample.com` to access the client's web home page.

### MX Records (Mail Exchanger)

    @ 10 --> mx.spamexperts.com
    @ 20 --> fallbackmx.spamexperts.com
    @ 30 --> lastmx.spamexperts.com

The values above (10, 20, and 30) are the priorities of mail exchangers and lower ones are preferred over higher ones. 

## After Migration

We made the following changes.

### CNAME (Canonical Name) Records

Removed `mail` from CNAME, keeping `www` only, pointing to naked domain name `myexample.com`.

    www  --> myexample.com

### A Records

    @    --> 6.7.8.9
    www  --> 6.7.8.9
    mail --> 1.2.3.4

### MX Records

It is important to NOT change any MX record values if we don't want to switch mail service.

During migration, we intentionally set the TTL (Time to Live) for those changed entries to 60 (seconds) hoping for quicker cache refresh.  Once we are done, we change them back to their normal value 14400 (seconds), i.e., 4 hours.

## Validation

It should be noted that it could take up to 24 hours for the changes to propagate to DNS servers all around the world thanks to the caching mechanism in DNS protocol.

### Flush DNS Entries

On PC

    ipconfig /flushdns

On Linux, depending upon flavors

    sudo /etc/init.d/dnsmasq restart

or

    sudo service dnsmasq restart

### Flush Caching BIND Server DNS Cache

Linux only

    sudo /etc/init.d/named restart

or 

    sudo rndc restart

### Validate DNS Entries

    dig myexample.com

or 

    dig myexample.com NS
    dig myexample.com MX

We can also get the authoritative answers by querying the name server on my host.

    dig @ns.myhost.com myexample.com
    dig @ns.myhost.com myexample.com MX

Once we verify those values from authoritative name servers, we can rest assured and wait for a couple of hours to allow DNS propagation.
