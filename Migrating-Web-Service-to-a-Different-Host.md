# Migrating Web Service to a Different Host

Recently I had to migrate a client's web service to another host on AWS. Our goal was to move `wwww` only while keeping everything else, including `mail`, intact. We want to leave domain name service at the current service provider as well. For illustration purpose, I'll use `myexample.com` as the domain name, `1.2.3.4` as the current/old IP address, and `6.7.8.9` for the new host on AWS.

## Before Migration

This is the relevant part of the zone file before migration.

### CNAME (Canonical Name) Records

    www  --> myexample.com
    mail --> myexample.com

### A Records

    @ --> 1.2.3.4

### MX Records

    @ 10 --> mx.spamexperts.com
    @ 20 --> fallbackmx.spamexperts.com
    @ 30 --> lastmx.spamexperts.com

The values above (10, 20, and 30) are the priorities of mail exchangers and lower ones are preferred over higher ones. 

## After Migration

The following changes had to be made.

### CNAME (Canonical Name) Records

Removed `mail` from CNAME, keeping `www` only, pointing to naked domain name `myexample.com`.

    www  --> myexample.com

### A Records

    @    --> 6.7.8.9
    www  --> 6.7.8.9
    mail --> 1.2.3.4

### MX Records

It is important to NOT change any MX record values if we don't want to switch mail service.
