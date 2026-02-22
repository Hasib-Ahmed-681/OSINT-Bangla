# 🌐 ওয়েবসাইট OSINT (Website / Domain OSINT)

## ওয়েবসাইট থেকে কী তথ্য পাওয়া যায়?

```
ওয়েবসাইট/ডোমেইন থেকে:
├── মালিকানা তথ্য (WHOIS)
├── IP অ্যাড্রেস ও হোস্টিং
├── DNS রেকর্ড (A, MX, NS, TXT, CNAME)
├── সাবডোমেইন
├── SSL/TLS সার্টিফিকেট তথ্য
├── প্রযুক্তি স্ট্যাক (CMS, Framework)
├── ওয়েব সার্ভার তথ্য
├── ইমেইল অ্যাড্রেস
├── আর্কাইভ (পুরানো ভার্সন)
├── সম্পর্কিত ডোমেইন
└── নিরাপত্তা দুর্বলতা
```

---

## WHOIS Lookup

### WHOIS কী?
WHOIS হলো ডোমেইন রেজিস্ট্রেশনের তথ্য দেখার প্রোটোকল।

```bash
# কমান্ড লাইন
whois example.com

# গুরুত্বপূর্ণ ফিল্ড:
# Registrant Name - মালিকের নাম
# Registrant Organization - সংস্থা
# Registrant Email - ইমেইল
# Registrant Phone - ফোন
# Name Server - DNS সার্ভার
# Creation Date - তৈরির তারিখ
# Expiry Date - মেয়াদোত্তীর্ণ তারিখ
# Registrar - রেজিস্ট্রার
```

### WHOIS টুলস
```
অনলাইন:
- whois.domaintools.com
- who.is
- whois.icann.org
- lookup.icann.org
- whois.net

WHOIS History:
- whoisology.com - WHOIS ইতিহাস
- domaintools.com - ঐতিহাসিক WHOIS
- securitytrails.com - ডোমেইন ইতিহাস

Reverse WHOIS:
- viewdns.info/reversewhois - ইমেইল/নাম দিয়ে ডোমেইন খোজা
- reversewhois.io
- domainbigdata.com
```

```python
# whois_lookup.py
import whois
import json

def whois_lookup(domain):
    """WHOIS তথ্য সংগ্রহ"""
    try:
        w = whois.whois(domain)
        print(f"\n🌐 WHOIS তথ্য: {domain}\n")
        print(f"  ডোমেইন: {w.domain_name}")
        print(f"  রেজিস্ট্রার: {w.registrar}")
        print(f"  তৈরি: {w.creation_date}")
        print(f"  মেয়াদ: {w.expiration_date}")
        print(f"  আপডেট: {w.updated_date}")
        print(f"  নেম সার্ভার: {w.name_servers}")
        print(f"  স্ট্যাটাস: {w.status}")
        print(f"  মালিক: {w.registrant_name}")
        print(f"  সংস্থা: {w.org}")
        print(f"  ইমেইল: {w.emails}")
        print(f"  দেশ: {w.country}")
        return w
    except Exception as e:
        print(f"❌ ত্রুটি: {e}")
        return None

if __name__ == "__main__":
    domain = input("ডোমেইন দিন: ")
    whois_lookup(domain)
```

---

## DNS Enumeration

### DNS রেকর্ড প্রকারভেদ

| রেকর্ড | বর্ণনা | OSINT মূল্য |
|---------|--------|------------|
| **A** | IPv4 অ্যাড্রেস | সার্ভারের IP |
| **AAAA** | IPv6 অ্যাড্রেস | সার্ভারের IPv6 |
| **MX** | মেইল সার্ভার | ইমেইল পরিষেবাদাতা |
| **NS** | নেম সার্ভার | DNS হোস্টিং |
| **TXT** | টেক্সট রেকর্ড | SPF, ভেরিফিকেশন |
| **CNAME** | ক্যানোনিক্যাল নেম | আসল ডোমেইন |
| **SOA** | Start of Authority | DNS প্রশাসন তথ্য |
| **SRV** | সার্ভিস রেকর্ড | চলমান সার্ভিস |
| **PTR** | রিভার্স DNS | IP → ডোমেইন |

### DNS কমান্ড

```bash
# সব রেকর্ড
dig example.com ANY

# নির্দিষ্ট রেকর্ড
dig example.com A
dig example.com MX
dig example.com NS
dig example.com TXT
dig example.com CNAME
dig example.com AAAA
dig example.com SOA

# রিভার্স DNS
dig -x 203.0.113.50

# DNS ট্রেস
dig +trace example.com

# নির্দিষ্ট DNS সার্ভার ব্যবহার
dig @8.8.8.8 example.com

# nslookup বিকল্প
nslookup example.com
nslookup -type=mx example.com
nslookup -type=ns example.com

# host কমান্ড
host example.com
host -t mx example.com
host -t ns example.com
```

### DNS অনলাইন টুলস
```
- dnsdumpster.com - DNS রিকনেসান্স ও ভিজুয়ালাইজেশন
- securitytrails.com - DNS ইতিহাস ও সম্পূর্ণ তথ্য
- viewdns.info - DNS টুলস সংগ্রহ
- dnsrecon.com
- mxtoolbox.com - MX ও DNS চেক
- dnsviz.net - DNS ভিজুয়ালাইজেশন
```

---

## সাবডোমেইন Enumeration

### কেন সাবডোমেইন গুরুত্বপূর্ণ?
```
সাবডোমেইন থেকে পাওয়া যায়:
├── লুকানো সার্ভিস (admin.example.com)
├── ডেভ/স্টেজিং সার্ভার (dev.example.com)
├── API এন্ডপয়েন্ট (api.example.com)
├── মেইল সার্ভার (mail.example.com)
├── VPN/রিমোট অ্যাক্সেস (vpn.example.com)
└── পুরানো/ভুলে যাওয়া সাইট
```

### সাবডোমেইন খোঁজার টুলস

```bash
# ১. Subfinder
go install github.com/projectdiscovery/subfinder/v2/cmd/subfinder@latest
subfinder -d example.com
subfinder -d example.com -o subdomains.txt

# ২. Amass
go install github.com/owasp-amass/amass/v4/...@master
amass enum -d example.com
amass enum -passive -d example.com

# ৩. Sublist3r
pip install sublist3r
sublist3r -d example.com
sublist3r -d example.com -o subdomains.txt

# ৪. Assetfinder
go install github.com/tomnomnom/assetfinder@latest
assetfinder example.com

# ৫. crt.sh (সার্টিফিকেট ট্রান্সপারেন্সি)
curl "https://crt.sh/?q=%.example.com&output=json" | jq '.[].name_value'

# ৬. DNSRecon
pip install dnsrecon
dnsrecon -d example.com -t std
dnsrecon -d example.com -t brt  # ব্রুটফোর্স
```

### Certificate Transparency (CT) Log
```
CT লগ সাইট:
- crt.sh - সার্টিফিকেট সার্চ
- censys.io/certificates - সার্টিফিকেট ডেটাবেস
- transparencyreport.google.com/https/certificates

উদাহরণ:
https://crt.sh/?q=%.example.com
- example.com এর সব সাবডোমেইনের SSL সার্টিফিকেট দেখায়
```

---

## প্রযুক্তি স্ট্যাক শনাক্তকরণ

### Wappalyzer / BuiltWith

```
ওয়েবসাইটে কোন প্রযুক্তি ব্যবহৃত হচ্ছে:

শনাক্ত করা যায়:
├── CMS (WordPress, Joomla, Drupal)
├── ফ্রেমওয়ার্ক (React, Angular, Vue, Laravel, Django)
├── সার্ভার (Apache, Nginx, IIS)
├── প্রোগ্রামিং ভাষা (PHP, Python, Node.js)
├── ডেটাবেস
├── CDN (Cloudflare, AWS CloudFront)
├── অ্যানালিটিক্স (Google Analytics, Hotjar)
├── মার্কেটিং টুলস
├── পেমেন্ট গেটওয়ে
└── সিকিউরিটি সলিউশন

টুলস:
- Wappalyzer (ব্রাউজার এক্সটেনশন)
- builtwith.com
- w3techs.com
- whatruns.com (ব্রাউজার এক্সটেনশন)
- netcraft.com
```

```bash
# WhatWeb - কমান্ড লাইন টুল
whatweb example.com
whatweb -v example.com  # ভার্বোজ
whatweb -a 3 example.com  # অ্যাগ্রেসিভ

# httpx - HTTP প্রোব
httpx -u example.com -title -status-code -tech-detect
```

### HTTP হেডার বিশ্লেষণ
```bash
# cURL দিয়ে হেডার দেখা
curl -I https://example.com

# গুরুত্বপূর্ণ হেডার:
# Server: Apache/2.4.41 (সার্ভার সফটওয়্যার)
# X-Powered-By: PHP/7.4 (প্রোগ্রামিং ভাষা)
# X-Generator: WordPress 6.0 (CMS)
# X-Content-Type-Options: nosniff (সিকিউরিটি)
# Strict-Transport-Security: (HSTS)
# Content-Security-Policy: (CSP)
# Set-Cookie: (সেশন তথ্য)
```

---

## robots.txt ও sitemap.xml বিশ্লেষণ

```
# robots.txt - কোন পেজ ক্রল করা নিষিদ্ধ
https://example.com/robots.txt

# OSINT মূল্য:
# Disallow সেকশনে সেনসিটিভ ডিরেক্টরি থাকতে পারে
# যেমন: Disallow: /admin/
#        Disallow: /backup/
#        Disallow: /internal/

# sitemap.xml - সাইটের সব URL
https://example.com/sitemap.xml
https://example.com/sitemap_index.xml

# OSINT মূল্য:
# সব পাবলিক URL পাওয়া যায়
# লুকানো পেজ/ডিরেক্টরি খুঁজে পাওয়া যায়
```

---

## ওয়েবসাইট স্ক্রিনশট ও আর্কাইভ

```
স্ক্রিনশট টুলস:
- urlscan.io - URL স্ক্যান ও স্ক্রিনশট
- web.archive.org - Wayback Machine
- archive.ph - Archive.today
- screenshotmachine.com
- cachedview.nl

# URLScan API
curl -X POST "https://urlscan.io/api/v1/scan/" \
    -H "Content-Type: application/json" \
    -H "API-Key: YOUR_KEY" \
    -d '{"url": "https://example.com", "visibility": "public"}'
```

---

## সম্পূর্ণ ওয়েবসাইট রিকনেসান্স স্ক্রিপ্ট

```python
# website_osint.py
import socket
import ssl
import json
import subprocess
from datetime import datetime

class WebsiteOSINT:
    """ওয়েবসাইট OSINT অটোমেশন"""
    
    def __init__(self, domain):
        self.domain = domain.replace("https://", "").replace("http://", "").strip("/")
        self.results = {
            'domain': self.domain,
            'timestamp': datetime.now().isoformat(),
        }
    
    def get_ip(self):
        """IP অ্যাড্রেস"""
        try:
            ip = socket.gethostbyname(self.domain)
            self.results['ip'] = ip
            print(f"  IP: {ip}")
            return ip
        except Exception as e:
            print(f"  IP: ত্রুটি - {e}")
            return None
    
    def get_ssl_info(self):
        """SSL সার্টিফিকেট তথ্য"""
        try:
            context = ssl.create_default_context()
            with socket.create_connection((self.domain, 443), timeout=10) as sock:
                with context.wrap_socket(sock, server_hostname=self.domain) as ssock:
                    cert = ssock.getpeercert()
                    
                    ssl_info = {
                        'subject': dict(x[0] for x in cert['subject']),
                        'issuer': dict(x[0] for x in cert['issuer']),
                        'serial_number': cert.get('serialNumber'),
                        'not_before': cert.get('notBefore'),
                        'not_after': cert.get('notAfter'),
                        'san': [x[1] for x in cert.get('subjectAltName', [])],
                    }
                    
                    self.results['ssl'] = ssl_info
                    print(f"  SSL Issuer: {ssl_info['issuer'].get('organizationName')}")
                    print(f"  SSL Expiry: {ssl_info['not_after']}")
                    print(f"  SSL SAN: {ssl_info['san'][:5]}")
                    return ssl_info
        except Exception as e:
            print(f"  SSL: ত্রুটি - {e}")
            return None
    
    def get_dns_records(self):
        """DNS রেকর্ড"""
        import dns.resolver
        
        records = {}
        record_types = ['A', 'AAAA', 'MX', 'NS', 'TXT', 'CNAME', 'SOA']
        
        for rtype in record_types:
            try:
                answers = dns.resolver.resolve(self.domain, rtype)
                records[rtype] = [str(r) for r in answers]
                print(f"  {rtype}: {records[rtype][:3]}")
            except Exception:
                pass
        
        self.results['dns'] = records
        return records
    
    def get_http_headers(self):
        """HTTP হেডার"""
        import requests
        try:
            resp = requests.get(f"https://{self.domain}", timeout=10,
                              headers={'User-Agent': 'Mozilla/5.0'})
            headers = dict(resp.headers)
            
            interesting = ['Server', 'X-Powered-By', 'X-Generator',
                         'Content-Security-Policy', 'X-Frame-Options']
            
            for h in interesting:
                if h in headers:
                    print(f"  {h}: {headers[h][:100]}")
            
            self.results['headers'] = headers
            self.results['status_code'] = resp.status_code
            return headers
        except Exception as e:
            print(f"  Headers: ত্রুটি - {e}")
            return None
    
    def full_scan(self):
        """সম্পূর্ণ স্ক্যান"""
        print(f"\n{'='*60}")
        print(f"🌐 ওয়েবসাইট OSINT: {self.domain}")
        print(f"{'='*60}\n")
        
        print("📍 IP অ্যাড্রেস:")
        self.get_ip()
        
        print("\n🔒 SSL সার্টিফিকেট:")
        self.get_ssl_info()
        
        print("\n📋 DNS রেকর্ড:")
        self.get_dns_records()
        
        print("\n📡 HTTP হেডার:")
        self.get_http_headers()
        
        print(f"\n{'='*60}")
        
        # JSON সেভ
        filename = f"website_osint_{self.domain}_{datetime.now().strftime('%Y%m%d')}.json"
        with open(filename, 'w', encoding='utf-8') as f:
            json.dump(self.results, f, indent=2, default=str, ensure_ascii=False)
        print(f"📄 রিপোর্ট: {filename}")

# ব্যবহার
if __name__ == "__main__":
    domain = input("ডোমেইন দিন: ")
    osint = WebsiteOSINT(domain)
    osint.full_scan()
```

---

## প্র্যাকটিস ৮: ওয়েবসাইট OSINT

### সহজ (Easy) 🟢
```
১. ৩টি ওয়েবসাইটের WHOIS দেখুন (who.is)
২. robots.txt ও sitemap.xml চেক করুন
৩. Wappalyzer দিয়ে প্রযুক্তি স্ট্যাক দেখুন
৪. crt.sh এ সাবডোমেইন দেখুন
```

### মাঝারি (Medium) 🟡
```
১. একটি ডোমেইনের সম্পূর্ণ DNS enumeration করুন
২. Subfinder দিয়ে সাবডোমেইন খুঁজুন
৩. SecurityTrails-এ DNS ইতিহাস দেখুন
৪. website_osint.py স্ক্রিপ্ট চালান
```

### কঠিন (Hard) 🔴
```
১. সম্পূর্ণ ওয়েবসাইট রিকনেসান্স:
   - WHOIS (বর্তমান + ঐতিহাসিক)
   - DNS সব রেকর্ড
   - সাবডোমেইন enumeration (৩+ টুল)
   - প্রযুক্তি স্ট্যাক শনাক্ত
   - SSL সার্টিফিকেট বিশ্লেষণ
   - Wayback Machine চেক
   - ইমেইল সংগ্রহ
   - সম্পূর্ণ রিপোর্ট
   
২. website_osint.py উন্নত করুন:
   - WHOIS ইন্টিগ্রেশন
   - সাবডোমেইন brute force
   - প্রযুক্তি শনাক্তকরণ
   - PDF রিপোর্ট জেনারেশন
```

---

## পরবর্তী অধ্যায়
➡️ [08-IP-and-Network-OSINT - IP ও নেটওয়ার্ক OSINT](../08-IP-and-Network-OSINT/README.md)
