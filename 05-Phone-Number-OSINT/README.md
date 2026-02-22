# 📞 ফোন নম্বর OSINT (Phone Number OSINT)

## ফোন নম্বর থেকে কী জানা যায়?

```
ফোন নম্বর থেকে পাওয়া সম্ভব:
├── মালিকের নাম
├── ক্যারিয়ার/অপারেটর (GP, Robi, Banglalink, Teletalk)
├── নম্বরের ধরন (মোবাইল/ল্যান্ডলাইন)
├── অবস্থান (সাধারণ এলাকা)
├── সংশ্লিষ্ট সোশ্যাল মিডিয়া অ্যাকাউন্ট
├── WhatsApp/Telegram/Viber প্রোফাইল
├── Truecaller/Sync.me তথ্য
├── ডেটা ব্রিচ তথ্য
└── বিজ্ঞাপন/ক্লাসিফাইড লিস্টিং
```

---

## বাংলাদেশের ফোন নম্বর ফরম্যাট

```
বাংলাদেশ কান্ট্রি কোড: +880

মোবাইল অপারেটর:
├── Grameenphone (GP):  013XX, 017XX
├── Robi:               018XX
├── Airtel (Robi):      016XX
├── Banglalink:         019XX, 014XX
├── Teletalk:           015XX
└── Citycell (বন্ধ):    011XX

ল্যান্ডলাইন:
├── ঢাকা:     02-XXXXXXXX
├── চট্টগ্রাম: 031-XXXXXXX
└── অন্যান্য:  0XX-XXXXXXX

ফরম্যাট:
├── আন্তর্জাতিক: +8801XXXXXXXXX
├── জাতীয়:      01XXXXXXXXX
└── ১১ ডিজিট মোবাইল
```

---

## ফোন নম্বর OSINT টুলস ও পদ্ধতি

### ১. Truecaller
```
URL: https://www.truecaller.com

ব্যবহার:
- ফোন নম্বর দিয়ে সার্চ করুন
- মালিকের নাম দেখুন
- স্প্যাম রিপোর্ট দেখুন
- ক্যারিয়ার তথ্য

সীমাবদ্ধতা:
- দিনে সীমিত সার্চ (ফ্রি)
- সব নম্বর পাওয়া যায় না
- ব্যবহারকারী তথ্য সরাতে পারে
```

### ২. Sync.me
```
URL: https://sync.me
- Truecaller-এর মতো
- ফোন নম্বর থেকে নাম খোঁজা
```

### ৩. PhoneInfoga
```bash
# সবচেয়ে জনপ্রিয় ফোন OSINT টুল

# ইনস্টল (Go)
go install github.com/sundowndev/phoneinfoga/v2/cmd/phoneinfoga@latest

# অথবা Docker
docker pull sundowndev/phoneinfoga:latest

# স্ক্যান
phoneinfoga scan -n +8801XXXXXXXXX

# ওয়েব ইন্টারফেস
phoneinfoga serve -p 8080
# http://localhost:8080 এ ব্রাউজ করুন

# ফিচার:
# - ক্যারিয়ার শনাক্ত
# - লাইন টাইপ চেক
# - Google Dork জেনারেট
# - ফুটপ্রিন্ট স্ক্যান
```

### ৪. Google Dorking দিয়ে ফোন নম্বর
```
# সরাসরি সার্চ
"01XXXXXXXXX"
"+8801XXXXXXXXX"

# সোশ্যাল মিডিয়ায়
site:facebook.com "01XXXXXXXXX"
site:linkedin.com "01XXXXXXXXX"

# ক্লাসিফাইড সাইটে
site:bikroy.com "01XXXXXXXXX"
site:bdjobs.com "01XXXXXXXXX"
site:olx.com.bd "01XXXXXXXXX"

# ডকুমেন্টে
filetype:pdf "01XXXXXXXXX"
filetype:xls "01XXXXXXXXX"
filetype:csv "01XXXXXXXXX"

# WhatsApp চেক
"wa.me" "8801XXXXXXXXX"
```

### ৫. Carrier Lookup
```
সাইট:
- freecarrierlookup.com
- carrierdetect.com
- phonevalidator.com
- numverify.com

API:
curl "http://apilayer.net/api/validate?access_key=KEY&number=+8801XXXXXXXXX"
```

### ৬. CallerID / Reverse Phone Lookup
```
- whitepages.com (US ফোকাস)
- spokeo.com (US ফোকাস)
- truecaller.com (গ্লোবাল)
- sync.me (গ্লোবাল)
- emobiletracker.com (ভারত/বাংলাদেশ)
```

---

## WhatsApp OSINT (ফোন নম্বর দিয়ে)

### WhatsApp প্রোফাইল চেক

```
পদ্ধতি ১: সরাসরি লিঙ্ক
https://wa.me/8801XXXXXXXXX
- "Message" বাটন দেখালে WhatsApp আছে

পদ্ধতি ২: নম্বর সেভ করে
- ফোনে নম্বর সেভ করুন
- WhatsApp খুলুন → Contacts → Refresh
- প্রোফাইল ছবি, About, Last Seen দেখুন

পদ্ধতি ৩: WhatsApp Web
- web.whatsapp.com
- নম্বর সেভ করে চ্যাট শুরু করুন
- প্রোফাইল তথ্য দেখুন
```

### WhatsApp গ্রুপ খোঁজা
```
# Google দিয়ে
"chat.whatsapp.com" "keyword"
site:chat.whatsapp.com "বাংলাদেশ"

# গ্রুপ লিঙ্ক সাইট
groupsor.link
whatsappgrouplink.org
```

---

## Telegram OSINT (ফোন নম্বর দিয়ে)

```
পদ্ধতি:
১. Telegram-এ ফোন নম্বর দিয়ে কন্ট্যাক্ট যোগ করুন
২. প্রোফাইল ছবি ও ইউজারনেম দেখুন
৩. বায়ো দেখুন

Bot ব্যবহার:
@getcontact_bot - ফোন নম্বর থেকে নাম খোঁজা
@SangMataInfo_bot - ইউজারনেম পরিবর্তন ইতিহাস
```

---

## Viber OSINT

```
পদ্ধতি:
১. Viber-এ নম্বরটি সার্চ করুন
২. প্রোফাইল ছবি ও নাম দেখুন
৩. অনলাইন স্ট্যাটাস দেখুন
```

---

## NumLookup API ব্যবহার

```python
# phone_osint.py
import requests
import phonenumbers
from phonenumbers import geocoder, carrier, timezone

def analyze_phone(number):
    """ফোন নম্বর বিশ্লেষণ"""
    try:
        # ফোন নম্বর পার্স
        parsed = phonenumbers.parse(number)
        
        print(f"\n📞 ফোন নম্বর বিশ্লেষণ: {number}\n")
        print(f"  বৈধ: {phonenumbers.is_valid_number(parsed)}")
        print(f"  সম্ভাব্য: {phonenumbers.is_possible_number(parsed)}")
        print(f"  ফরম্যাট (E164): {phonenumbers.format_number(parsed, phonenumbers.PhoneNumberFormat.E164)}")
        print(f"  ফরম্যাট (আন্তর্জাতিক): {phonenumbers.format_number(parsed, phonenumbers.PhoneNumberFormat.INTERNATIONAL)}")
        print(f"  কান্ট্রি কোড: {parsed.country_code}")
        print(f"  দেশ: {geocoder.description_for_number(parsed, 'en')}")
        print(f"  ক্যারিয়ার: {carrier.name_for_number(parsed, 'en')}")
        print(f"  টাইমজোন: {timezone.time_zones_for_number(parsed)}")
        print(f"  নম্বর টাইপ: {get_number_type(parsed)}")
        
        # Google Dorks তৈরি
        national = phonenumbers.format_number(parsed, phonenumbers.PhoneNumberFormat.NATIONAL)
        e164 = phonenumbers.format_number(parsed, phonenumbers.PhoneNumberFormat.E164)
        
        print(f"\n🔍 Google Dorks:")
        print(f'  "{national}"')
        print(f'  "{e164}"')
        print(f'  "{national}" site:facebook.com')
        print(f'  "{national}" site:linkedin.com')
        print(f'  "wa.me/{e164.replace("+", "")}"')
        
    except Exception as e:
        print(f"❌ ত্রুটি: {e}")

def get_number_type(parsed):
    """নম্বরের ধরন"""
    types = {
        0: "Fixed Line (ল্যান্ডলাইন)",
        1: "Mobile (মোবাইল)",
        2: "Fixed Line or Mobile",
        3: "Toll Free",
        4: "Premium Rate",
        5: "Shared Cost",
        6: "VoIP",
        7: "Personal Number",
        8: "Pager",
        9: "UAN",
        10: "Voicemail",
        -1: "Unknown"
    }
    num_type = phonenumbers.number_type(parsed)
    return types.get(num_type, "Unknown")

# ব্যবহার
if __name__ == "__main__":
    number = input("ফোন নম্বর দিন (দেশ কোডসহ, যেমন +8801XXXXXXXXX): ")
    analyze_phone(number)
```

```bash
# phonenumbers লাইব্রেরি ইনস্টল
pip install phonenumbers
```

---

## ফোন নম্বর ডেটা ব্রিচ চেক

```
সাইট:
- haveibeenpwned.com (ইমেইল + ফোন)
- dehashed.com (ফোন নম্বর সার্চ)
- leakcheck.io
- intelx.io

Google Dork:
"01XXXXXXXXX" site:pastebin.com
"01XXXXXXXXX" filetype:sql
"01XXXXXXXXX" filetype:csv "email"
```

---

## ইমার্জেন্সি ও সার্ভিস নম্বর (বাংলাদেশ)

```
জাতীয় জরুরি সেবা: 999
পুলিশ: 100
ফায়ার সার্ভিস: 102
অ্যাম্বুলেন্স: 199
তথ্য সেবা: 333
দুর্নীতি দমন: 106
নারী ও শিশু নির্যাতন: 109
```

---

## প্র্যাকটিস ৬: ফোন নম্বর OSINT

### সহজ (Easy) 🟢
```
১. নিজের ফোন নম্বর Google-এ সার্চ করুন
   - "01XXXXXXXXX"
   - "+8801XXXXXXXXX"
২. Truecaller-এ নিজের নম্বর দেখুন
৩. https://wa.me/8801XXXXXXXXX চেক করুন (নিজের নম্বর)
৪. phonenumbers Python লাইব্রেরি দিয়ে নিজের নম্বর
   বিশ্লেষণ করুন
```

### মাঝারি (Medium) 🟡
```
১. PhoneInfoga ইনস্টল ও ব্যবহার করুন
২. ৫টি ভিন্ন পরিচিত নম্বর (নিজের পরিবার) Google Dork করুন
৩. phone_osint.py স্ক্রিপ্ট চালান ও ফলাফল বিশ্লেষণ করুন
৪. WhatsApp, Telegram, Viber-এ প্রোফাইল চেক করুন
```

### কঠিন (Hard) 🔴
```
১. একটি সম্পূর্ণ ফোন নম্বর OSINT পাইপলাইন তৈরি করুন:
   ইনপুট: ফোন নম্বর
   আউটপুট:
   - ক্যারিয়ার ও অবস্থান
   - মালিকের নাম (Truecaller/Sync.me)
   - সোশ্যাল মিডিয়া অ্যাকাউন্ট
   - WhatsApp/Telegram প্রোফাইল তথ্য
   - ডেটা ব্রিচ চেক
   - Google Dork ফলাফল
   - সম্পূর্ণ PDF রিপোর্ট

২. ব্যাচ ফোন নম্বর বিশ্লেষণ টুল তৈরি করুন
   - CSV ইনপুট
   - মাল্টি-থ্রেডেড
   - CSV আউটপুট

৩. OSINT তদন্তে ফোন নম্বর পিভট করে:
   - ইমেইল খুঁজুন
   - সোশ্যাল মিডিয়া প্রোফাইল খুঁজুন
   - অবস্থান ট্র্যাক করুন
   - সম্পর্ক ম্যাপ তৈরি করুন
```

---

## পরবর্তী অধ্যায়
➡️ [06-Username-OSINT - ইউজারনেম OSINT](../06-Username-OSINT/README.md)
