# 📚 OSINT মৌলিক ধারণা (Fundamentals)

## OSINT সাইকেল (Intelligence Cycle)

OSINT প্রক্রিয়া একটি চক্রাকার পদ্ধতি অনুসরণ করে:

```
┌─────────────────────────────────────────┐
│           OSINT Intelligence Cycle       │
│                                         │
│   ১. পরিকল্পনা (Planning)               │
│          ↓                              │
│   ২. সংগ্রহ (Collection)                │
│          ↓                              │
│   ৩. প্রক্রিয়াকরণ (Processing)          │
│          ↓                              │
│   ৪. বিশ্লেষণ (Analysis)                │
│          ↓                              │
│   ৫. প্রচার (Dissemination)             │
│          ↓                              │
│   ৬. প্রতিক্রিয়া (Feedback)             │
│          ↓                              │
│   (আবার ১ থেকে শুরু)                    │
└─────────────────────────────────────────┘
```

### ১. পরিকল্পনা (Planning & Direction)
- **উদ্দেশ্য নির্ধারণ**: কী জানতে চাই?
- **সুযোগ নির্ধারণ**: কতটুকু গভীরে যেতে হবে?
- **সময়সীমা**: কতক্ষণ ব্যয় করব?
- **সম্পদ**: কোন টুল ও পদ্ধতি ব্যবহার করব?

### ২. সংগ্রহ (Collection)
- বিভিন্ন উৎস থেকে কাঁচা তথ্য সংগ্রহ
- স্বয়ংক্রিয় ও ম্যানুয়াল পদ্ধতি ব্যবহার
- সব তথ্য নথিভুক্ত করা

### ৩. প্রক্রিয়াকরণ (Processing)
- অপ্রাসঙ্গিক তথ্য বাদ দেওয়া
- তথ্য সাজানো ও শ্রেণীবদ্ধ করা
- ডুপ্লিকেট বাদ দেওয়া

### ৪. বিশ্লেষণ (Analysis)
- তথ্যের মধ্যে সম্পর্ক খোঁজা
- প্যাটার্ন চিহ্নিত করা
- সিদ্ধান্তে পৌঁছানো

### ৫. প্রচার (Dissemination)
- রিপোর্ট তৈরি
- ফলাফল উপস্থাপন
- উপযুক্ত ব্যক্তিদের কাছে পৌঁছে দেওয়া

---

## OSINT ফ্রেমওয়ার্ক

### ১. OSINT Framework (osintframework.com)
```
OSINT Framework
├── Username
├── Email Address
├── Domain Name
├── IP Address
├── Social Networks
├── Instant Messaging
├── People Search Engines
├── Dating
├── Telephone Numbers
├── Public Records
├── Business Records
├── Transportation
├── Geolocation Tools / Maps
├── Search Engines
├── Forums / Blogs / IRC
├── Archives
├── Language Translation
├── Metadata
├── Mobile Emulation
├── Terrorism
├── Dark Web
├── Digital Currency
├── Classifieds
├── Encoding / Decoding
├── Tools
├── Malicious File Analysis
├── Exploits & Advisories
├── Threat Intelligence
├── OpSec
├── Documentation / Reporting
└── Training
```

### ২. Intel Techniques (inteltechniques.com)
- Michael Bazzell এর তৈরি OSINT ওয়ার্কফ্লো
- প্রতিটি তথ্য প্রকারের জন্য আলাদা ওয়ার্কফ্লো চার্ট

---

## ডিজিটাল ফুটপ্রিন্ট বুঝুন

### অ্যাক্টিভ ডিজিটাল ফুটপ্রিন্ট
ব্যবহারকারী সচেতনভাবে যা রেখে যায়:
- সোশ্যাল মিডিয়া পোস্ট
- ফোরামে কমেন্ট
- ইমেইল
- ব্লগ পোস্ট
- অনলাইন রিভিউ

### প্যাসিভ ডিজিটাল ফুটপ্রিন্ট
অজান্তে যে তথ্য রেখে যায়:
- IP অ্যাড্রেস লগ
- কুকিজ ডেটা
- ব্রাউজিং হিস্ট্রি
- মেটাডেটা (ছবি, ডকুমেন্ট)
- DNS কোয়েরি

---

## OSINT নোটটেকিং ও ডকুমেন্টেশন

### কেন ডকুমেন্টেশন গুরুত্বপূর্ণ?
1. তথ্যের উৎস ট্র্যাক করা
2. আবার খুঁজে পাওয়া সহজ
3. আইনি প্রমাণ হিসেবে ব্যবহার
4. বিশ্লেষণে সাহায্য করে

### ডকুমেন্টেশন টুলস

| টুল | ব্যবহার | বিনামূল্যে? |
|-----|---------|------------|
| **Hunchly** | ওয়েব পেজ স্বয়ংক্রিয় সংরক্ষণ | না |
| **Maltego** | ডেটা ভিজুয়ালাইজেশন | ফ্রি ভার্সন আছে |
| **CherryTree** | হায়ারার্কিক্যাল নোটটেকিং | হ্যাঁ |
| **Obsidian** | মার্কডাউন নোটটেকিং | হ্যাঁ |
| **Notion** | সামগ্রিক ডকুমেন্টেশন | ফ্রি টিয়ার আছে |
| **KeepNote** | নোটস অর্গানাইজার | হ্যাঁ |
| **OneNote** | মাইক্রোসফট নোটটেকিং | হ্যাঁ |

### নোটটেকিং টেমপ্লেট

```markdown
# OSINT তদন্ত রিপোর্ট

## তদন্তের তথ্য
- **তারিখ**: [তারিখ]
- **তদন্তকারী**: [নাম]
- **বিষয়**: [টার্গেট/বিষয়]
- **উদ্দেশ্য**: [কী খুঁজছেন]

## টার্গেট তথ্য
- **নাম**: 
- **ইউজারনেম**: 
- **ইমেইল**: 
- **ফোন**: 
- **অবস্থান**: 

## সংগৃহীত তথ্য
### উৎস ১: [উৎসের নাম]
- URL: 
- তারিখ ও সময়: 
- স্ক্রিনশট: 
- তথ্য: 

### উৎস ২: [উৎসের নাম]
- URL: 
- তারিখ ও সময়: 
- স্ক্রিনশট: 
- তথ্য: 

## বিশ্লেষণ
[তথ্যের মধ্যে সম্পর্ক ও প্যাটার্ন]

## সিদ্ধান্ত
[চূড়ান্ত ফলাফল]

## সুপারিশ
[পরবর্তী পদক্ষেপ]
```

---

## সক রিসার্চ পরিবেশ তৈরি (Sock Puppet / Research Environment)

### OSINT গবেষণার জন্য নিরাপদ পরিবেশ

#### ১. VPN ব্যবহার
```
কেন VPN দরকার?
├── আপনার আসল IP লুকাতে
├── ভৌগোলিক অবস্থান মাস্ক করতে
└── টার্গেট থেকে নিজেকে আলাদা রাখতে

প্রস্তাবিত VPN:
├── Mullvad VPN
├── ProtonVPN (ফ্রি)
├── NordVPN
└── ExpressVPN
```

#### ২. ভার্চুয়াল মেশিন (VM) সেটআপ
```bash
# VirtualBox ইনস্টল করুন (https://www.virtualbox.org/)
# TraceLabs OSINT VM ডাউনলোড করুন
# অথবা নিজে Ubuntu/Kali Linux VM তৈরি করুন

# Kali Linux OSINT টুলস ইনস্টল
sudo apt update
sudo apt install recon-ng maltego spiderfoot theharvester
```

#### ৩. ব্রাউজার কনফিগারেশন
```
Firefox OSINT প্রোফাইল:
├── uBlock Origin (অ্যাড ব্লকার)
├── Privacy Badger (ট্র্যাকার ব্লকার)
├── User-Agent Switcher
├── Wayback Machine এক্সটেনশন
├── Exif Viewer
├── FoxyProxy (প্রক্সি ম্যানেজমেন্ট)
└── SingleFile (পেজ সংরক্ষণ)
```

#### ৪. সক পাপেট অ্যাকাউন্ট তৈরি
```
সক পাপেট = ভুয়া পরিচয়ের গবেষণা অ্যাকাউন্ট

সক পাপেট তৈরির নিয়ম:
├── আসল তথ্য কখনও ব্যবহার করবেন না
├── আলাদা ইমেইল ব্যবহার করুন (ProtonMail)
├── আলাদা ফোন নম্বর (ভার্চুয়াল)
├── AI দিয়ে তৈরি প্রোফাইল ছবি ব্যবহার করুন
│   └── thispersondoesnotexist.com
├── বিশ্বাসযোগ্য কিন্তু ভুয়া ব্যাকস্টোরি
├── VPN/Tor ব্যবহার করুন
└── আসল অ্যাকাউন্ট থেকে সম্পূর্ণ আলাদা রাখুন
```

---

## মৌলিক OSINT টুলস পরিচিতি

### কমান্ড লাইন টুলস

```bash
# 1. cURL - HTTP রিকোয়েস্ট পাঠানো
curl -I https://example.com
# ওয়েবসাইটের হেডার দেখতে

# 2. dig - DNS তথ্য
dig example.com
dig example.com MX
dig example.com NS

# 3. whois - ডোমেইন রেজিস্ট্রেশন তথ্য
whois example.com

# 4. nslookup - DNS লুকআপ
nslookup example.com

# 5. traceroute - নেটওয়ার্ক পাথ ট্রেস
traceroute example.com

# 6. ping - হোস্ট অ্যাক্টিভ কি না চেক
ping example.com
```

### ওয়েব-ভিত্তিক টুলস

| টুল | URL | কাজ |
|-----|-----|-----|
| Shodan | shodan.io | ইন্টারনেট-সংযুক্ত ডিভাইস সার্চ |
| Censys | search.censys.io | সার্ভার ও ডিভাইস সার্চ |
| VirusTotal | virustotal.com | ম্যালওয়্যার বিশ্লেষণ |
| URLScan | urlscan.io | URL বিশ্লেষণ |
| SecurityTrails | securitytrails.com | DNS ও ডোমেইন ইতিহাস |
| Hunter.io | hunter.io | ইমেইল খোঁজা |
| Wayback Machine | web.archive.org | ওয়েবসাইট আর্কাইভ |

---

## প্র্যাকটিস ২: OSINT ল্যাব সেটআপ

### সহজ (Easy) 🟢
```
১. Firefox বা Brave Browser ইনস্টল করুন
২. uBlock Origin এক্সটেনশন ইনস্টল করুন
৩. একটি ProtonMail অ্যাকাউন্ট তৈরি করুন
৪. ওপরের ওয়েব-ভিত্তিক টুলগুলোতে অ্যাকাউন্ট খুলুন
```

### মাঝারি (Medium) 🟡
```
১. VirtualBox ইনস্টল করুন
২. Ubuntu বা Kali Linux VM তৈরি করুন
৩. VM-তে Firefox OSINT প্রোফাইল সেটআপ করুন
৪. ProtonVPN (ফ্রি) সেটআপ করুন
৫. recon-ng ইনস্টল ও বেসিক ব্যবহার শিখুন
```

### কঠিন (Hard) 🔴
```
১. Trace Labs OSINT VM ডাউনলোড ও সেটআপ করুন
২. একটি সম্পূর্ণ সক পাপেট পরিচয় তৈরি করুন
   - ভুয়া নাম, ইমেইল, ফোন নম্বর
   - AI প্রোফাইল ছবি
   - সোশ্যাল মিডিয়া অ্যাকাউন্ট
৩. Maltego CE ইনস্টল করুন ও একটি টার্গেট ডোমেইনের গ্রাফ তৈরি করুন
৪. SpiderFoot ইনস্টল করুন ও একটি স্ক্যান চালান
৫. একটি সম্পূর্ণ OSINT রিপোর্ট টেমপ্লেট তৈরি করুন
```

---

## পরবর্তী অধ্যায়
➡️ [02-Search-Engine-OSINT - সার্চ ইঞ্জিন OSINT](../02-Search-Engine-OSINT/README.md)
