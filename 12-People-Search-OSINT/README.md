# 🔍 ব্যক্তি অনুসন্ধান OSINT (People Search OSINT)

## ব্যক্তি অনুসন্ধান কৌশল

একজন ব্যক্তি সম্পর্কে প্রকাশ্য তথ্য সংগ্রহের পদ্ধতি।

```
পিভট পয়েন্ট (একটি তথ্য থেকে অন্য তথ্য):

নাম → ইমেইল → সোশ্যাল মিডিয়া → অবস্থান
  ↕       ↕           ↕              ↕
ফোন → ইউজারনেম → ছবি → কর্মস্থল
  ↕       ↕           ↕              ↕
ঠিকানা → ডোমেইন → ফোন → পরিবার
```

---

## নাম দিয়ে অনুসন্ধান

### সার্চ ইঞ্জিন
```
# Google
"পূর্ণ নাম" "শহর"
"পূর্ণ নাম" "কোম্পানি"
"পূর্ণ নাম" site:facebook.com
"পূর্ণ নাম" site:linkedin.com
"পূর্ণ নাম" filetype:pdf
"পূর্ণ নাম" ("ইমেইল" OR "email" OR "phone" OR "ফোন")

# উদ্ধৃতি চিহ্ন ব্যবহার (Exact Match)
"কারিম আহমেদ" "ঢাকা"
"Karim Ahmed" "Dhaka" "Bangladesh"
```

### People Search Engines

| টুল | URL | বিবরণ |
|-----|-----|-------|
| **Pipl** | pipl.com | ব্যক্তি সার্চ ইঞ্জিন (পেইড) |
| **Spokeo** | spokeo.com | US-ফোকাসড পিপল সার্চ |
| **BeenVerified** | beenverified.com | ব্যাকগ্রাউন্ড চেক |
| **ThatsThem** | thatsthem.com | ফ্রি পিপল সার্চ |
| **Whitepages** | whitepages.com | ফোন ও ঠিকানা |
| **Peekyou** | peekyou.com | সোশ্যাল মিডিয়া সার্চ |
| **WebMii** | webmii.com | অনলাইন উপস্থিতি স্কোর |
| **UserSearch** | https://usersearch.com/ | ইউজারনেম, ইমেইল ও ফোন অনুসন্ধান; এক প্ল্যাটফর্মে একাধিক প্রিমিয়াম ডেটা উৎস। কিছু ইউজারনেম অনুসন্ধানে অ্যাকাউন্ট লাগে না; পূর্ণ ব্যবহারে অ্যাকাউন্ট এবং প্রিমিয়াম ডেটার জন্য অর্থপ্রদান প্রয়োজন। |

---

## সম্পূর্ণ ব্যক্তি OSINT ওয়ার্কফ্লো

```
ধাপ ১: প্রাথমিক তথ্য সংগ্রহ
├── নাম → সার্চ ইঞ্জিন
├── ইমেইল → HIBP, holehe, HIBP
├── ফোন → Truecaller, PhoneInfoga
├── ইউজারনেম → Sherlock, Maigret
└── ছবি → রিভার্স ইমেজ সার্চ

ধাপ ২: সোশ্যাল মিডিয়া প্রোফাইলিং
├── Facebook → পোস্ট, ফ্রেন্ড, গ্রুপ
├── LinkedIn → চাকরি, শিক্ষা, স্কিল
├── Twitter/X → মতামত, ফলোয়ার
├── Instagram → ছবি, লোকেশন, কন্ট্যাক্ট
└── অন্যান্য → TikTok, YouTube, Reddit

ধাপ ৩: গভীর বিশ্লেষণ
├── সম্পর্ক ম্যাপ (কার সাথে সম্পর্ক)
├── টাইমলাইন (সময়ের ক্রমানুসারে কার্যকলাপ)
├── অবস্থান ইতিহাস (কোথায় কোথায় ছিলেন)
├── পেশাগত ইতিহাস
└── আর্থিক তথ্য (পাবলিক রেকর্ড)

ধাপ ৪: রিপোর্ট তৈরি
├── সব তথ্য একত্র করুন
├── উৎস সহ ডকুমেন্ট করুন
├── বিশ্লেষণ করুন
└── সিদ্ধান্ত দিন
```

---

## বাংলাদেশ-নির্দিষ্ট অনুসন্ধান

### সরকারি ডেটাবেস
```
- NID যাচাই: services.nidw.gov.bd (জাতীয় পরিচয়পত্র)
- TIN যাচাই: secure.incometax.gov.bd (কর তথ্য)
- RJSC: roc.gov.bd (কোম্পানি রেজিস্ট্রেশন)
- জমির রেকর্ড: land.gov.bd
- আদালতের রেকর্ড: supremecourt.gov.bd
- বিশ্ববিদ্যালয় ফলাফল: বিভিন্ন বিশ্ববিদ্যালয়ের সাইট
```

### বাংলাদেশি সোশ্যাল মিডিয়া প্যাটার্ন
```
সাধারণত ব্যবহৃত:
├── Facebook (সবচেয়ে জনপ্রিয়)
├── WhatsApp
├── Telegram
├── IMO
├── YouTube
├── LinkedIn (পেশাদার)
└── Twitter/X (সীমিত)

Google Dorks:
site:facebook.com "নাম" "Dhaka" OR "ঢাকা"
site:linkedin.com/in "নাম" "Bangladesh"
"01XXXXXXXXX" site:facebook.com
```

---

## সম্পর্ক ম্যাপিং (Link Analysis)

### Maltego ব্যবহার

```
Maltego CE (Community Edition) - ফ্রি

ব্যবহার:
১. Maltego CE ইনস্টল করুন (maltego.com)
২. নতুন গ্রাফ তৈরি করুন
৩. Entity যোগ করুন (Person, Email, Phone, Domain)
৪. Transform চালান (ডেটা সংগ্রহ)
৫. সম্পর্কের গ্রাফ তৈরি হবে

Entity Types:
├── Person → নাম দিয়ে শুরু
├── Email → ইমেইল দিয়ে শুরু
├── Phone → ফোন দিয়ে শুরু
├── Domain → ডোমেইন দিয়ে শুরু
├── Company → কোম্পানি দিয়ে শুরু
└── Location → অবস্থান দিয়ে শুরু

Transforms:
├── Email → Social Media Profiles
├── Domain → Emails
├── Person → Phone Numbers
├── Phone → WhatsApp
└── Username → Other Platforms
```

### Python দিয়ে সম্পর্ক ম্যাপ

```python
# people_osint.py
import json
from datetime import datetime

class PersonOSINT:
    """ব্যক্তি OSINT ডেটা সংগ্রহ ও বিশ্লেষণ"""
    
    def __init__(self):
        self.person = {
            'basic_info': {},
            'social_media': {},
            'contact': {},
            'professional': {},
            'locations': [],
            'connections': [],
            'timeline': [],
            'notes': [],
            'sources': [],
            'timestamp': datetime.now().isoformat()
        }
    
    def add_basic_info(self, **kwargs):
        """মৌলিক তথ্য যোগ"""
        for key, value in kwargs.items():
            self.person['basic_info'][key] = value
            print(f"  ✅ {key}: {value}")
    
    def add_social_media(self, platform, url, username=None, verified=False):
        """সোশ্যাল মিডিয়া প্রোফাইল যোগ"""
        self.person['social_media'][platform] = {
            'url': url,
            'username': username,
            'verified': verified
        }
        print(f"  ✅ {platform}: {url}")
    
    def add_contact(self, contact_type, value, source=None):
        """যোগাযোগ তথ্য"""
        if contact_type not in self.person['contact']:
            self.person['contact'][contact_type] = []
        self.person['contact'][contact_type].append({
            'value': value,
            'source': source
        })
    
    def add_connection(self, name, relationship, platform=None):
        """সম্পর্ক যোগ"""
        self.person['connections'].append({
            'name': name,
            'relationship': relationship,
            'platform': platform
        })
    
    def add_timeline_event(self, date, event, source=None):
        """টাইমলাইন ইভেন্ট"""
        self.person['timeline'].append({
            'date': date,
            'event': event,
            'source': source
        })
    
    def generate_report(self):
        """রিপোর্ট তৈরি"""
        name = self.person['basic_info'].get('name', 'Unknown')
        
        report = f"""
{'='*60}
📋 ব্যক্তি OSINT রিপোর্ট
{'='*60}

👤 মৌলিক তথ্য:
"""
        for key, value in self.person['basic_info'].items():
            report += f"   {key}: {value}\n"
        
        report += f"\n📱 সোশ্যাল মিডিয়া ({len(self.person['social_media'])}টি):\n"
        for platform, info in self.person['social_media'].items():
            report += f"   {platform}: {info['url']}\n"
        
        report += f"\n📞 যোগাযোগ:\n"
        for ctype, contacts in self.person['contact'].items():
            for c in contacts:
                report += f"   {ctype}: {c['value']} (উৎস: {c['source']})\n"
        
        report += f"\n👥 সম্পর্ক ({len(self.person['connections'])}টি):\n"
        for conn in self.person['connections']:
            report += f"   {conn['name']} ({conn['relationship']})\n"
        
        report += f"\n📅 টাইমলাইন ({len(self.person['timeline'])}টি):\n"
        for event in sorted(self.person['timeline'], key=lambda x: x['date']):
            report += f"   {event['date']}: {event['event']}\n"
        
        print(report)
        return report
    
    def save(self, filename=None):
        """JSON-এ সেভ"""
        name = self.person['basic_info'].get('name', 'unknown').replace(' ', '_')
        if not filename:
            filename = f"person_osint_{name}_{datetime.now().strftime('%Y%m%d')}.json"
        
        with open(filename, 'w', encoding='utf-8') as f:
            json.dump(self.person, f, indent=2, ensure_ascii=False)
        print(f"\n📄 রিপোর্ট সেভ: {filename}")

# ব্যবহার উদাহরণ
if __name__ == "__main__":
    p = PersonOSINT()
    
    print("\n👤 মৌলিক তথ্য যোগ করুন:")
    p.add_basic_info(
        name="Test User",
        age="30",
        location="Dhaka, Bangladesh"
    )
    
    print("\n📱 সোশ্যাল মিডিয়া:")
    p.add_social_media("Facebook", "https://facebook.com/testuser", "testuser")
    p.add_social_media("LinkedIn", "https://linkedin.com/in/testuser", "testuser")
    
    p.add_contact("email", "test@example.com", "Hunter.io")
    p.add_contact("phone", "+8801XXXXXXXXX", "Truecaller")
    
    p.add_connection("Person B", "সহকর্মী", "LinkedIn")
    p.add_connection("Person C", "বন্ধু", "Facebook")
    
    p.add_timeline_event("2020-01", "Company X-এ যোগদান", "LinkedIn")
    p.add_timeline_event("2018-06", "বিশ্ববিদ্যালয় থেকে স্নাতক", "Facebook")
    
    p.generate_report()
    p.save()
```

---

## প্র্যাকটিস ১৩: ব্যক্তি অনুসন্ধান

### সহজ (Easy) 🟢
```
১. নিজের নাম Google-এ সার্চ করুন (বিভিন্ন কম্বিনেশনে)
২. নিজের বিভিন্ন সোশ্যাল মিডিয়া প্রোফাইল খুঁজুন
৩. WebMii.com এ নিজের অনলাইন উপস্থিতি স্কোর দেখুন
৪. নিজের ডিজিটাল ফুটপ্রিন্ট ডকুমেন্ট করুন
```

### মাঝারি (Medium) 🟡
```
১. একজন পরিচিত ব্যক্তির (অনুমতি নিয়ে) সম্পূর্ণ OSINT:
   - সার্চ ইঞ্জিন রিকনেসান্স
   - সোশ্যাল মিডিয়া প্রোফাইলিং
   - ইমেইল/ফোন OSINT
   - ইউজারনেম OSINT
২. people_osint.py স্ক্রিপ্ট দিয়ে রিপোর্ট তৈরি
৩. Maltego CE দিয়ে সম্পর্ক গ্রাফ তৈরি
```

### কঠিন (Hard) 🔴
```
১. সম্পূর্ণ ব্যক্তি তদন্ত (নিজের উপর):
   a. সব চ্যানেল দিয়ে তথ্য সংগ্রহ
   b. সম্পর্ক ম্যাপ তৈরি
   c. টাইমলাইন তৈরি
   d. অবস্থান ইতিহাস
   e. পেশাগত ইতিহাস
   f. সম্পূর্ণ রিপোর্ট
   g. ঝুঁকি মূল্যায়ন (কোন তথ্য সরানো দরকার)

২. people_osint.py উন্নত করুন:
   - স্বয়ংক্রিয় সার্চ ইন্টিগ্রেশন
   - Maltego-তে এক্সপোর্ট
   - গ্রাফ ভিজুয়ালাইজেশন
   - PDF রিপোর্ট
```

---

## পরবর্তী অধ্যায়
➡️ [13-Business-OSINT - ব্যবসা/কোম্পানি OSINT](../13-Business-OSINT/README.md)
