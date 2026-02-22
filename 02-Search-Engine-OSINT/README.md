# 🔎 সার্চ ইঞ্জিন OSINT (Search Engine OSINT)

## Google Dorking / Google Hacking

Google Dorking হলো Google-এর অ্যাডভান্সড সার্চ অপারেটর ব্যবহার করে নির্দিষ্ট তথ্য খুঁজে বের করার কৌশল।

### মৌলিক Google অপারেটর

| অপারেটর | বর্ণনা | উদাহরণ |
|---------|---------|--------|
| `site:` | নির্দিষ্ট সাইটে সার্চ | `site:gov.bd` |
| `filetype:` | নির্দিষ্ট ফাইল টাইপ | `filetype:pdf বাজেট` |
| `intitle:` | পেজ টাইটেলে সার্চ | `intitle:"index of"` |
| `inurl:` | URL-এ সার্চ | `inurl:admin` |
| `intext:` | পেজের বডিতে সার্চ | `intext:"password"` |
| `cache:` | ক্যাশড ভার্সন দেখা | `cache:example.com` |
| `link:` | লিঙ্কযুক্ত পেজ | `link:example.com` |
| `related:` | সম্পর্কিত সাইট | `related:bbc.com` |
| `"..."` | সঠিক শব্দগুচ্ছ | `"exact phrase"` |
| `-` | বাদ দেওয়া | `python -snake` |
| `*` | ওয়াইল্ডকার্ড | `"best * for hacking"` |
| `OR` | অথবা | `hacking OR pentesting` |
| `AND` | এবং | `OSINT AND Bangladesh` |
| `AROUND(X)` | কাছাকাছি শব্দ | `OSINT AROUND(3) Bangladesh` |
| `before:` | নির্দিষ্ট তারিখের আগে | `before:2024-01-01` |
| `after:` | নির্দিষ্ট তারিখের পরে | `after:2023-01-01` |

---

### Google Dorking উদাহরণ (বিষয়ভিত্তিক)

#### 🔓 নিরাপত্তা দুর্বলতা খোঁজা
```
# এক্সপোজড ডিরেক্টরি লিস্টিং
intitle:"index of" "parent directory"

# কনফিগারেশন ফাইল
filetype:env "DB_PASSWORD"
filetype:yml "password:"
filetype:conf "password ="

# ব্যাকআপ ফাইল
filetype:sql "INSERT INTO" "password"
filetype:bak inurl:"backup"
filetype:old inurl:"config"

# লগ ফাইল
filetype:log "password"
filetype:log inurl:"access.log"

# এরর মেসেজ
intext:"Warning: mysql_connect()" 
intext:"ORA-" site:example.com
intext:"error in your SQL syntax"

# অ্যাডমিন প্যানেল
inurl:"/admin/login"
inurl:"/wp-admin"
intitle:"admin panel" inurl:login

# ওপেন ক্যামেরা
intitle:"webcamXP 5" 
inurl:"/view/index.shtml"
intitle:"Live View / - AXIS"
```

#### 📧 ইমেইল খোঁজা
```
# নির্দিষ্ট ডোমেইনের ইমেইল
site:example.com "@example.com"
"@example.com" filetype:xls OR filetype:xlsx OR filetype:csv

# ইমেইল লিস্ট
filetype:xls "email" "phone"
filetype:csv "@gmail.com"
```

#### 📄 ডকুমেন্ট খোঁজা
```
# পিডিএফ ডকুমেন্ট
site:gov.bd filetype:pdf "গোপনীয়"
filetype:pdf "confidential" site:example.com

# এক্সেল স্প্রেডশীট
filetype:xlsx "salary" OR "বেতন"
filetype:csv "employee" "phone"

# পাওয়ারপয়েন্ট
filetype:pptx "internal" "company"

# ওয়ার্ড ডকুমেন্ট
filetype:docx "draft" "not for distribution"
```

#### 🌐 নির্দিষ্ট দেশ/অঞ্চল সার্চ
```
# বাংলাদেশ সরকারি সাইট
site:gov.bd
site:edu.bd
site:mil.bd

# নির্দিষ্ট TLD
site:.bd filetype:pdf
site:.in inurl:admin
```

---

## Google Alerts ব্যবহার

### কনফিগারেশন
```
১. https://www.google.com/alerts এ যান
২. সার্চ কোয়েরি দিন (Dork ব্যবহার করতে পারেন)
৩. ফ্রিকোয়েন্সি সেট করুন
৪. ইমেইল বা RSS ফিড নির্বাচন করুন

উদাহরণ Alert:
- "আপনার কোম্পানির নাম" -site:yourcompany.com
- "আপনার নাম" -site:facebook.com -site:linkedin.com
- site:pastebin.com "yourcompany.com"
```

---

## অন্যান্য সার্চ ইঞ্জিন

### Bing
```
# Bing-এর বিশেষ অপারেটর
site:example.com
filetype:pdf
instreamset:(url title):keyword
ip:192.168.1.1  # নির্দিষ্ট IP-র সাইট খোঁজা (Bing এক্সক্লুসিভ)
feed:keyword     # RSS ফিড খোঁজা
contains:keyword # লিঙ্ক সহ পেজ খোঁজা

# Bing-এ ইউনিক ফিচার
- ip: অপারেটর (Google-এ নেই)
- Visual Search (ইমেজ সার্চ উন্নত)
```

### Yandex
```
# রাশিয়ান সার্চ ইঞ্জিন - ইমেজ সার্চে খুব শক্তিশালী
site:example.com
mime:pdf
title:keyword
inurl:keyword
host:example.com
date:20240101..20240601  # তারিখ রেঞ্জ

# Yandex Images - মুখ চিনতে খুব ভালো
# https://yandex.com/images/
```

### Baidu (বাইডু)
```
# চীনা সার্চ ইঞ্জিন
site:example.com
filetype:pdf
intitle:keyword
inurl:keyword

# চীন সম্পর্কিত OSINT-এ অপরিহার্য
```

### DuckDuckGo
```
# প্রাইভেসি-ফোকাসড সার্চ ইঞ্জিন
site:example.com
filetype:pdf
intitle:keyword
!bang shortcuts ব্যবহার করুন:
  !g → Google
  !gi → Google Images
  !yt → YouTube
  !w → Wikipedia
  !gh → GitHub
  !maps → Google Maps
```

### Brave Search
```
# প্রাইভেসি-ফোকাসড, নিজস্ব ইনডেক্স
site:example.com
filetype:pdf
# Google-এর মতো অপারেটর সাপোর্ট করে
```

---

## Shodan - IoT সার্চ ইঞ্জিন

### Shodan কী?
Shodan ইন্টারনেটে সংযুক্ত সব ডিভাইস সার্চ করে - সার্ভার, ওয়েবক্যাম, রাউটার, IoT ডিভাইস ইত্যাদি।

### Shodan ফিল্টার

```
# বেসিক ফিল্টার
hostname:example.com
port:22
city:"Dhaka"
country:"BD"
org:"Bangladesh"
os:"Windows"
product:"Apache"
version:"2.4.49"

# কম্বাইন ফিল্টার
apache country:"BD" city:"Dhaka"
"default password" country:"BD"
port:3306 country:"BD"  # MySQL সার্ভার
port:27017 country:"BD" # MongoDB সার্ভার

# ওয়েবক্যাম
webcam country:"BD"
"Server: yawcam" "Mime-Type: text/html"

# SCADA/ICS সিস্টেম
"Siemens" port:102
"scada" country:"BD"

# ভালনারেবল সার্ভিস
vuln:CVE-2021-44228  # Log4j
"X-Jenkins" "Set-Cookie: JSESSIONID"
http.title:"Dashboard" http.component:"grafana"
```

### Shodan CLI ব্যবহার
```bash
# ইনস্টল
pip install shodan

# API কী সেটআপ
shodan init YOUR_API_KEY

# সার্চ
shodan search "apache" --fields ip_str,port,org

# হোস্ট তথ্য
shodan host 8.8.8.8

# ডাউনলোড
shodan download results "apache country:BD"
shodan parse results.json.gz --fields ip_str,port
```

---

## Censys

### Censys সার্চ
```
# ওয়েব ইন্টারফেস: search.censys.io
# সার্টিফিকেট সার্চ, হোস্ট সার্চ

# বেসিক সার্চ
services.http.response.html_title:"admin"
location.country_code:"BD"
services.port:22
services.software.product:"nginx"

# সার্টিফিকেট সার্চ
parsed.subject.common_name:example.com
parsed.issuer.organization:"Let's Encrypt"
```

---

## Google Hacking Database (GHDB)

### exploit-db.com/google-hacking-database
```
উদ্দেশ্য অনুসারে ক্যাটাগরি:
├── Footholds - প্রবেশ পথ
├── Files Containing Usernames - ইউজারনেম ফাইল
├── Sensitive Directories - সেনসিটিভ ডিরেক্টরি
├── Web Server Detection - সার্ভার শনাক্ত
├── Vulnerable Files - দুর্বল ফাইল
├── Vulnerable Servers - দুর্বল সার্ভার
├── Error Messages - এরর মেসেজ
├── Files Containing Juicy Info - গুরুত্বপূর্ণ তথ্য
├── Files Containing Passwords - পাসওয়ার্ড ফাইল
├── Sensitive Online Shopping Info - শপিং তথ্য
├── Network or Vulnerability Data - নেটওয়ার্ক তথ্য
├── Pages Containing Login Portals - লগইন পোর্টাল
├── Various Online Devices - অনলাইন ডিভাইস
└── Advisories and Vulnerabilities - পরামর্শ ও দুর্বলতা
```

---

## Wayback Machine (Web Archive)

### web.archive.org
```
ব্যবহার:
১. ওয়েবসাইটের পুরানো ভার্সন দেখা
২. মুছে ফেলা কন্টেন্ট খোঁজা
৩. ওয়েবসাইটের পরিবর্তন ট্র্যাক করা
৪. WHOIS রেকর্ডের পুরানো তথ্য

URL: https://web.archive.org/web/*/example.com

# API ব্যবহার
curl "https://archive.org/wayback/available?url=example.com"

# CDX API - বিস্তারিত সার্চ
https://web.archive.org/cdx/search/cdx?url=example.com&output=json&limit=10

# Python দিয়ে Wayback Machine ব্যবহার
pip install waybackpy
```

```python
# wayback_search.py
import waybackpy

url = "https://example.com"
user_agent = "Mozilla/5.0"

# সবচেয়ে পুরানো স্ন্যাপশট
wayback = waybackpy.Url(url, user_agent)
oldest = wayback.oldest()
print(f"সবচেয়ে পুরানো: {oldest.archive_url}")

# সবচেয়ে নতুন স্ন্যাপশট
newest = wayback.newest()
print(f"সবচেয়ে নতুন: {newest.archive_url}")
```

---

## ক্যাশড পেজ খোঁজার অন্যান্য উপায়

```
১. Google Cache:
   cache:example.com
   বা Google সার্চ রেজাল্টে ▼ ক্লিক → Cached

২. Bing Cache:
   সার্চ রেজাল্টে ▼ → Cached page

৩. Archive.today (archive.ph):
   https://archive.ph/example.com

৪. CachedView:
   https://cachedview.nl/

৫. Webpage Archive:
   https://archive.org/web/
```

---

## প্র্যাকটিস ৩: সার্চ ইঞ্জিন OSINT

### সহজ (Easy) 🟢
```
১. Google-এ নিচের Dork গুলো চালান:
   - site:gov.bd filetype:pdf
   - intitle:"index of" music
   - "powered by WordPress" site:.bd

২. Bing-এ একই সার্চ করে Google-এর সাথে তুলনা করুন

৩. DuckDuckGo-র !bang ফিচার ব্যবহার করুন:
   - !gi cat → Google Image search for cat
   - !yt Bangladesh → YouTube search for Bangladesh
```

### মাঝারি (Medium) 🟡
```
১. একটি পরিচিত ওয়েবসাইটে Google Dorking করুন:
   - site:target.com filetype:pdf
   - site:target.com inurl:admin
   - site:target.com intitle:"index of"
   - site:target.com ext:sql | ext:db | ext:log

২. Shodan-এ বাংলাদেশের ওপেন সার্ভিস খুঁজুন:
   - country:"BD" port:80
   - country:"BD" "default password"

৩. Wayback Machine-এ একটি ওয়েবসাইটের ৫ বছর আগের ভার্সন দেখুন

৪. Google Alerts সেটআপ করুন নিজের নাম ও কোম্পানির জন্য
```

### কঠিন (Hard) 🔴
```
১. একটি সম্পূর্ণ রিকনেসান্স চালান:
   a. টার্গেট ডোমেইন নির্বাচন করুন (অনুমতি সহ)
   b. সব সার্চ ইঞ্জিনে Dorking করুন
   c. Shodan ও Censys-এ সার্চ করুন
   d. Wayback Machine-এ ইতিহাস দেখুন
   e. সব ফলাফল ডকুমেন্ট করুন

২. একটি কাস্টম Python স্ক্রিপ্ট লিখুন যা:
   a. একটি ডোমেইনের সাবডোমেইন খোঁজে
   b. Wayback Machine API ব্যবহার করে
   c. ফলাফল CSV-তে সেভ করে

৩. GHDB থেকে ২০টি ভিন্ন ডর্ক ব্যবহার করুন এবং
   ফলাফল বিশ্লেষণ করে রিপোর্ট তৈরি করুন

৪. নিচের স্ক্রিপ্ট কাস্টমাইজ করুন:
```

```python
# advanced_dorking.py
import requests
import time
import csv
from datetime import datetime

class GoogleDorker:
    """
    Google Dorking স্বয়ংক্রিয় করার জন্য ক্লাস
    সতর্কতা: Google-র TOS অনুযায়ী ব্যবহার করুন
    """
    
    def __init__(self, domain):
        self.domain = domain
        self.results = []
        self.dorks = [
            f'site:{domain} filetype:pdf',
            f'site:{domain} filetype:doc OR filetype:docx',
            f'site:{domain} filetype:xls OR filetype:xlsx',
            f'site:{domain} filetype:sql',
            f'site:{domain} filetype:log',
            f'site:{domain} filetype:env',
            f'site:{domain} inurl:admin',
            f'site:{domain} inurl:login',
            f'site:{domain} inurl:config',
            f'site:{domain} intitle:"index of"',
            f'site:{domain} intext:"error"',
            f'site:{domain} intext:"password"',
            f'"{domain}" filetype:csv',
            f'"{domain}" ext:bak',
        ]
    
    def generate_dork_urls(self):
        """প্রতিটি ডর্কের জন্য Google সার্চ URL তৈরি"""
        urls = []
        for dork in self.dorks:
            search_url = f"https://www.google.com/search?q={dork}"
            urls.append({
                'dork': dork,
                'url': search_url
            })
        return urls
    
    def save_to_csv(self, filename=None):
        """ফলাফল CSV-তে সেভ করুন"""
        if not filename:
            filename = f"dorks_{self.domain}_{datetime.now().strftime('%Y%m%d')}.csv"
        
        urls = self.generate_dork_urls()
        with open(filename, 'w', newline='', encoding='utf-8') as f:
            writer = csv.DictWriter(f, fieldnames=['dork', 'url'])
            writer.writeheader()
            writer.writerows(urls)
        
        print(f"✅ {len(urls)} ডর্ক সেভ হয়েছে: {filename}")
        return filename

# ব্যবহার
if __name__ == "__main__":
    domain = input("ডোমেইন দিন: ")
    dorker = GoogleDorker(domain)
    
    print(f"\n🔍 {domain} এর জন্য Google Dorks:\n")
    urls = dorker.generate_dork_urls()
    
    for item in urls:
        print(f"   Dork: {item['dork']}")
        print(f"   URL:  {item['url']}\n")
    
    dorker.save_to_csv()
```

---

## পরবর্তী অধ্যায়
➡️ [03-Social-Media-OSINT - সোশ্যাল মিডিয়া OSINT](../03-Social-Media-OSINT/README.md)
