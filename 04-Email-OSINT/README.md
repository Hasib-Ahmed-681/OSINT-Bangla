# 📧 ইমেইল OSINT (Email OSINT)

## ইমেইল থেকে কী তথ্য পাওয়া যায়?

```
ইমেইল অ্যাড্রেস থেকে:
├── মালিকের নাম ও পরিচয়
├── সংশ্লিষ্ট সোশ্যাল মিডিয়া অ্যাকাউন্ট
├── ডেটা ব্রিচ তথ্য
├── ডোমেইন ও কর্মস্থল
├── অন্যান্য ইমেইল অ্যাড্রেস
└── অনলাইন কার্যকলাপ

ইমেইল হেডার থেকে:
├── প্রেরকের IP অ্যাড্রেস
├── মেইল সার্ভার তথ্য
├── ইমেইল রাউটিং পাথ
├── SPF/DKIM/DMARC স্ট্যাটাস
└── সময় ও টাইমজোন
```

---

## ইমেইল অ্যাড্রেস খোঁজা

### ১. Hunter.io
```
URL: https://hunter.io

ব্যবহার:
- ডোমেইন দিলে সে ডোমেইনের ইমেইল খুঁজে দেয়
- ইমেইল ভেরিফিকেশন
- ইমেইল প্যাটার্ন শনাক্ত

উদাহরণ:
- ডোমেইন সার্চ: hunter.io/search/example.com
- ইমেইল ভেরিফাই: hunter.io/email-verifier
- ইমেইল ফাইন্ডার: নাম + কোম্পানি দিয়ে ইমেইল খোঁজা

API ব্যবহার:
curl "https://api.hunter.io/v2/domain-search?domain=example.com&api_key=YOUR_KEY"
```

### ২. Phonebook.cz
```
URL: https://phonebook.cz
- ইমেইল, ডোমেইন, URL সার্চ
- IntelligenceX এর ফ্রি ভার্সন
- বিশাল ডেটাবেস
```

### ৩. Google Dorking দিয়ে ইমেইল খোঁজা
```
# নির্দিষ্ট ডোমেইনের ইমেইল
"@example.com"
"@example.com" filetype:pdf
"@example.com" filetype:xls OR filetype:csv
site:example.com "@example.com"

# নির্দিষ্ট ব্যক্তির ইমেইল
"নাম" "@gmail.com"
"নাম" "email" OR "contact" OR "ইমেইল"

# ইমেইল লিস্ট
filetype:csv "email" "@"
filetype:xls "email" "phone"
```

### ৪. theHarvester
```bash
# ইনস্টল
pip install theHarvester

# ডোমেইন থেকে ইমেইল সংগ্রহ
theHarvester -d example.com -b all

# নির্দিষ্ট সোর্স ব্যবহার
theHarvester -d example.com -b google,bing,linkedin

# আউটপুট ফাইলে সেভ
theHarvester -d example.com -b all -f output.html

# সব সোর্স:
# baidu, bing, bingapi, certspotter, crtsh, dnsdumpster,
# duckduckgo, github-code, google, hunter, intelx,
# linkedin, netcraft, otx, securityTrails, shodan,
# spyse, sublist3r, threatcrowd, trello, twitter,
# urlscan, virustotal, yahoo
```

### ৫. অন্যান্য ইমেইল সার্চ টুলস

| টুল | URL | বিবরণ |
|-----|-----|-------|
| **Snov.io** | snov.io | ইমেইল ফাইন্ডার ও ভেরিফায়ার |
| **Voila Norbert** | voilanorbert.com | ইমেইল খোঁজা |
| **Clearbit Connect** | clearbit.com | Gmail এক্সটেনশন |
| **RocketReach** | rocketreach.co | ইমেইল ও ফোন |
| **Skrapp.io** | skrapp.io | LinkedIn ইমেইল এক্সট্র্যাক্টর |
| **FindThatLead** | findthatlead.com | ইমেইল খোঁজা |
| **Anymailfinder** | anymailfinder.com | ইমেইল খোঁজা |

---

## ইমেইল ভেরিফিকেশন

### ইমেইল সত্যিই বিদ্যমান কি না যাচাই

```bash
# ১. MX রেকর্ড চেক
dig example.com MX
nslookup -type=mx example.com

# ২. SMTP ভেরিফিকেশন (ম্যানুয়াল)
telnet mail.example.com 25
HELO test.com
MAIL FROM:<test@test.com>
RCPT TO:<target@example.com>
# 250 = ইমেইল বিদ্যমান
# 550 = ইমেইল নেই

# ৩. Python দিয়ে ভেরিফিকেশন
pip install py3-validate-email
```

```python
# email_verify.py
import dns.resolver
import smtplib
import socket

def verify_email(email):
    """ইমেইল অ্যাড্রেস ভেরিফাই"""
    domain = email.split('@')[1]
    results = {
        'email': email,
        'domain': domain,
        'mx_records': [],
        'format_valid': True,
        'mx_valid': False,
        'smtp_valid': False
    }
    
    # MX রেকর্ড চেক
    try:
        mx_records = dns.resolver.resolve(domain, 'MX')
        results['mx_records'] = [str(r.exchange) for r in mx_records]
        results['mx_valid'] = True
        print(f"✅ MX রেকর্ড পাওয়া গেছে: {results['mx_records']}")
    except Exception as e:
        print(f"❌ MX রেকর্ড নেই: {e}")
        return results
    
    # SMTP চেক
    try:
        mx_host = str(mx_records[0].exchange)
        server = smtplib.SMTP(timeout=10)
        server.connect(mx_host)
        server.helo('test.com')
        server.mail('test@test.com')
        code, message = server.rcpt(email)
        server.quit()
        
        if code == 250:
            results['smtp_valid'] = True
            print(f"✅ ইমেইল বিদ্যমান: {email}")
        else:
            print(f"❌ ইমেইল নেই: {code} {message}")
    except Exception as e:
        print(f"⚠️ SMTP চেক ব্যর্থ: {e}")
    
    return results

# ব্যবহার
if __name__ == "__main__":
    email = input("ইমেইল দিন: ")
    result = verify_email(email)
    print(f"\nফলাফল: {result}")
```

### অনলাইন ভেরিফিকেশন টুলস
```
- emailrep.io - ইমেইল রেপুটেশন চেক
- hunter.io/email-verifier - ইমেইল ভেরিফায়ার
- verify-email.org - ইমেইল ভেরিফাই
- email-checker.net - ইমেইল চেকার
- tools.emailhippo.com - ইমেইল হিপ্পো
```

---

## ডেটা ব্রিচ চেক

### Have I Been Pwned (HIBP)
```
URL: https://haveibeenpwned.com

ব্যবহার:
১. ইমেইল দিয়ে সার্চ করুন
২. কোন কোন ব্রিচে আপনার ডেটা আছে দেখুন
৩. কী ধরনের ডেটা ফাঁস হয়েছে জানুন

API:
curl "https://haveibeenpwned.com/api/v3/breachedaccount/email@example.com" \
  -H "hibp-api-key: YOUR_KEY"

# পাসওয়ার্ড চেক (k-anonymity model)
# SHA-1 হ্যাশের প্রথম ৫ অক্ষর পাঠান
curl "https://api.pwnedpasswords.com/range/5BAA6"
```

### অন্যান্য ব্রিচ চেক সাইট
```
- dehashed.com - ব্রিচ ডেটাবেস সার্চ (পেইড)
- leakcheck.io - লিক চেক
- intelx.io - IntelligenceX (কিছু ফ্রি সার্চ)
- breachdirectory.org - ব্রিচ ডিরেক্টরি
- snusbase.com - ব্রিচ ডেটাবেস
- leak-lookup.com - লিক লুকআপ
```

---

## ইমেইল হেডার বিশ্লেষণ

### ইমেইল হেডার কীভাবে পাবেন?

```
Gmail:
- ইমেইল খুলুন → ⋮ (More) → Show original

Outlook:
- ইমেইল খুলুন → ⋮ → View message source

Yahoo:
- ইমেইল খুলুন → ⋮ → View raw message
```

### হেডার বিশ্লেষণ

```
গুরুত্বপূর্ণ হেডার ফিল্ড:

Received: from [server] ([IP]) by [server]
- ইমেইল কোন সার্ভার দিয়ে এসেছে

X-Originating-IP: [IP]
- প্রেরকের IP (সবসময় থাকে না)

From: sender@example.com
- প্রেরকের ইমেইল (স্পুফ হতে পারে)

Reply-To: reply@example.com
- রিপ্লাই অ্যাড্রেস

Message-ID: <unique-id@server>
- ইউনিক মেসেজ আইডি

Date: Mon, 1 Jan 2024 12:00:00 +0600
- তারিখ ও টাইমজোন (+0600 = BDT)

X-Mailer: Microsoft Outlook 16.0
- কোন সফটওয়্যার দিয়ে পাঠানো

Authentication-Results:
- SPF, DKIM, DMARC চেক ফলাফল
```

### হেডার বিশ্লেষণ টুলস
```
- mxtoolbox.com/EmailHeaders.aspx
- toolbox.googleapps.com/apps/messageheader/
- emailheaders.net
- whatismyipaddress.com/trace-email
```

### হেডার থেকে IP ট্রেস করা
```
Received: from mail.example.com (mail.example.com [203.0.113.50])
        by mx.gmail.com with ESMTPS id abc123

এখানে 203.0.113.50 হলো প্রেরকের মেইল সার্ভারের IP।

পরবর্তী পদক্ষেপ:
১. IP জিওলোকেশন: ipinfo.io/203.0.113.50
২. WHOIS: whois 203.0.113.50
৩. রিভার্স DNS: dig -x 203.0.113.50
```

---

## ইমেইল প্যাটার্ন আবিষ্কার

### কোম্পানির ইমেইল প্যাটার্ন জানা

```
সাধারণ ইমেইল প্যাটার্ন:
├── first.last@company.com      (karim.ahmed@company.com)
├── firstlast@company.com       (karimahmed@company.com)
├── first@company.com           (karim@company.com)
├── flast@company.com           (kahmed@company.com)
├── first_last@company.com      (karim_ahmed@company.com)
├── f.last@company.com          (k.ahmed@company.com)
├── firstl@company.com          (karima@company.com)
└── last.first@company.com      (ahmed.karim@company.com)

পদ্ধতি:
১. Hunter.io দিয়ে ডোমেইন সার্চ → প্যাটার্ন দেখুন
২. LinkedIn থেকে কর্মীদের নাম সংগ্রহ
৩. প্যাটার্ন দিয়ে ইমেইল তৈরি
৪. ভেরিফাই করুন
```

```python
# email_pattern.py
def generate_emails(first_name, last_name, domain):
    """সম্ভাব্য ইমেইল অ্যাড্রেস তৈরি"""
    first = first_name.lower()
    last = last_name.lower()
    
    patterns = [
        f"{first}.{last}@{domain}",
        f"{first}{last}@{domain}",
        f"{first}@{domain}",
        f"{first[0]}{last}@{domain}",
        f"{first}_{last}@{domain}",
        f"{first[0]}.{last}@{domain}",
        f"{first}{last[0]}@{domain}",
        f"{last}.{first}@{domain}",
        f"{last}{first}@{domain}",
        f"{last}@{domain}",
        f"{first}-{last}@{domain}",
        f"{first[0]}{last[0]}@{domain}",
    ]
    
    return patterns

# ব্যবহার
if __name__ == "__main__":
    first = input("প্রথম নাম: ")
    last = input("পদবি: ")
    domain = input("ডোমেইন: ")
    
    emails = generate_emails(first, last, domain)
    print(f"\n📧 সম্ভাব্য ইমেইল ({len(emails)}টি):\n")
    for email in emails:
        print(f"  → {email}")
```

---

## Gravatar ও প্রোফাইল ছবি

### ইমেইল থেকে Gravatar ছবি
```python
import hashlib

def get_gravatar(email):
    """ইমেইল থেকে Gravatar URL তৈরি"""
    email_hash = hashlib.md5(email.lower().strip().encode()).hexdigest()
    url = f"https://www.gravatar.com/avatar/{email_hash}?d=404&s=200"
    return url

# JSON প্রোফাইল
def get_gravatar_profile(email):
    email_hash = hashlib.md5(email.lower().strip().encode()).hexdigest()
    return f"https://www.gravatar.com/{email_hash}.json"
```

### ইমেইল থেকে সোশ্যাল মিডিয়া অ্যাকাউন্ট
```
# epieos.com
- ইমেইল দিয়ে সার্চ করলে:
  - Google অ্যাকাউন্ট চেক
  - সোশ্যাল মিডিয়া লিঙ্ক
  - ক্যালেন্ডার তথ্য
  - Google Maps রিভিউ

# holehe (GitHub)
pip install holehe
holehe email@example.com
# কোন কোন সাইটে এই ইমেইল দিয়ে অ্যাকাউন্ট আছে দেখায়
```

---

## প্র্যাকটিস ৫: ইমেইল OSINT

### সহজ (Easy) 🟢
```
১. haveibeenpwned.com এ নিজের ইমেইল চেক করুন
২. emailrep.io এ নিজের ইমেইল রেপুটেশন দেখুন
৩. Gravatar URL তৈরি করুন নিজের ইমেইল দিয়ে
৪. একটি ইমেইলের হেডার দেখুন (Gmail → Show original)
```

### মাঝারি (Medium) 🟡
```
১. Hunter.io দিয়ে ৩টি ডোমেইনের ইমেইল খুঁজুন
২. theHarvester দিয়ে একটি ডোমেইনের ইমেইল সংগ্রহ করুন
৩. একটি ইমেইল হেডার সম্পূর্ণ বিশ্লেষণ করুন:
   - প্রেরকের IP খুঁজুন
   - IP জিওলোকেট করুন
   - SPF/DKIM চেক করুন
৪. holehe টুল দিয়ে নিজের ইমেইলের অ্যাকাউন্ট চেক
```

### কঠিন (Hard) 🔴
```
১. একটি কোম্পানির ইমেইল রিকনেসান্স:
   a. ইমেইল প্যাটার্ন আবিষ্কার (Hunter.io)
   b. LinkedIn থেকে কর্মীদের নাম সংগ্রহ
   c. ইমেইল জেনারেট ও ভেরিফাই
   d. ব্রিচ ডেটা চেক
   e. সম্পূর্ণ রিপোর্ট তৈরি

২. email_pattern.py স্ক্রিপ্ট উন্নত করুন:
   - ইমেইল ভেরিফিকেশন যোগ করুন
   - HIBP API ইন্টিগ্রেশন
   - CSV আউটপুট
   - মাল্টি-থ্রেডিং

৩. একটি স্বয়ংক্রিয় ইমেইল OSINT পাইপলাইন তৈরি করুন:
   ইনপুট: ডোমেইন → আউটপুট: ইমেইল তালিকা + ব্রিচ ডেটা + রিপোর্ট
```

---

## পরবর্তী অধ্যায়
➡️ [05-Phone-Number-OSINT - ফোন নম্বর OSINT](../05-Phone-Number-OSINT/README.md)
