# 👤 ইউজারনেম OSINT (Username OSINT)

## ইউজারনেম কেন গুরুত্বপূর্ণ?

বেশিরভাগ মানুষ একই ইউজারনেম একাধিক প্ল্যাটফর্মে ব্যবহার করে। একটি ইউজারনেম জানলে অনেক অ্যাকাউন্ট খুঁজে পাওয়া সম্ভব।

```
একটি ইউজারনেম থেকে পাওয়া যায়:
├── সব প্ল্যাটফর্মের অ্যাকাউন্ট
├── পোস্ট ও কার্যকলাপ ইতিহাস
├── আগ্রহ ও শখ
├── ব্যক্তিগত তথ্য
├── অবস্থান তথ্য
├── সম্পর্ক ও পরিচিতজন
└── আসল পরিচয়
```

---

## ইউজারনেম Enumeration টুলস

### ১. Sherlock (সবচেয়ে জনপ্রিয়)

```bash
# ইনস্টল
git clone https://github.com/sherlock-project/sherlock.git
cd sherlock
pip install -r requirements.txt

# ব্যবহার
python3 sherlock username

# একাধিক ইউজারনেম
python3 sherlock user1 user2 user3

# আউটপুট ফাইলে সেভ
python3 sherlock username --output results.txt

# CSV আউটপুট
python3 sherlock username --csv

# নির্দিষ্ট সাইটে সার্চ
python3 sherlock username --site github --site twitter

# টাইমআউট সেট
python3 sherlock username --timeout 10

# Tor ব্যবহার
python3 sherlock username --tor

# ব্রাউজারে খোলা
python3 sherlock username --browse
```

**Sherlock ৪০০+ সাইটে সার্চ করে:**
```
├── সোশ্যাল মিডিয়া (Facebook, Instagram, Twitter, TikTok)
├── কোড প্ল্যাটফর্ম (GitHub, GitLab, Bitbucket)
├── গেমিং (Steam, Xbox, PlayStation)
├── মিউজিক (Spotify, SoundCloud, Last.fm)
├── ফোরাম (Reddit, HackerNews, Stack Overflow)
├── মিডিয়া (YouTube, Twitch, Vimeo)
├── ডেটিং (Tinder, Badoo)
├── প্রফেশনাল (LinkedIn, AngelList)
└── আরও অনেক...
```

### ২. Namechk

```
URL: https://namechk.com
- ব্রাউজার-ভিত্তিক ইউজারনেম চেকার
- ডোমেইন প্রাপ্যতাও চেক করে
- ৩০০+ সাইট চেক করে
```

### ৩. KnowEm

```
URL: https://knowem.com
- ৫০০+ সোশ্যাল নেটওয়ার্কে চেক
- ব্র্যান্ড ম্যানেজমেন্টের জন্যও ব্যবহৃত
- পেইড প্ল্যান আছে
```

### ৪. WhatsMyName

```bash
# GitHub: https://github.com/WebBreacher/WhatsMyName

# ইনস্টল
git clone https://github.com/WebBreacher/WhatsMyName.git
cd WhatsMyName

pip install -r requirements.txt

# ব্যবহার
python3 whats_my_name.py -u username

# ওয়েব ভার্সন: https://whatsmyname.app
```

### ৫. Maigret

```bash
# Sherlock-এর উন্নত ভার্সন - ২৫০০+ সাইট সাপোর্ট

# ইনস্টল
pip install maigret

# ব্যবহার
maigret username

# HTML রিপোর্ট
maigret username --html

# PDF রিপোর্ট
maigret username --pdf

# JSON আউটপুট
maigret username --json results.json

# একাধিক ইউজারনেম
maigret user1 user2 user3

# টপ ৫০০ সাইটে সার্চ
maigret username --top-sites 500

# নির্দিষ্ট ট্যাগে সার্চ
maigret username --tags coding
maigret username --tags social
maigret username --tags gaming
```

### ৬. Blackbird

```bash
# ইনস্টল
pip install blackbird-osint

# অথবা GitHub থেকে
git clone https://github.com/p1ngul1n0/blackbird
cd blackbird
pip install -r requirements.txt

# কমান্ড লাইন
python3 blackbird.py -u username

# ওয়েব ইন্টারফেস
python3 blackbird.py --web
# http://127.0.0.1:9797 এ ব্রাউজ করুন

# JSON আউটপুট
python3 blackbird.py -u username --json
```

---

## ইউজারনেম বিশ্লেষণ কৌশল

### ইউজারনেম থেকে তথ্য বের করা

```
ইউজারনেম প্যাটার্ন বিশ্লেষণ:

karim_ahmed_92:
├── প্রথম নাম: Karim
├── পদবি: Ahmed
├── জন্ম সাল: 1992
└── বিভাজক: আন্ডারস্কোর

darkn1ght_bd:
├── আগ্রহ: গেমিং/হ্যাকিং মাইন্ডসেট
├── দেশ: BD (Bangladesh)
└── লিটস্পিক: i → 1

rajshahi_coder_2k:
├── অবস্থান: রাজশাহী
├── পেশা: কোডার/প্রোগ্রামার
└── প্রজন্ম: 2000s

সাধারণ প্যাটার্ন:
├── firstname_lastname
├── firstname.lastname
├── firstnamelastname
├── firstname_yearofbirth
├── nickname_location
├── profession_name
└── interest_number
```

### ইউজারনেম পারমুটেশন

```python
# username_permutation.py
def generate_usernames(first, last, year=None, location=None, nickname=None):
    """সম্ভাব্য ইউজারনেম তৈরি"""
    usernames = set()
    
    f = first.lower()
    l = last.lower()
    
    # বেসিক কম্বিনেশন
    combos = [
        f"{f}{l}", f"{f}.{l}", f"{f}_{l}", f"{f}-{l}",
        f"{l}{f}", f"{l}.{f}", f"{l}_{f}", f"{l}-{f}",
        f"{f}{l[0]}", f"{f[0]}{l}", f"{f[0]}.{l}",
        f"{f}.{l[0]}", f"{l}{f[0]}", f"{f[0]}{l[0]}",
    ]
    usernames.update(combos)
    
    # বছর যোগ
    if year:
        yr = str(year)
        yr_short = yr[-2:]
        for combo in list(combos):
            usernames.add(f"{combo}{yr}")
            usernames.add(f"{combo}{yr_short}")
            usernames.add(f"{combo}_{yr_short}")
    
    # অবস্থান যোগ
    if location:
        loc = location.lower()
        for combo in list(combos)[:5]:
            usernames.add(f"{combo}_{loc}")
            usernames.add(f"{loc}_{combo}")
    
    # ডাকনাম ভিত্তিক
    if nickname:
        nick = nickname.lower()
        usernames.add(nick)
        if year:
            usernames.add(f"{nick}{yr_short}")
            usernames.add(f"{nick}_{yr_short}")
    
    return sorted(usernames)

# ব্যবহার
if __name__ == "__main__":
    first = input("প্রথম নাম: ")
    last = input("পদবি: ")
    year = input("জন্ম সাল (ঐচ্ছিক): ")
    location = input("অবস্থান (ঐচ্ছিক): ")
    nickname = input("ডাকনাম (ঐচ্ছিক): ")
    
    usernames = generate_usernames(
        first, last,
        year=int(year) if year else None,
        location=location or None,
        nickname=nickname or None
    )
    
    print(f"\n👤 সম্ভাব্য ইউজারনেম ({len(usernames)}টি):\n")
    for u in usernames:
        print(f"  → {u}")
```

---

## প্ল্যাটফর্ম-ভিত্তিক ইউজারনেম সার্চ

### GitHub
```
URL: github.com/[username]
- রিপোজিটরি (কোড, প্রজেক্ট)
- কন্ট্রিবিউশন হিস্ট্রি
- ফলোয়ার/ফলোয়িং
- ইমেইল (কমিট থেকে)
- অবস্থান ও বায়ো

# কমিট থেকে ইমেইল বের করা
https://api.github.com/users/[username]/events/public
# "email" ফিল্ড দেখুন

# GitHub Dork
site:github.com "username"
"username" site:github.com password OR secret OR key
```

### Stack Overflow
```
URL: stackoverflow.com/users?tab=reputation&filter=all
- সার্চ: stackoverflow.com/users?q=[username]
- প্রশ্ন ও উত্তর ইতিহাস
- ট্যাগ ও বিশেষজ্ঞতা
- রেপুটেশন স্কোর
```

### Gaming Platforms
```
Steam: steamcommunity.com/id/[username]
Xbox: xboxgamertag.com/search/[username]
PlayStation: psnprofiles.com/[username]
Epic Games: fortnitetracker.com/profile/all/[username]
Minecraft: namemc.com/profile/[username]
```

### Forum ও Community
```
Reddit: reddit.com/user/[username]
HackerNews: news.ycombinator.com/user?id=[username]
Keybase: keybase.io/[username]
Discord: discordlookup.com (ID দিয়ে)
```

---

## ইউজারনেম OSINT স্বয়ংক্রিয়করণ

```python
# username_osint.py
import requests
import json
import csv
from datetime import datetime
from concurrent.futures import ThreadPoolExecutor, as_completed

class UsernameOSINT:
    """ইউজারনেম OSINT অটোমেশন"""
    
    PLATFORMS = {
        'GitHub': 'https://github.com/{}',
        'Twitter': 'https://twitter.com/{}',
        'Instagram': 'https://instagram.com/{}',
        'Reddit': 'https://www.reddit.com/user/{}',
        'TikTok': 'https://www.tiktok.com/@{}',
        'YouTube': 'https://www.youtube.com/@{}',
        'Pinterest': 'https://www.pinterest.com/{}',
        'Medium': 'https://medium.com/@{}',
        'DeviantArt': 'https://www.deviantart.com/{}',
        'Flickr': 'https://www.flickr.com/people/{}',
        'SoundCloud': 'https://soundcloud.com/{}',
        'Spotify': 'https://open.spotify.com/user/{}',
        'Twitch': 'https://www.twitch.tv/{}',
        'Steam': 'https://steamcommunity.com/id/{}',
        'Keybase': 'https://keybase.io/{}',
        'HackerNews': 'https://news.ycombinator.com/user?id={}',
        'Patreon': 'https://www.patreon.com/{}',
        'Replit': 'https://replit.com/@{}',
        'Telegram': 'https://t.me/{}',
        'GitLab': 'https://gitlab.com/{}',
        'npm': 'https://www.npmjs.com/~{}',
        'PyPI': 'https://pypi.org/user/{}',
        'Docker Hub': 'https://hub.docker.com/u/{}',
        'Blogger': 'https://{}.blogspot.com',
        'WordPress': 'https://{}.wordpress.com',
    }
    
    def __init__(self, username):
        self.username = username
        self.found = []
        self.not_found = []
        self.errors = []
    
    def check_platform(self, platform, url_template):
        """একটি প্ল্যাটফর্মে চেক"""
        url = url_template.format(self.username)
        try:
            response = requests.get(url, timeout=10,
                headers={'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64)'},
                allow_redirects=True
            )
            if response.status_code == 200:
                return {'platform': platform, 'url': url, 'status': 'found'}
            else:
                return {'platform': platform, 'url': url, 'status': 'not_found'}
        except Exception as e:
            return {'platform': platform, 'url': url, 'status': 'error', 'error': str(e)}
    
    def scan(self, max_workers=10):
        """সব প্ল্যাটফর্মে স্ক্যান (মাল্টি-থ্রেডেড)"""
        print(f"\n🔍 '{self.username}' স্ক্যান করা হচ্ছে ({len(self.PLATFORMS)} প্ল্যাটফর্ম)...\n")
        
        with ThreadPoolExecutor(max_workers=max_workers) as executor:
            futures = {
                executor.submit(self.check_platform, platform, url): platform
                for platform, url in self.PLATFORMS.items()
            }
            
            for future in as_completed(futures):
                result = future.result()
                if result['status'] == 'found':
                    self.found.append(result)
                    print(f"  ✅ {result['platform']}: {result['url']}")
                elif result['status'] == 'error':
                    self.errors.append(result)
        
        print(f"\n{'='*50}")
        print(f"📊 ফলাফল: {len(self.found)} পাওয়া গেছে | "
              f"{len(self.PLATFORMS) - len(self.found) - len(self.errors)} পাওয়া যায়নি | "
              f"{len(self.errors)} ত্রুটি")
        
        return self.found
    
    def save_report(self):
        """রিপোর্ট সেভ"""
        timestamp = datetime.now().strftime('%Y%m%d_%H%M%S')
        
        # JSON রিপোর্ট
        json_file = f"username_osint_{self.username}_{timestamp}.json"
        report = {
            'username': self.username,
            'timestamp': datetime.now().isoformat(),
            'total_checked': len(self.PLATFORMS),
            'found_count': len(self.found),
            'found': self.found,
            'errors': self.errors
        }
        with open(json_file, 'w', encoding='utf-8') as f:
            json.dump(report, f, indent=2, ensure_ascii=False)
        
        # CSV রিপোর্ট
        csv_file = f"username_osint_{self.username}_{timestamp}.csv"
        with open(csv_file, 'w', newline='', encoding='utf-8') as f:
            writer = csv.writer(f)
            writer.writerow(['Platform', 'URL', 'Status'])
            for item in self.found:
                writer.writerow([item['platform'], item['url'], 'Found'])
        
        print(f"\n📄 রিপোর্ট সেভ হয়েছে:")
        print(f"   JSON: {json_file}")
        print(f"   CSV:  {csv_file}")

# ব্যবহার
if __name__ == "__main__":
    username = input("ইউজারনেম দিন: ")
    osint = UsernameOSINT(username)
    osint.scan()
    osint.save_report()
```

---

## প্র্যাকটিস ৭: ইউজারনেম OSINT

### সহজ (Easy) 🟢
```
১. namechk.com এ নিজের ইউজারনেম চেক করুন
২. whatsmyname.app এ সার্চ করুন
৩. GitHub-এ নিজের ইউজারনেম সার্চ করুন
৪. নিজের ইউজারনেম প্যাটার্ন বিশ্লেষণ করুন
```

### মাঝারি (Medium) 🟡
```
১. Sherlock ইনস্টল ও ব্যবহার করুন
   python3 sherlock [your_username]
২. Maigret দিয়ে HTML রিপোর্ট তৈরি করুন
৩. username_permutation.py দিয়ে পরিচিত ব্যক্তির
   সম্ভাব্য ইউজারনেম তৈরি এবং Sherlock দিয়ে চেক করুন
৪. GitHub API দিয়ে ইউজারের ইমেইল বের করুন
```

### কঠিন (Hard) 🔴
```
১. username_osint.py উন্নত করুন:
   - আরও ৫০টি সাইট যোগ করুন
   - রেট লিমিটিং যোগ করুন
   - প্রক্সি সাপোর্ট যোগ করুন
   - PDF রিপোর্ট জেনারেশন

২. ইউজারনেম ক্রস-রেফারেন্সিং:
   a. একটি ইউজারনেম দিয়ে সব অ্যাকাউন্ট খুঁজুন
   b. প্রতিটি অ্যাকাউন্টের বায়ো/প্রোফাইল থেকে আরও তথ্য সংগ্রহ
   c. সম্পর্ক ম্যাপ তৈরি করুন
   d. টাইমলাইন তৈরি করুন (কখন কোন অ্যাকাউন্ট খোলা)
   e. সম্পূর্ণ রিপোর্ট তৈরি করুন

৩. একটি ওয়েব-ভিত্তিক ইউজারনেম OSINT ড্যাশবোর্ড তৈরি করুন
   (Flask/Django ব্যবহার করে)
```

---

## পরবর্তী অধ্যায়
➡️ [07-Website-OSINT - ওয়েবসাইট OSINT](../07-Website-OSINT/README.md)
