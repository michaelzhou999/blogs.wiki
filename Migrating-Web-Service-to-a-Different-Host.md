# Migrating Web Service to a Different Host

Recently I had to migrate a client's web service to another host on AWS. Our goal was to move only `wwww` while keeping everything else, including `mail`, intact.  For illustration purpose, let's use `myexample.com` as the domain name, `1.2.3.4` as the current/old IP address, and `6.7.8.9` for the new host.

## Before Migration

