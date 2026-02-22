# 🛠️ OSINT টুলস সংগ্রহ (OSINT Tools Collection)

## সম্পূর্ণ OSINT টুলকিট

### কমান্ড লাইন টুলস (CLI)

#### রিকনেসান্স ফ্রেমওয়ার্ক

| টুল | ইনস্টল | বিবরণ |
|-----|--------|-------|
| **Recon-ng** | `pip install recon-ng` | ওয়েব রিকনেসান্স ফ্রেমওয়ার্ক |
| **SpiderFoot** | `pip install spiderfoot` | স্বয়ংক্রিয় OSINT সংগ্রহ |
| **Maltego CE** | maltego.com | ডেটা ভিজুয়ালাইজেশন |
| **theHarvester** | `pip install theHarvester` | ইমেইল ও ডোমেইন রিকন |
| **OSINT Framework** | osintframework.com | ওয়েব-ভিত্তিক টুল ডিরেক্টরি |

#### ইউজারনেম ও সোশ্যাল মিডিয়া

| টুল | ইনস্টল | বিবরণ |
|-----|--------|-------|
| **Sherlock** | `pip install sherlock-project` | ৪০০+ সাইটে ইউজারনেম সার্চ |
| **Maigret** | `pip install maigret` | ২৫০০+ সাইটে সার্চ |
| **Holehe** | `pip install holehe` | ইমেইল দিয়ে অ্যাকাউন্ট চেক |
| **Blackbird** | GitHub | ইউজারনেম OSINT |
| **Twint** | `pip install twint` | Twitter OSINT |
| **Instaloader** | `pip install instaloader` | Instagram ডেটা |
| **WhatsMyName** | GitHub | ইউজারনেম চেক |

#### ডোমেইন ও নেটওয়ার্ক

| টুল | ইনস্টল | বিবরণ |
|-----|--------|-------|
| **Subfinder** | Go install | সাবডোমেইন আবিষ্কার |
| **Amass** | Go install | DNS enumeration |
| **Sublist3r** | `pip install sublist3r` | সাবডোমেইন enumeration |
| **Nmap** | nmap.org | পোর্ট স্ক্যানিং |
| **Masscan** | GitHub | দ্রুত পোর্ট স্ক্যানার |
| **DNSRecon** | `pip install dnsrecon` | DNS রিকনেসান্স |
| **WhatWeb** | GitHub | ওয়েব প্রযুক্তি শনাক্ত |

#### ফোন ও ইমেইল

| টুল | ইনস্টল | বিবরণ |
|-----|--------|-------|
| **PhoneInfoga** | Go install | ফোন নম্বর OSINT |
| **CrossLinked** | `pip install crosslinked` | LinkedIn ইমেইল সংগ্রহ |

#### ইমেজ ও মেটাডেটা

| টুল | ইনস্টল | বিবরণ |
|-----|--------|-------|
| **ExifTool** | exiftool.org | ছবির মেটাডেটা |
| **Metagoofil** | `pip install metagoofil` | ডকুমেন্ট মেটাডেটা |

---

### ওয়েব-ভিত্তিক টুলস

#### সার্চ ও ইন্টেলিজেন্স

| টুল | URL | বিবরণ |
|-----|-----|-------|
| **Shodan** | shodan.io | IoT সার্চ ইঞ্জিন |
| **Censys** | search.censys.io | সার্ভার ও সার্টিফিকেট সার্চ |
| **IntelligenceX** | intelx.io | ডেটা লিক ও ডার্ক ওয়েব সার্চ |
| **VirusTotal** | virustotal.com | ম্যালওয়্যার ও URL বিশ্লেষণ |
| **URLScan** | urlscan.io | URL স্ক্যান ও বিশ্লেষণ |
| **SecurityTrails** | securitytrails.com | DNS ও ডোমেইন ইতিহাস |
| **Hunter.io** | hunter.io | ইমেইল খোঁজা |
| **Have I Been Pwned** | haveibeenpwned.com | ব্রিচ চেক |

#### ইমেজ ও জিওলোকেশন

| টুল | URL | বিবরণ |
|-----|-----|-------|
| **Google Images** | images.google.com | রিভার্স ইমেজ সার্চ |
| **Yandex Images** | yandex.com/images | মুখ চিনতে সেরা |
| **TinEye** | tineye.com | ইমেজ মিলিয়ে দেখা |
| **FotoForensics** | fotoforensics.com | ছবি ফরেনসিক্স |
| **SunCalc** | suncalc.org | সূর্যের অবস্থান |
| **Google Earth** | earth.google.com | 3D ম্যাপ |

#### ডোমেইন ও DNS

| টুল | URL | বিবরণ |
|-----|-----|-------|
| **WHOIS** | who.is | ডোমেইন WHOIS |
| **ViewDNS** | viewdns.info | DNS টুলস সংগ্রহ |
| **DNSDumpster** | dnsdumpster.com | DNS রিকন |
| **crt.sh** | crt.sh | সার্টিফিকেট ট্রান্সপারেন্সি |
| **BuiltWith** | builtwith.com | প্রযুক্তি শনাক্ত |

---

### ব্রাউজার এক্সটেনশন

```
Firefox/Chrome:
├── Wappalyzer - ওয়েব প্রযুক্তি শনাক্ত
├── Shodan - পেজের IP/হোস্টিং তথ্য
├── User-Agent Switcher - ব্রাউজার ফিঙ্গারপ্রিন্ট পরিবর্তন
├── FoxyProxy - প্রক্সি ব্যবস্থাপনা
├── EXIF Viewer - ছবির মেটাডেটা
├── Wayback Machine - আর্কাইভ চেক
├── SingleFile - পেজ সংরক্ষণ
├── Privacy Badger - ট্র্যাকার ব্লক
├── uBlock Origin - অ্যাড ব্লক
└── DownThemAll - ব্যাচ ডাউনলোড
```

---

### OSINT VM (Virtual Machine)

#### Trace Labs OSINT VM
```
ডাউনলোড: tracelabs.org/initiatives/osint-vm
- Kali Linux ভিত্তিক
- প্রি-ইনস্টলড OSINT টুলস
- OSINT CTF-এর জন্য তৈরি
```

#### Buscador OSINT VM
```
- Michael Bazzell এর তৈরি
- Ubuntu ভিত্তিক
- OSINT-ফোকাসড টুলস
```

#### নিজে তৈরি করুন (Kali/Ubuntu)
```bash
# বেসিক OSINT টুলস ইনস্টল স্ক্রিপ্ট
#!/bin/bash

echo "🔧 OSINT টুলস ইনস্টল করা হচ্ছে..."

# আপডেট
sudo apt update && sudo apt upgrade -y

# Python ও pip
sudo apt install python3 python3-pip -y

# Git
sudo apt install git -y

# বেসিক টুলস
sudo apt install curl wget whois dnsutils nmap traceroute -y

# Python OSINT টুলস
pip3 install sherlock-project
pip3 install maigret
pip3 install holehe
pip3 install theHarvester
pip3 install phoneinfoga
pip3 install instaloader
pip3 install recon-ng
pip3 install spiderfoot
pip3 install shodan
pip3 install python-whois
pip3 install dnspython
pip3 install Pillow
pip3 install requests
pip3 install phonenumbers
pip3 install waybackpy

# ExifTool
sudo apt install libimage-exiftool-perl -y

# Go টুলস (Go ইনস্টল করতে হবে)
# go install github.com/projectdiscovery/subfinder/v2/cmd/subfinder@latest
# go install github.com/owasp-amass/amass/v4/...@master

echo "✅ ইনস্টলেশন সম্পূর্ণ!"
```

---

## টুল ক্যাটেগরি অনুযায়ী দ্রুত রেফারেন্স

```
🔍 সার্চ ইঞ্জিন OSINT:
   Google Dorking, Shodan, Censys, Wayback Machine

👤 ইউজারনেম:
   Sherlock, Maigret, WhatsMyName, Namechk

📧 ইমেইল:
   Hunter.io, theHarvester, Holehe, HIBP

📞 ফোন:
   PhoneInfoga, Truecaller, NumVerify

🌐 ডোমেইন/ওয়েবসাইট:
   WHOIS, Subfinder, Amass, DNSDumpster, crt.sh

🔗 IP/নেটওয়ার্ক:
   Nmap, Shodan, IPinfo, BGP.he.net

🖼️ ইমেজ:
   Google Images, Yandex, TinEye, ExifTool, FotoForensics

📍 জিওলোকেশন:
   Google Earth, SunCalc, FlightRadar24, MarineTraffic

📱 সোশ্যাল মিডিয়া:
   Twint, Instaloader, Social Searcher

🏢 ব্যবসা:
   OpenCorporates, Crunchbase, SEC EDGAR

🕸️ ডার্ক ওয়েব:
   Tor Browser, Ahmia, OnionScan

📊 ফ্রেমওয়ার্ক:
   Recon-ng, SpiderFoot, Maltego
```

---

## পরবর্তী অধ্যায়
➡️ [15-Advanced-Techniques - অ্যাডভান্সড টেকনিক](../15-Advanced-Techniques/README.md)
