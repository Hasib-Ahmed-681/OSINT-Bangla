# 🔗 IP ও নেটওয়ার্ক OSINT (IP & Network OSINT)

## IP অ্যাড্রেস থেকে কী তথ্য পাওয়া যায়?

```
IP অ্যাড্রেস থেকে:
├── ভৌগোলিক অবস্থান (দেশ, শহর, অঞ্চল)
├── ISP / হোস্টিং প্রোভাইডার
├── ASN (Autonomous System Number)
├── সংস্থার নাম
├── রিভার্স DNS (হোস্টনেম)
├── চলমান সার্ভিস ও পোর্ট
├── সংশ্লিষ্ট ডোমেইন
├── ব্ল্যাকলিস্ট স্ট্যাটাস
├── নিরাপত্তা ইতিহাস (অ্যাবিউজ রিপোর্ট)
└── ঐতিহাসিক ডেটা
```

---

## IP জিওলোকেশন

### অনলাইন টুলস

| টুল | URL | বিবরণ |
|-----|-----|-------|
| **IPinfo.io** | ipinfo.io | সবচেয়ে নির্ভুল, API আছে |
| **MaxMind** | maxmind.com | GeoIP ডেটাবেস |
| **IP-API** | ip-api.com | ফ্রি API |
| **IPGeolocation** | ipgeolocation.io | বিস্তারিত জিওডেটা |
| **DB-IP** | db-ip.com | ফ্রি লুকআপ |
| **IPLocation** | iplocation.net | একাধিক ডেটাবেস তুলনা |

### API ব্যবহার

```bash
# IPinfo.io
curl https://ipinfo.io/203.0.113.50
curl https://ipinfo.io/203.0.113.50/json

# IP-API
curl http://ip-api.com/json/203.0.113.50

# নিজের IP
curl https://ipinfo.io/ip
curl https://api.ipify.org
curl https://ifconfig.me
```

```python
# ip_geolocation.py
import requests
import json

def geolocate_ip(ip):
    """IP জিওলোকেশন"""
    apis = [
        {
            'name': 'IPinfo',
            'url': f'https://ipinfo.io/{ip}/json',
        },
        {
            'name': 'IP-API',
            'url': f'http://ip-api.com/json/{ip}',
        },
    ]
    
    print(f"\n📍 IP জিওলোকেশন: {ip}\n")
    
    for api in apis:
        try:
            resp = requests.get(api['url'], timeout=10)
            data = resp.json()
            print(f"  [{api['name']}]")
            for key, value in data.items():
                print(f"    {key}: {value}")
            print()
        except Exception as e:
            print(f"  [{api['name']}] ত্রুটি: {e}")

if __name__ == "__main__":
    ip = input("IP অ্যাড্রেস দিন: ")
    geolocate_ip(ip)
```

---

## WHOIS (IP)

```bash
# IP WHOIS
whois 203.0.113.50

# আঞ্চলিক ইন্টারনেট রেজিস্ট্রি (RIR):
# ARIN (উত্তর আমেরিকা): whois.arin.net
# RIPE (ইউরোপ/মধ্যপ্রাচ্য): whois.ripe.net
# APNIC (এশিয়া প্রশান্ত): whois.apnic.net
# LACNIC (ল্যাটিন আমেরিকা): whois.lacnic.net
# AFRINIC (আফ্রিকা): whois.afrinic.net

# বাংলাদেশ APNIC-এর অধীনে
```

### ASN (Autonomous System Number)
```bash
# ASN খোঁজা
whois -h whois.radb.net "!gAS15169"  # Google-এর ASN

# ASN তথ্য
# bgp.he.net - BGP তথ্য ও ASN লুকআপ
# bgpview.io - ASN ও প্রিফিক্স তথ্য
# asrank.caida.org - ASN র‍্যাঙ্কিং

# বাংলাদেশের প্রধান ASN:
# AS17494 - Bangladesh Telecommunications Company Limited (BTCL)
# AS24122 - Bangladesh Data Communications Limited (BDCOM)
# AS23956 - Grameenphone Ltd
# AS58601 - Bangladesh Research and Education Network (BdREN)
```

---

## রিভার্স DNS ও রিভার্স IP

### রিভার্স DNS
```bash
# IP → হোস্টনেম
dig -x 203.0.113.50
nslookup 203.0.113.50
host 203.0.113.50
```

### রিভার্স IP Lookup
```
একই IP-তে হোস্ট করা সব ডোমেইন খোঁজা:

- viewdns.info/reverseip
- bing.com → ip:203.0.113.50
- securitytrails.com
- shodan.io
- hackertarget.com/reverse-ip-lookup
```

---

## পোর্ট স্ক্যানিং

### Nmap (Network Mapper)

```bash
# বেসিক স্ক্যান
nmap 203.0.113.50

# সার্ভিস ভার্সন শনাক্ত
nmap -sV 203.0.113.50

# OS শনাক্ত
nmap -O 203.0.113.50

# সব পোর্ট স্ক্যান
nmap -p- 203.0.113.50

# নির্দিষ্ট পোর্ট
nmap -p 22,80,443,3306,8080 203.0.113.50

# অ্যাগ্রেসিভ স্ক্যান
nmap -A 203.0.113.50

# স্টেলথ স্ক্যান (SYN)
nmap -sS 203.0.113.50

# UDP স্ক্যান
nmap -sU 203.0.113.50

# স্ক্রিপ্ট স্ক্যান
nmap --script vuln 203.0.113.50

# আউটপুট
nmap -oN output.txt 203.0.113.50   # Normal
nmap -oX output.xml 203.0.113.50   # XML
nmap -oG output.gnmap 203.0.113.50 # Grepable
```

### সাধারণ পোর্ট ও সার্ভিস

```
পোর্ট    সার্ভিস              OSINT মূল্য
────────────────────────────────────────────────
21       FTP                   ফাইল ট্রান্সফার, ভার্সন তথ্য
22       SSH                   রিমোট অ্যাক্সেস, ভার্সন
25       SMTP                  মেইল সার্ভার
53       DNS                   DNS সার্ভিস
80       HTTP                  ওয়েব সার্ভার
110      POP3                  মেইল
143      IMAP                  মেইল
443      HTTPS                 সিকিউর ওয়েব
445      SMB                   ফাইল শেয়ারিং
993      IMAPS                 সিকিউর মেইল
3306     MySQL                 ডেটাবেস
3389     RDP                   রিমোট ডেস্কটপ
5432     PostgreSQL            ডেটাবেস
8080     HTTP-Alt              অল্টারনেটিভ ওয়েব
8443     HTTPS-Alt             অল্টারনেটিভ সিকিউর ওয়েব
27017    MongoDB               ডেটাবেস
```

### অনলাইন পোর্ট স্ক্যানার

```
- shodan.io/host/[IP]
- censys.io/hosts/[IP]
- pentest-tools.com/network-vulnerability-scanning/tcp-port-scanner-online-nmap
```

---

## Traceroute ও নেটওয়ার্ক পাথ

```bash
# Traceroute
traceroute example.com    # Linux
tracert example.com       # Windows

# Visual Traceroute
# - whatismyipaddress.com/trace-route
# - gsuite.tools/traceroute
# - hackertarget.com/online-traceroute

# MTR (My Traceroute) - traceroute + ping
mtr example.com
mtr -r example.com  # রিপোর্ট মোড
```

---

## Shodan দিয়ে IP বিশ্লেষণ

```bash
# Shodan CLI
shodan host 203.0.113.50

# Shodan ওয়েব
# https://www.shodan.io/host/203.0.113.50

# ফলাফলে পাওয়া যায়:
# - ওপেন পোর্ট ও সার্ভিস
# - ব্যানার তথ্য
# - SSL সার্টিফিকেট
# - ভালনারেবিলিটি (CVE)
# - স্ক্রিনশট (HTTP/RDP)
# - ঐতিহাসিক ডেটা
```

---

## নেটওয়ার্ক OSINT টুলস

### Recon-ng

```bash
# ইনস্টল
pip install recon-ng

# শুরু
recon-ng

# ওয়ার্কস্পেস
workspaces create myproject

# মডিউল ইনস্টল
marketplace search
marketplace install recon/domains-hosts/hackertarget
marketplace install recon/hosts-hosts/resolve

# ডোমেইন যোগ
db insert domains
# example.com দিন

# মডিউল ব্যবহার
modules load recon/domains-hosts/hackertarget
run

# ফলাফল দেখুন
show hosts
show contacts
show credentials
```

### SpiderFoot

```bash
# ইনস্টল
pip install spiderfoot

# ওয়েব ইন্টারফেস
spiderfoot -l 127.0.0.1:5001
# http://127.0.0.1:5001 এ ব্রাউজ করুন

# নতুন স্ক্যান শুরু করুন
# টার্গেট: IP, ডোমেইন, ইমেইল, ফোন নম্বর ইত্যাদি

# ফিচার:
# - ২০০+ মডিউল
# - স্বয়ংক্রিয় ডেটা সংগ্রহ
# - ভিজুয়ালাইজেশন
# - রিপোর্ট জেনারেশন
```

---

## ব্ল্যাকলিস্ট চেক

```bash
# IP ব্ল্যাকলিস্ট চেক
# একটি IP কোন স্প্যাম/অ্যাবিউজ লিস্টে আছে কি না

# অনলাইন টুলস:
# - mxtoolbox.com/blacklists.aspx
# - whatismyipaddress.com/blacklist-check
# - multibl.org
# - dnsbl.info

# AbuseIPDB
# https://www.abuseipdb.com/check/[IP]
# IP-র বিরুদ্ধে অভিযোগ দেখা

# VirusTotal
# https://www.virustotal.com/gui/ip-address/[IP]
# IP এর নিরাপত্তা ইতিহাস
```

---

## প্র্যাকটিস ৯: IP ও নেটওয়ার্ক OSINT

### সহজ (Easy) 🟢
```
১. নিজের পাবলিক IP খুঁজুন:
   curl https://ipinfo.io/ip
২. IP জিওলোকেট করুন (ipinfo.io)
৩. ৩টি জনপ্রিয় ওয়েবসাইটের IP বের করুন
৪. whois দিয়ে IP তথ্য দেখুন
```

### মাঝারি (Medium) 🟡
```
১. Nmap দিয়ে scanme.nmap.org স্ক্যান করুন
   nmap -sV scanme.nmap.org
২. Shodan-এ একটি IP বিশ্লেষণ করুন
৩. BGP তথ্য দেখুন (bgp.he.net)
৪. Traceroute চালান ও পাথ বিশ্লেষণ করুন
৫. ip_geolocation.py স্ক্রিপ্ট চালান
```

### কঠিন (Hard) 🔴
```
১. সম্পূর্ণ নেটওয়ার্ক রিকনেসান্স:
   - IP → WHOIS → ASN → নেটওয়ার্ক ব্লক
   - পোর্ট স্ক্যান (Nmap)
   - সার্ভিস enumeration
   - ভালনারেবিলিটি অ্যাসেসমেন্ট
   - রিভার্স DNS ও রিভার্স IP
   - সম্পূর্ণ রিপোর্ট

২. Recon-ng দিয়ে একটি সম্পূর্ণ তদন্ত পরিচালনা করুন

৩. একটি Python স্ক্রিপ্ট তৈরি করুন:
   - IP → geolocation + WHOIS + ports + reverse DNS
   - মাল্টি-IP ব্যাচ স্ক্যান
   - JSON ও HTML রিপোর্ট
```

---

## পরবর্তী অধ্যায়
➡️ [09-Image-OSINT - ইমেজ/ছবি OSINT](../09-Image-OSINT/README.md)
