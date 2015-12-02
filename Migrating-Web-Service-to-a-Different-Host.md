# Migrating Web Service to a Different Host

Recently I had to migrate a client's web service to another host on AWS. Our goal was to move only `wwww` while keeping everything else, including `mail`, intact.  For illustration purpose, let's use `myexample.com` as the domain name, `1.2.3.4` as the current/old IP address, and `6.7.8.9` for the new host.

## Before Migration

This is the relevant part of the zone file before migration.

### CNAME (Canonical Name)

    www  --> myexample.com
    mail --> myexample.com

### A Records

    @ --> 1.2.3.4

## After Migration

The following changes had to be made.

### CNAME (Canonical Name)

Removed `mail` from CNAME, keeping `www` only, pointing to naked domain name `myexample.com`.

    www  --> myexample.com

### A Records

    @    --> 6.7.8.9
    www  --> 6.7.8.9
    mail --> 1.2.3.4
