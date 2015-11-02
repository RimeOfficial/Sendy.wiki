# Hosted Zone
Domain Name | Type | Record Set Count | Comment | Hosted Zone ID
----------- | ---- | ---------------- | ------- | --------------
sendy.rime.co. | Public | 9 | |

# Record Set
## Load Balancer
Domain name to [[Load Balancer]]

Name | Type | Value
---- | ---- | -----
sendy.rime.co. | A | ALIAS dualstack.php-lb-1234567890.us-west-2.elb.amazonaws.com.

## Mail Exchange
Incoming mails

Name | Type | Value
---- | ---- | -----
sendy.rime.co. | MX | 0 smtp.secureserver.net. <br> 10 mailstore1.secureserver.net.

## SES - SPF
Name | Type | Value
---- | ---- | -----
sendy.rime.co. | TXT | "<Value>v=spf1 a mx include:amazonses.com ~all</Value>"

## SES - Domain verification (Auto)
**Reference:** https://us-west-2.console.aws.amazon.com/ses/home?region=us-west-2#verified-senders-domain:

Name | Type | Value
---- | ---- | -----
_amazonses.sendy.rime.co. | TXT | "11c8347375c790+60e154ce4a58e5117fWDOtZt+dM0="

## SES - DKIM (Auto)
Name | Type | Value
---- | ---- | -----
a29aefa73026274b8295396b37c45447._domainkey.sendy.rime.co. | CNAME | a29aefa73026274b8295396b37c45447.dkim.amazonses.com
bd4d421819d0ecbd730bb29a7eea25c0._domainkey.sendy.rime.co. | CNAME | bd4d421819d0ecbd730bb29a7eea25c0.dkim.amazonses.com
c69af968a9a59428b3dc1b67bdee1a1a._domainkey.sendy.rime.co. | CNAME | c69af968a9a59428b3dc1b67bdee1a1a.dkim.amazonses.com
