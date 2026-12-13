# DNS in Detail

**Path:** Pre Security (SEC0)
**Status:** Completed
**Date completed:** Dec 12, 2026

## 1. Objective
Understand how DNS turns domain names into IP addresses, the record types involved, and how to query them myself.

## 2. Tools used
- TryHackMe in-browser lab environment
- `nslookup`

## 3. Commands / steps taken
- Queried different DNS record types for `website.thm` with nslookup:
  - `nslookup --type=CNAME shop.website.thm` → canonical name = shops.myshopify.com (CNAME points one domain to another).
  - `nslookup --type=TXT shop.website.thm` → NXDOMAIN (no TXT record there), then `nslookup --type=TXT website.thm` → text = "THM{7012BBA60997F35A9516C2E16D2944FF}" — the flag was hidden in the TXT record.
  - `nslookup --type=MX website.thm` → mail exchanger = 30 alt4.aspmx.l.google.com (MX shows where email for the domain goes).
  - `nslookup --type=A website.thm` → Address: 10.10.10.10 (A record maps the domain to its IPv4 address).

## 4. Key takeaway
DNS is more than name-to-IP. Each record type answers a different question: A for the address, CNAME for aliases, MX for mail servers, TXT for arbitrary text (which is exactly why it's used for verification — and why flags hide there). Querying the wrong type or subdomain gives NXDOMAIN, so knowing which record to ask for matters.

## Screenshots
![nslookup CNAME and TXT](images/dns-01-nslookup.png)
![nslookup MX and A](images/dns-02-mx-a.png)
