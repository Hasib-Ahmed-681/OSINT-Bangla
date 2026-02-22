# 🏢 ব্যবসা/কোম্পানি OSINT (Business OSINT)

## কোম্পানি সম্পর্কে কী তথ্য পাওয়া যায়?

```
ব্যবসায়িক OSINT:
├── কোম্পানি প্রোফাইল (নাম, ঠিকানা, রেজিস্ট্রেশন)
├── মালিকানা (পরিচালক, শেয়ারহোল্ডার)
├── আর্থিক তথ্য (রাজস্ব, ট্যাক্স, ব্যালান্স শীট)
├── কর্মী তথ্য (LinkedIn, ওয়েবসাইট)
├── প্রযুক্তি অবকাঠামো (ডোমেইন, IP, সার্ভার)
├── সাপ্লাই চেইন ও অংশীদার
├── আইনি তথ্য (মামলা, লাইসেন্স)
├── ব্র্যান্ড ও সুনাম
├── প্রতিযোগী বিশ্লেষণ
└── থ্রেট ইন্টেলিজেন্স
```

---

## কোম্পানি রেজিস্ট্রেশন তথ্য

### বাংলাদেশ

```
RJSC (Registrar of Joint Stock Companies and Firms):
URL: https://roc.gov.bd

- কোম্পানি নাম সার্চ
- রেজিস্ট্রেশন নম্বর
- পরিচালকদের নাম
- শেয়ার ক্যাপিটাল
- নিবন্ধিত ঠিকানা

অন্যান্য:
- NBR (National Board of Revenue): nbr.gov.bd
- Bangladesh Bank: bb.org.bd
- BSEC: sec.gov.bd (সিকিউরিটিজ)
- DSE: dsebd.org (স্টক মার্কেট)
```

### আন্তর্জাতিক কোম্পানি সার্চ

| দেশ/অঞ্চল | সাইট | বিবরণ |
|-----------|------|-------|
| **গ্লোবাল** | opencorporates.com | বৃহত্তম কোম্পানি ডেটাবেস |
| **গ্লোবাল** | crunchbase.com | স্টার্টআপ ও ইনভেস্টমেন্ট |
| **UK** | find-and-update.company-information.service.gov.uk | Companies House |
| **US** | sec.gov/edgar | SEC ফাইলিং |
| **EU** | e-justice.europa.eu | ইউরোপীয় বিজনেস রেজিস্টার |
| **ভারত** | mca.gov.in | MCA কোম্পানি সার্চ |

### OpenCorporates
```
URL: https://opencorporates.com

- ২০০+ মিলিয়ন কোম্পানি রেকর্ড
- বিশ্বব্যাপী সার্চ
- পরিচালক ও অফিসার তথ্য
- সম্পর্কিত কোম্পানি খোঁজা
- API আছে

সার্চ:
opencorporates.com/companies?q=company+name
opencorporates.com/companies?q=company+name&jurisdiction_code=bd
```

---

## কর্মী তথ্য সংগ্রহ

### LinkedIn দিয়ে
```
# কোম্পানির কর্মী তালিকা
site:linkedin.com/in "works at" "Company Name"
site:linkedin.com "Company Name" "Bangladesh"

# নির্দিষ্ট পদে
site:linkedin.com/in "CEO" "Company Name"
site:linkedin.com/in "CTO" "Company Name"
site:linkedin.com/in "IT" "Company Name"

# ইমেইল প্যাটার্ন আবিষ্কার
# Hunter.io → ডোমেইন দিন → ইমেইল প্যাটার্ন পান
```

### কোম্পানি ওয়েবসাইট থেকে
```
- About Us / Team পেজ
- Contact পেজ
- Blog / News পেজ
- PDF ডকুমেন্ট (মেটাডেটা)
- robots.txt / sitemap.xml
```

---

## আর্থিক তথ্য

```
পাবলিক কোম্পানি:
├── DSE (dsebd.org) - ঢাকা স্টক এক্সচেঞ্জ
├── CSE (cse.com.bd) - চট্টগ্রাম স্টক এক্সচেঞ্জ
├── বার্ষিক প্রতিবেদন (Annual Report)
└── ত্রৈমাসিক আর্থিক বিবরণী

আন্তর্জাতিক:
├── SEC EDGAR (sec.gov/edgar) - US কোম্পানি
├── Bloomberg (bloomberg.com)
├── Reuters (reuters.com)
├── Yahoo Finance (finance.yahoo.com)
└── Google Finance (google.com/finance)

# Google Dork
"company name" "annual report" filetype:pdf
"company name" "financial statement" filetype:pdf
site:company.com filetype:pdf "balance sheet"
```

---

## প্রযুক্তি অবকাঠামো বিশ্লেষণ

```
কোম্পানির ডিজিটাল ফুটপ্রিন্ট:

১. ডোমেইন ও সাবডোমেইন:
   - WHOIS
   - DNS enumeration
   - সাবডোমেইন আবিষ্কার

২. ইমেইল ও মেইল সার্ভার:
   - MX রেকর্ড
   - SPF/DKIM/DMARC
   - ইমেইল সিকিউরিটি চেক

৩. ওয়েব প্রযুক্তি:
   - Wappalyzer
   - BuiltWith
   - HTTP হেডার

৪. ক্লাউড সার্ভিস:
   - AWS, Azure, GCP বাকেট খোঁজা
   - S3 বাকেট: s3.amazonaws.com/[company]
   - Azure: [company].blob.core.windows.net

৫. কোড রিপোজিটরি:
   - GitHub: github.com/[company]
   - GitLab: gitlab.com/[company]
   - সিক্রেট/কী লিক চেক
```

```bash
# GitHub সিক্রেট খোঁজা
# gitrob, truffleHog ইত্যাদি টুল ব্যবহার করুন
pip install truffleHog
trufflehog github --org=company_name

# Google Dork
site:github.com "company" password OR secret OR api_key
site:github.com "company.com" "BEGIN RSA PRIVATE KEY"
```

---

## ব্র্যান্ড ও সুনাম মনিটরিং

```
টুলস:
├── Google Alerts - গুগল অ্যালার্ট
├── Talkwalker Alerts - বিকল্প অ্যালার্ট
├── Social Mention - সোশ্যাল মিডিয়া মেনশন
├── Brand24 - ব্র্যান্ড মনিটরিং
├── Mention - মিডিয়া মনিটরিং
└── ReviewTrackers - রিভিউ মনিটরিং

Google Dork:
"company name" (review OR complaint OR "সমস্যা" OR "অভিযোগ")
"company name" -site:company.com
"company name" site:reddit.com
"company name" site:glassdoor.com
```

---

## প্র্যাকটিস ১৪: ব্যবসা OSINT

### সহজ (Easy) 🟢
```
১. OpenCorporates-এ ৩টি কোম্পানি সার্চ করুন
২. একটি কোম্পানির ওয়েবসাইট সম্পূর্ণ দেখুন
৩. LinkedIn-এ একটি কোম্পানির কর্মী তালিকা দেখুন
৪. Google Alerts সেটআপ করুন একটি কোম্পানির জন্য
```

### মাঝারি (Medium) 🟡
```
১. একটি কোম্পানির সম্পূর্ণ ডিজিটাল ফুটপ্রিন্ট:
   - ডোমেইন → WHOIS, DNS, সাবডোমেইন
   - কর্মী → LinkedIn, ইমেইল
   - প্রযুক্তি → Wappalyzer, BuiltWith
   - GitHub রিপোজিটরি চেক
   
২. DSE/CSE-তে একটি পাবলিক কোম্পানির আর্থিক তথ্য বিশ্লেষণ
```

### কঠিন (Hard) 🔴
```
১. সম্পূর্ণ কোম্পানি OSINT তদন্ত:
   a. কোম্পানি রেজিস্ট্রেশন ও আইনি তথ্য
   b. পরিচালক ও শেয়ারহোল্ডার বিশ্লেষণ
   c. কর্মী তালিকা ও ইমেইল সংগ্রহ
   d. প্রযুক্তি অবকাঠামো ম্যাপিং
   e. আর্থিক বিশ্লেষণ
   f. সাপ্লাই চেইন বিশ্লেষণ
   g. প্রতিযোগী তুলনা
   h. থ্রেট মূল্যায়ন
   i. সম্পূর্ণ রিপোর্ট

২. Attack Surface Mapping:
   - সাবডোমেইন
   - ওপেন পোর্ট ও সার্ভিস
   - ক্লাউড অ্যাসেট
   - লিকড ক্রেডেনশিয়াল
   - GitHub সিক্রেট
```

---

## পরবর্তী অধ্যায়
➡️ [14-OSINT-Tools-Collection - OSINT টুলস সংগ্রহ](../14-OSINT-Tools-Collection/README.md)
