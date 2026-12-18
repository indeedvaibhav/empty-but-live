# PF-04 — DNS walkthrough

## What happens when someone opens my site

DNS is the internet’s address book. People use a name such as `indeedvaibhav.github.io`, while computers need a network address to reach the service that hosts the site. DNS helps translate the name into the information the browser needs.

When someone types my website address, the browser first checks whether it already has a recent answer saved. If it does not, it asks a DNS resolver, usually provided by the person’s internet provider or a public DNS service. The resolver looks up the domain by asking the relevant nameservers. Those nameservers are authoritative for that domain and return the DNS record that was configured for it.

A DNS record is an instruction associated with a name. For example, an A record points a name to an IPv4 address. A CNAME record says that one hostname is an alias for another hostname. If a custom domain were connected to a hosting provider, a CNAME could point a subdomain such as `www.example.com` to the hostname supplied by that provider. The provider can then use that mapping to route the request to the right site. A CNAME points to another name, not directly to a numeric IP address, and DNS rules restrict where CNAME records can be used at a domain’s root.

After the resolver gets the answer, it returns it to the browser and may cache it for the record’s time to live. The browser then contacts the resulting host over HTTPS. The host responds with the website files, and the browser displays the page. If a DNS change was made recently, cached answers can mean that different people see the old or new route for a while.

For my current portfolio, the hosting provider’s free URL avoids the need to buy or configure a custom domain. If I connect a custom domain later, I will use the exact DNS records requested by the host and wait for the records to propagate before checking the HTTPS site.

---

**Personalization check before submitting:** Read this and make sure you can explain resolver, nameserver, record, CNAME, caching, and HTTPS in your own words. Add or correct the hosting-provider details to match the URL you actually submit.
