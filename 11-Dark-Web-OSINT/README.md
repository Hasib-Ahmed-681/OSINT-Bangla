# 🕸️ ডার্ক ওয়েব OSINT (Dark Web OSINT)

## ইন্টারনেটের স্তর

```
🌐 Surface Web (সারফেস ওয়েব) - ~5%
├── Google দিয়ে সার্চযোগ্য
├── সাধারণ ওয়েবসাইট
└── উদাহরণ: facebook.com, google.com

📦 Deep Web (ডিপ ওয়েব) - ~90%
├── সার্চ ইঞ্জিনে ইনডেক্সড নয়
├── পাসওয়ার্ড-সুরক্ষিত কন্টেন্ট
├── ডেটাবেস, ইমেইল, ব্যাংকিং
└── উদাহরণ: ইমেইল ইনবক্স, অনলাইন ব্যাংকিং

🕳️ Dark Web (ডার্ক ওয়েব) - ~5%
├── বিশেষ সফটওয়্যার (Tor) প্রয়োজন
├── .onion ডোমেইন
├── বেনামী (Anonymous) যোগাযোগ
└── বৈধ ও অবৈধ উভয় কার্যকলাপ
```

---

## Tor Browser সেটআপ

```
⚠️ সতর্কতা:
- ডার্ক ওয়েব ব্রাউজ করা বাংলাদেশে অবৈধ নয়
- কিন্তু অবৈধ কার্যকলাপে অংশ নেওয়া শাস্তিযোগ্য
- শুধুমাত্র গবেষণা/শিক্ষামূলক উদ্দেশ্যে ব্যবহার করুন
- কিছু ডাউনলোড বা কেনা করবেন না

সেটআপ:
১. https://www.torproject.org থেকে Tor Browser ডাউনলোড
২. ইনস্টল করুন
৩. নিরাপত্তা সেটিংস:
   - Settings → Privacy & Security → Security Level: Safest
   - JavaScript বন্ধ রাখুন
৪. VPN + Tor ব্যবহার করুন (ঐচ্ছিক কিন্ত প্রস্তাবিত)

নিরাপত্তা নিয়ম:
├── কখনও ব্যক্তিগত তথ্য দেবেন না
├── কিছু ডাউনলোড করবেন না
├── Tor Browser ম্যাক্সিমাইজ করবেন না
├── JavaScript বন্ধ রাখুন
├── Flash/Java/ActiveX অক্ষম রাখুন
└── VM-এ ব্যবহার করুন (সুপারিশকৃত)
```

---

## ডার্ক ওয়েব সার্চ ইঞ্জিন

### .onion সার্চ ইঞ্জিন

| নাম | বিবরণ |
|-----|-------|
| **Ahmia** | ahmia.fi (ক্লিয়ারনেটেও আছে) |
| **Torch** | জনপ্রিয় .onion সার্চ ইঞ্জিন |
| **DuckDuckGo** | .onion ভার্সন আছে |
| **Haystak** | বড় ইনডেক্স |
| **Not Evil** | Google-এর ডার্ক ওয়েব ভার্সন |

### ক্লিয়ারনেট থেকে ডার্ক ওয়েব সার্চ

```
# Ahmia (ক্লিয়ারনেট)
https://ahmia.fi
- Tor ছাড়াই .onion সাইট সার্চ করা যায়

# IntelligenceX
https://intelx.io
- ডার্ক ওয়েব কন্টেন্ট সার্চ (পেইড)

# Onion.live
https://onion.live
- .onion সাইটের লিস্ট ও স্ট্যাটাস

# DarkSearch
https://darksearch.io
- ডার্ক ওয়েব সার্চ API
```

---

## ডার্ক ওয়েব মনিটরিং

### লিক ও ব্রিচ ডেটা

```
ক্লিয়ারনেট টুলস (Tor প্রয়োজন নেই):
├── haveibeenpwned.com - ইমেইল ব্রিচ চেক
├── dehashed.com - ব্রিচ ডেটাবেস সার্চ
├── intelx.io - লিক ও ব্রিচ ডেটা
├── leakcheck.io - লিক চেক
├── snusbase.com - ব্রিচ ডেটাবেস
└── breachdirectory.org - ব্রিচ তথ্য

পেস্ট সাইট মনিটরিং:
├── pastebin.com - পেস্ট সার্চ
├── ghostbin.com
├── dpaste.org
└── pastecode.io

# Google Dork দিয়ে পেস্ট সাইট সার্চ
site:pastebin.com "keyword"
site:pastebin.com "@example.com"
site:pastebin.com "password" "example.com"
```

### Telegram ডার্ক ওয়েব চ্যানেল
```
⚠️ শুধু পর্যবেক্ষণের জন্য, কোনো অবৈধ কার্যকলাপে
অংশগ্রহণ করবেন না

Telegram-এ অনেক ডেটা লিক ও থ্রেট ইন্টেলিজেন্স
চ্যানেল আছে যা মনিটর করা যায়
```

---

## ডার্ক ওয়েব OSINT টুলস

### OnionScan
```bash
# .onion সাইট স্ক্যান
go install github.com/s-rah/onionscan@latest
onionscan --verbose [onion_address]

# চেক করে:
# - সার্ভার তথ্য
# - Apache mod_status লিক
# - SSH ফিঙ্গারপ্রিন্ট
# - PGP কী
# - Bitcoin অ্যাড্রেস
# - ক্লিয়ারনেট লিক
```

### DarkDump
```bash
# ইনস্টল
pip install darkdump

# সার্চ
darkdump -q "keyword"
darkdump -q "example.com"
```

---

## ক্রিপ্টোকারেন্সি OSINT

### Bitcoin ট্র্যাকিং
```
Bitcoin Explorer:
├── blockchain.com/explorer
├── blockchair.com
├── btc.com
└── oxt.me (বিশ্লেষণ)

Ethereum Explorer:
├── etherscan.io
├── ethplorer.io
└── blockscout.com

মাল্টি-চেইন:
├── chainalysis.com (পেইড)
├── ciphertrace.com (পেইড)
└── crystalblockchain.com
```

```
Bitcoin অ্যাড্রেস বিশ্লেষণ:
১. blockchain.com/explorer এ অ্যাড্রেস দিন
২. ট্রানজেকশন ইতিহাস দেখুন
৩. ইনকামিং/আউটগোয়িং পেমেন্ট ট্র্যাক
৪. ক্লাস্টারিং বিশ্লেষণ

# Wallet Explorer
walletexplorer.com
- Bitcoin ওয়ালেট ক্লাস্টারিং
- পরিচিত সার্ভিসের সাথে সম্পর্ক
```

---

## র‍্যানসমওয়্যার ও থ্রেট ইন্টেলিজেন্স

```
র‍্যানসমওয়্যার ট্র্যাকিং:
├── ransomwatch.telemetry.ltd - র‍্যানসমওয়্যার গ্রুপ মনিটরিং
├── ransomlook.io - লিক সাইট মনিটরিং
└── ransomwhe.re - র‍্যানসমওয়্যার পেমেন্ট ট্র্যাকিং

থ্রেট ইন্টেলিজেন্স:
├── otx.alienvault.com - AlienVault OTX
├── threatcrowd.org - থ্রেট ক্রাউড
├── pulsedive.com - থ্রেট ইন্টেলিজেন্স
├── threatfox.abuse.ch - IOC শেয়ারিং
└── bazaar.abuse.ch - ম্যালওয়্যার বিশ্লেষণ
```

---

## প্র্যাকটিস ১২: ডার্ক ওয়েব OSINT

### সহজ (Easy) 🟢
```
১. haveibeenpwned.com এ নিজের ইমেইল চেক করুন
২. ahmia.fi (ক্লিয়ারনেট) এ একটি সাধারণ বিষয় সার্চ করুন
৩. blockchain.com এ একটি পরিচিত Bitcoin ট্রানজেকশন দেখুন
৪. pastebin.com এ আপনার ডোমেইন/ইমেইল সার্চ করুন
```

### মাঝারি (Medium) 🟡
```
১. Tor Browser ইনস্টল ও কনফিগার করুন (VM-তে)
২. Ahmia .onion সার্চ ইঞ্জিন ব্যবহার করুন
৩. IntelligenceX দিয়ে আপনার কোম্পানির লিক ডেটা চেক
৪. একটি Bitcoin অ্যাড্রেসের ট্রানজেকশন চেইন ট্র্যাক করুন
```

### কঠিন (Hard) 🔴
```
⚠️ শুধুমাত্র বৈধ ও নৈতিক উদ্দেশ্যে

১. ডার্ক ওয়েব মনিটরিং সেটআপ:
   - নিজের/কোম্পানির ডেটা ব্রিচ মনিটরিং
   - পেস্ট সাইট মনিটরিং অটোমেশন
   - Alert সিস্টেম তৈরি

২. OnionScan দিয়ে .onion সাইট বিশ্লেষণ:
   - সার্ভার তথ্য সংগ্রহ
   - ক্লিয়ারনেট লিক শনাক্ত
   
৩. ক্রিপ্টো ফরেনসিক্স:
   - একটি Bitcoin ওয়ালেটের সম্পূর্ণ ট্রানজেকশন
     গ্রাফ তৈরি করুন
```

---

## পরবর্তী অধ্যায়
➡️ [12-People-Search-OSINT - ব্যক্তি অনুসন্ধান](../12-People-Search-OSINT/README.md)
