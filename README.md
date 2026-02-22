# 🔍 OSINT সম্পূর্ণ গাইড - বিগিনার থেকে অ্যাডভান্সড (বাংলা)

## Open Source Intelligence - শূন্য থেকে শুরু করে অ্যাডভান্সড লেভেল পর্যন্ত

### প্র্যাকটিক্যাল উদাহরণ সহ সম্পূর্ণ বাংলা ডকুমেন্টেশন

---

## 📚 বিষয়সূচি (Table of Contents)

| # | অধ্যায় | বিষয় | স্তর |
|---|---------|-------|------|
| 00 | [পরিচিতি](00-Introduction/README.md) | OSINT কী, ইতিহাস, প্রকারভেদ, আইনগত দিক | 🟢 বিগিনার |
| 01 | [মৌলিক ধারণা](01-Fundamentals/README.md) | OSINT সাইকেল, ফ্রেমওয়ার্ক, ল্যাব সেটআপ, নোটটেকিং | 🟢 বিগিনার |
| 02 | [সার্চ ইঞ্জিন OSINT](02-Search-Engine-OSINT/README.md) | Google Dorking, Shodan, Censys, Wayback Machine | 🟢-🟡 |
| 03 | [সোশ্যাল মিডিয়া OSINT](03-Social-Media-OSINT/README.md) | Facebook, Twitter, LinkedIn, Instagram, Telegram | 🟡 মিডিয়াম |
| 04 | [ইমেইল OSINT](04-Email-OSINT/README.md) | ইমেইল খোঁজা, ভেরিফিকেশন, হেডার বিশ্লেষণ, ব্রিচ চেক | 🟡 মিডিয়াম |
| 05 | [ফোন নম্বর OSINT](05-Phone-Number-OSINT/README.md) | ফোন ট্র্যাকিং, Truecaller, PhoneInfoga, WhatsApp OSINT | 🟡 মিডিয়াম |
| 06 | [ইউজারনেম OSINT](06-Username-OSINT/README.md) | Sherlock, Maigret, ইউজারনেম Enumeration | 🟡 মিডিয়াম |
| 07 | [ওয়েবসাইট OSINT](07-Website-OSINT/README.md) | WHOIS, DNS, সাবডোমেইন, প্রযুক্তি শনাক্ত | 🟡-🔴 |
| 08 | [IP ও নেটওয়ার্ক OSINT](08-IP-and-Network-OSINT/README.md) | IP জিওলোকেশন, Nmap, ASN, BGP | 🟡-🔴 |
| 09 | [ইমেজ OSINT](09-Image-OSINT/README.md) | রিভার্স ইমেজ সার্চ, EXIF, ফরেনসিক্স | 🟡 মিডিয়াম |
| 10 | [জিওলোকেশন OSINT](10-Geolocation-OSINT/README.md) | ভিজুয়াল ক্লু, স্যাটেলাইট ইমেজ, ফ্লাইট/শিপ ট্র্যাকিং | 🟡-🔴 |
| 11 | [ডার্ক ওয়েব OSINT](11-Dark-Web-OSINT/README.md) | Tor, ডার্ক ওয়েব সার্চ, ক্রিপ্টো ট্র্যাকিং | 🔴 অ্যাডভান্সড |
| 12 | [ব্যক্তি অনুসন্ধান](12-People-Search-OSINT/README.md) | পিপল সার্চ, সম্পর্ক ম্যাপিং, প্রোফাইলিং | 🟡-🔴 |
| 13 | [ব্যবসা OSINT](13-Business-OSINT/README.md) | কোম্পানি তদন্ত, আর্থিক বিশ্লেষণ, কর্মী সংগ্রহ | 🔴 অ্যাডভান্সড |
| 14 | [OSINT টুলস সংগ্রহ](14-OSINT-Tools-Collection/README.md) | সম্পূর্ণ টুল তালিকা, VM সেটআপ, দ্রুত রেফারেন্স | সব স্তর |
| 15 | [অ্যাডভান্সড টেকনিক](15-Advanced-Techniques/README.md) | অটোমেশন, API, স্ক্র্যাপিং, ভিজুয়ালাইজেশন | 🔴 অ্যাডভান্সড |
| 16 | [OPSEC](16-OPSEC/README.md) | অপারেশনাল সিকিউরিটি, গোপনীয়তা, সক পাপেট | সব স্তর |
| 17 | [কেস স্টাডি](17-Case-Studies/README.md) | বিখ্যাত তদন্ত, প্র্যাকটিক্যাল চ্যালেঞ্জ, CTF, রিসোর্স | সব স্তর |

---

## 🗺️ লার্নিং পাথ

### বিগিনার পাথ (সপ্তাহ ১-৪)
```
সপ্তাহ ১: 00-Introduction → 01-Fundamentals
সপ্তাহ ২: 02-Search-Engine-OSINT → 06-Username-OSINT
সপ্তাহ ৩: 03-Social-Media-OSINT → 04-Email-OSINT
সপ্তাহ ৪: 05-Phone-Number-OSINT → 09-Image-OSINT
```

### ইন্টারমিডিয়েট পাথ (সপ্তাহ ৫-৮)
```
সপ্তাহ ৫: 07-Website-OSINT → 08-IP-and-Network-OSINT
সপ্তাহ ৬: 10-Geolocation-OSINT → 12-People-Search-OSINT
সপ্তাহ ৭: 13-Business-OSINT → 14-OSINT-Tools-Collection
সপ্তাহ ৮: 16-OPSEC → প্র্যাকটিস ও CTF
```

### অ্যাডভান্সড পাথ (সপ্তাহ ৯-১২)
```
সপ্তাহ ৯: 11-Dark-Web-OSINT
সপ্তাহ ১০: 15-Advanced-Techniques (অটোমেশন)
সপ্তাহ ১১: 17-Case-Studies (কেস স্টাডি অনুশীলন)
সপ্তাহ ১২: নিজের OSINT প্রজেক্ট তৈরি
```

---

## ⚡ দ্রুত শুরু করুন

### প্রয়োজনীয়তা
- কম্পিউটার (Windows/Mac/Linux)
- ইন্টারনেট সংযোগ
- Firefox বা Brave Browser
- Python 3.x (স্ক্রিপ্টের জন্য)

### প্রথম ৫ মিনিটে
```
১. Google-এ নিজের নাম সার্চ করুন
২. haveibeenpwned.com এ ইমেইল চেক করুন
৩. namechk.com এ ইউজারনেম চেক করুন
```

---

## ⚠️ গুরুত্বপূর্ণ সতর্কতা

> **এই গাইড শুধুমাত্র শিক্ষামূলক উদ্দেশ্যে।** OSINT শুধুমাত্র বৈধ ও নৈতিক উদ্দেশ্যে ব্যবহার করুন। অন্যের গোপনীয়তা লঙ্ঘন, হ্যাকিং, স্টকিং বা হয়রানি কঠোরভাবে নিষিদ্ধ। বাংলাদেশের ডিজিটাল সিকিউরিটি আইন ২০১৮ ও অন্যান্য প্রযোজ্য আইন মেনে চলুন।

---

## 📊 প্রতিটি অধ্যায়ে কী পাবেন

- **তত্ত্ব ও ধারণা** - বিষয়ের ব্যাখ্যা (বাংলায়)
- **টুলস তালিকা** - ফ্রি ও পেইড টুলসমূহ
- **কমান্ড ও কোড** - ব্যবহারযোগ্য কমান্ড ও Python স্ক্রিপ্ট
- **প্র্যাকটিস** - তিন স্তরের অনুশীলন:
  - 🟢 **সহজ (Easy)** - বেসিক অনুশীলন
  - 🟡 **মাঝারি (Medium)** - টুল ব্যবহার ও বিশ্লেষণ
  - 🔴 **কঠিন (Hard)** - স্বয়ংক্রিয়করণ ও গভীর তদন্ত

---

**তৈরি**: OSINT সম্পূর্ণ গাইড (বাংলা)
**সর্বশেষ আপডেট**: ফেব্রুয়ারি ২০২৬
