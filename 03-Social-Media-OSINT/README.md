# 📱 সোশ্যাল মিডিয়া OSINT (Social Media OSINT)

## সোশ্যাল মিডিয়া OSINT কেন গুরুত্বপূর্ণ?

মানুষ সোশ্যাল মিডিয়ায় প্রচুর তথ্য শেয়ার করে - অবস্থান, ছবি, বন্ধু তালিকা, কর্মস্থল, মতামত ইত্যাদি। এসব তথ্য OSINT-এর জন্য অমূল্য।

```
সোশ্যাল মিডিয়া থেকে পাওয়া যায়:
├── ব্যক্তিগত তথ্য (নাম, জন্মতারিখ, ঠিকানা)
├── পেশাগত তথ্য (চাকরি, শিক্ষা)
├── সম্পর্ক (বন্ধু, পরিবার, সহকর্মী)
├── অবস্থান (চেক-ইন, জিওট্যাগ)
├── আগ্রহ ও শখ
├── দৈনন্দিন রুটিন
├── ভ্রমণ ইতিহাস
└── মনোভাব ও রাজনৈতিক মতামত
```

---

## Facebook OSINT

### Facebook সার্চ কৌশল

#### Google Dorking দিয়ে Facebook সার্চ
```
# প্রোফাইল খোঁজা
site:facebook.com "নাম" "Dhaka"
site:facebook.com inurl:profile.php "নাম"

# নির্দিষ্ট কর্মস্থল
site:facebook.com "works at" "company name"

# নির্দিষ্ট শহর
site:facebook.com "lives in" "Dhaka"
site:facebook.com "from" "Chittagong"

# ফোন/ইমেইল দিয়ে
site:facebook.com "@gmail.com" "নাম"
site:facebook.com "01XXXXXXXXX"

# গ্রুপ খোঁজা
site:facebook.com/groups "keyword"

# ইভেন্ট খোঁজা
site:facebook.com/events "keyword"
```

#### Facebook Graph Search বিকল্প
```
Facebook URL Structure:
├── প্রোফাইল: facebook.com/[username]
├── প্রোফাইল ID: facebook.com/profile.php?id=[ID]
├── ছবি: facebook.com/[username]/photos
├── ভিডিও: facebook.com/[username]/videos
├── বন্ধু তালিকা: facebook.com/[username]/friends
├── লাইক করা পেজ: facebook.com/[username]/likes
├── ইভেন্ট: facebook.com/[username]/events
├── গ্রুপ: facebook.com/[username]/groups
└── চেক-ইন: facebook.com/[username]/places_visited
```

#### Facebook ID খোঁজা
```
পদ্ধতি ১: Page Source দেখুন
- প্রোফাইলে যান → View Page Source
- "profile_id" বা "entity_id" খুঁজুন

পদ্ধতি ২: lookup-id.com
- URL দিন, ID পাবেন

পদ্ধতি ৩: Graph API
https://graph.facebook.com/[username]
```

### Facebook OSINT টুলস

| টুল | ব্যবহার |
|-----|---------|
| **Sowsearch** | Facebook প্রোফাইল সার্চ |
| **StalkFace** | Facebook প্রোফাইল বিশ্লেষণ |
| **Who Posted What** | Facebook পোস্ট সার্চ |
| **IntelligenceX** | Facebook ডেটা সার্চ |
| **Social Searcher** | সোশ্যাল মিডিয়া মনিটরিং |

---

## Twitter/X OSINT

### Twitter অ্যাডভান্সড সার্চ

#### সার্চ অপারেটর
```
# বেসিক অপারেটর
from:username          # নির্দিষ্ট ব্যবহারকারীর টুইট
to:username            # নির্দিষ্ট ব্যবহারকারীকে রিপ্লাই
@username              # মেনশন
#hashtag               # হ্যাশট্যাগ

# ফিল্টার
filter:links           # লিঙ্কসহ টুইট
filter:images          # ছবিসহ টুইট
filter:videos          # ভিডিওসহ টুইট
filter:media           # মিডিয়াসহ টুইট
filter:verified        # ভেরিফাইড ইউজার
-filter:retweets       # রিটুইট বাদ
-filter:replies        # রিপ্লাই বাদ

# তারিখ ফিল্টার
since:2024-01-01       # নির্দিষ্ট তারিখের পরে
until:2024-06-01       # নির্দিষ্ট তারিখের আগে

# অবস্থান ফিল্টার
geocode:23.8103,90.4125,10km  # ঢাকার কাছে (lat,long,radius)
near:"Dhaka"           # ঢাকার কাছে
within:15mi            # ১৫ মাইলের মধ্যে

# এনগেজমেন্ট ফিল্টার
min_retweets:100       # কমপক্ষে ১০০ রিটুইট
min_faves:50           # কমপক্ষে ৫০ লাইক
min_replies:10         # কমপক্ষে ১০ রিপ্লাই

# ভাষা
lang:bn                # বাংলা ভাষার টুইট
lang:en                # ইংরেজি ভাষার টুইট
```

#### কম্বাইন্ড সার্চ উদাহরণ
```
# নির্দিষ্ট ব্যক্তির নির্দিষ্ট সময়ের টুইট
from:username since:2024-01-01 until:2024-06-01

# একটি বিষয়ে ঢাকা থেকে টুইট
"keyword" near:"Dhaka" within:50km since:2024-01-01

# নির্দিষ্ট ব্যক্তি ও নির্দিষ্ট বিষয়
from:username "keyword" filter:links

# দুজনের মধ্যে কথোপকথন
from:user1 to:user2 OR from:user2 to:user1

# মুছে ফেলা টুইট খোঁজা (Wayback Machine)
# https://web.archive.org/web/*/twitter.com/username
```

### Twitter OSINT টুলস

```
TweetDeck (x.com/i/tweetdeck):
- রিয়েলটাইম মনিটরিং
- একাধিক কলামে সার্চ
- সেভড সার্চ

Twint (GitHub):
pip install twint
# Twitter API ছাড়াই ডেটা সংগ্রহ

# সব টুইট সংগ্রহ
twint -u username

# কীওয়ার্ড দিয়ে সার্চ
twint -s "keyword" --since 2024-01-01

# CSV-তে সেভ
twint -u username -o output.csv --csv

# ফলোয়ার লিস্ট
twint -u username --followers

# জিওলোকেশন
twint -g="23.8103,90.4125,10km" -s "keyword"
```

---

## LinkedIn OSINT

### LinkedIn সার্চ কৌশল

#### Google Dorking দিয়ে LinkedIn
```
# প্রোফাইল খোঁজা
site:linkedin.com/in/ "নাম" "Bangladesh"
site:linkedin.com/in/ "company name" "title"

# কোম্পানি পেজ
site:linkedin.com/company/ "company name"

# নির্দিষ্ট স্কিল
site:linkedin.com/in/ "OSINT" "Bangladesh"
site:linkedin.com/in/ "penetration testing" "Dhaka"

# ইমেইল খোঁজা
site:linkedin.com "@company.com"
```

#### LinkedIn URL Structure
```
প্রোফাইল: linkedin.com/in/[username]
কোম্পানি: linkedin.com/company/[company]
পোস্ট: linkedin.com/posts/[username]_activity-[ID]
গ্রুপ: linkedin.com/groups/[ID]
ইভেন্ট: linkedin.com/events/[ID]
```

### LinkedIn OSINT টুলস

| টুল | কাজ |
|-----|-----|
| **CrossLinked** | LinkedIn থেকে কর্মী তালিকা সংগ্রহ |
| **linkedin2username** | LinkedIn থেকে ইউজারনেম তৈরি |
| **Raven** | LinkedIn প্রোফাইল বিশ্লেষণ |

```bash
# CrossLinked ব্যবহার
pip install crosslinked
crosslinked -f '{first}.{last}@company.com' "Company Name"

# linkedin2username
python linkedin2username.py -c "Company Name"
```

---

## Instagram OSINT

### Instagram তথ্য সংগ্রহ

#### Google Dorking
```
site:instagram.com "username"
site:instagram.com/p/ "keyword"
site:instagram.com "location name"
```

#### Instagram URL Structure
```
প্রোফাইল: instagram.com/[username]
পোস্ট: instagram.com/p/[CODE]
স্টোরি: instagram.com/stories/[username]
ট্যাগ: instagram.com/explore/tags/[hashtag]
লোকেশন: instagram.com/explore/locations/[ID]
Reel: instagram.com/reel/[CODE]
```

#### Instagram তথ্য পাওয়া
```
# JSON ডেটা পাওয়া
https://www.instagram.com/[username]/?__a=1&__d=dis

# প্রোফাইল ছবি ফুল সাইজ
instadp.com বা instazoom.com ব্যবহার করুন

# স্টোরি দেখা (লগইন ছাড়া)
storiesig.net
insta-stories.online
```

### Instagram OSINT টুলস

```bash
# Instaloader - Instagram ডেটা ডাউনলোড
pip install instaloader

# প্রোফাইলের সব ছবি ডাউনলোড
instaloader [username]

# স্টোরি ডাউনলোড
instaloader --stories [username]

# হ্যাশট্যাগ দিয়ে ডাউনলোড
instaloader "#osint"

# মেটাডেটা সহ ডাউনলোড
instaloader --comments --geotags [username]

# নির্দিষ্ট সময়ের পোস্ট
instaloader --post-filter="date_utc >= datetime(2024,1,1)" [username]
```

```python
# instagram_osint.py
import instaloader

L = instaloader.Instaloader()

# পাবলিক প্রোফাইল তথ্য
profile = instaloader.Profile.from_username(L.context, "username")

print(f"পূর্ণ নাম: {profile.full_name}")
print(f"বায়ো: {profile.biography}")
print(f"ফলোয়ার: {profile.followers}")
print(f"ফলোয়িং: {profile.followees}")
print(f"পোস্ট সংখ্যা: {profile.mediacount}")
print(f"প্রাইভেট: {profile.is_private}")
print(f"ভেরিফাইড: {profile.is_verified}")
print(f"এক্সটার্নাল URL: {profile.external_url}")
print(f"বিজনেস অ্যাকাউন্ট: {profile.is_business_account}")
if profile.is_business_account:
    print(f"বিজনেস ক্যাটেগরি: {profile.business_category_name}")
```

---

## TikTok OSINT

### TikTok তথ্য সংগ্রহ
```
# URL Structure
প্রোফাইল: tiktok.com/@[username]
ভিডিও: tiktok.com/@[username]/video/[ID]
হ্যাশট্যাগ: tiktok.com/tag/[hashtag]
মিউজিক: tiktok.com/music/[name]-[ID]

# Google Dorking
site:tiktok.com "@username"
site:tiktok.com "keyword" "Bangladesh"
```

### TikTok টুলস
```
# TikTok ভিডিও ডাউনলোড
ssstik.io
snaptik.app

# TikTok অ্যানালিটিক্স
tokboard.com
exolyt.com
```

---

## Reddit OSINT

### Reddit সার্চ কৌশল

```
# Reddit সার্চ অপারেটর
author:username        # নির্দিষ্ট ইউজারের পোস্ট
subreddit:name         # নির্দিষ্ট সাবরেডিটে
flair:name             # নির্দিষ্ট ফ্লেয়ার
selftext:keyword       # পোস্ট বডিতে
title:keyword          # পোস্ট টাইটেলে
url:domain.com         # নির্দিষ্ট URL লিঙ্ক

# Google দিয়ে Reddit সার্চ
site:reddit.com "username" OR "keyword"
site:reddit.com/r/bangladesh "keyword"
site:reddit.com/user/username

# Reddit URL Structure
ইউজার: reddit.com/user/[username]
সাবরেডিট: reddit.com/r/[subreddit]
পোস্ট: reddit.com/r/[sub]/comments/[ID]
```

### Reddit OSINT টুলস
```
# Pushshift API (মুছে ফেলা পোস্ট/কমেন্ট)
# camas Reddit Search: camas.unddit.com
# Unddit: unddit.com (মুছে ফেলা কন্টেন্ট দেখা)
# RedditMetis: redditmetis.com (ইউজার বিশ্লেষণ)
# Subreddit Stats: subredditstats.com
```

---

## Telegram OSINT

### Telegram সার্চ কৌশল
```
# Google দিয়ে Telegram সার্চ
site:t.me "keyword"
site:telegram.me "keyword"

# Telegram সার্চ ইঞ্জিন
tgstat.com          # চ্যানেল ও গ্রুপ পরিসংখ্যান
telemetr.io         # Telegram অ্যানালিটিক্স
lyzem.com           # Telegram মেসেজ সার্চ
tgsearch.org        # গ্রুপ ও চ্যানেল সার্চ

# Telegram URL Structure
ইউজার/চ্যানেল: t.me/[username]
গ্রুপ: t.me/joinchat/[invite_hash]
নির্দিষ্ট মেসেজ: t.me/[channel]/[message_id]
```

### Telegram Bot ব্যবহার
```
@SangMataInfo_bot    # ইউজারনেম পরিবর্তন ইতিহাস
@creaborbot          # অ্যাকাউন্ট তৈরির আনুমানিক তারিখ
@getidsbot           # ইউজার/চ্যানেল ID পাওয়া
```

---

## WhatsApp OSINT

### WhatsApp তথ্য সংগ্রহ
```
# ফোন নম্বর দিয়ে WhatsApp চেক
https://wa.me/[phone_number]
# উদাহরণ: https://wa.me/8801XXXXXXXXX

# WhatsApp প্রোফাইল ছবি চেক
# নম্বর সেভ করে WhatsApp-এ দেখুন

# WhatsApp গ্রুপ লিঙ্ক খোঁজা
site:chat.whatsapp.com "keyword"
"chat.whatsapp.com" "keyword"

# WhatsApp Business API
# ব্যবসায়িক তথ্য পাওয়া যায়
```

---

## YouTube OSINT

### YouTube সার্চ কৌশল
```
# অ্যাডভান্সড সার্চ ফিল্টার
Upload date: Last hour/Today/This week/This month/This year
Type: Video/Channel/Playlist
Duration: Under 4 min/4-20 min/Over 20 min
Features: Live/4K/HD/Subtitles/Creative Commons/360°/VR180/3D/HDR/Location/VR

# Google দিয়ে YouTube সার্চ
site:youtube.com "keyword"
site:youtube.com/channel/ "keyword"
site:youtube.com "@channel_name"

# YouTube URL Structure
ভিডিও: youtube.com/watch?v=[VIDEO_ID]
চ্যানেল: youtube.com/channel/[CHANNEL_ID]
চ্যানেল (@): youtube.com/@[handle]
প্লেলিস্ট: youtube.com/playlist?list=[PLAYLIST_ID]
```

### YouTube মেটাডেটা
```
# ভিডিওর পূর্ণ মেটাডেটা
https://www.youtube.com/oembed?url=https://www.youtube.com/watch?v=[ID]&format=json

# থাম্বনেইল ইমেজ
https://img.youtube.com/vi/[VIDEO_ID]/maxresdefault.jpg
https://img.youtube.com/vi/[VIDEO_ID]/hqdefault.jpg
```

### YouTube OSINT টুলস
```
mattw.io/youtube-geofind    # YouTube ভিডিও জিওলোকেশন
citizenevidence.amnestyusa.org  # ভিডিও ভেরিফিকেশন
ytdt.digitalmethods.net     # YouTube ডেটা টুলস
```

---

## সোশ্যাল মিডিয়া মনিটরিং টুলস

### ফ্রি টুলস
| টুল | URL | কাজ |
|-----|-----|-----|
| Social Searcher | social-searcher.com | সোশ্যাল মিডিয়া সার্চ |
| TweetDeck | tweetdeck.twitter.com | Twitter মনিটরিং |
| Google Alerts | google.com/alerts | ওয়েব মনিটরিং |
| Mention | mention.com | ব্র্যান্ড মনিটরিং (ফ্রি টিয়ার) |
| Talkwalker Alerts | talkwalker.com/alerts | Google Alerts বিকল্প |

### পেইড টুলস
| টুল | কাজ |
|-----|-----|
| Maltego | ডেটা ভিজুয়ালাইজেশন ও সম্পর্ক বিশ্লেষণ |
| SpiderFoot | স্বয়ংক্রিয় OSINT সংগ্রহ |
| Social Links | সোশ্যাল মিডিয়া বিশ্লেষণ |
| Babel Street | মাল্টিলিঙ্গুয়াল সোশ্যাল মিডিয়া বিশ্লেষণ |

---

## প্র্যাকটিস ৪: সোশ্যাল মিডিয়া OSINT

### সহজ (Easy) 🟢
```
১. নিজের সোশ্যাল মিডিয়া ফুটপ্রিন্ট চেক করুন:
   - Google-এ: site:facebook.com "আপনার নাম"
   - Google-এ: site:instagram.com "আপনার ইউজারনেম"
   - Google-এ: site:linkedin.com "আপনার নাম"

২. Twitter Advanced Search ব্যবহার করুন:
   - twitter.com/search-advanced এ যান
   - আপনার এলাকার একটি ট্রেন্ডিং টপিক সার্চ করুন

৩. Reddit-এ আপনার ইউজারনেম সার্চ করুন
```

### মাঝারি (Medium) 🟡
```
১. একটি পাবলিক Facebook পেজ বিশ্লেষণ করুন:
   - পেজের সব ট্যাব দেখুন
   - পোস্টের প্যাটার্ন নোট করুন
   - ফলোয়ার/লাইকারদের বিশ্লেষণ

২. Twitter-এ একটি হ্যাশট্যাগ ট্র্যাক করুন:
   - #Bangladesh since:2024-01-01 until:2024-01-31
   - ফলাফল বিশ্লেষণ করুন

৩. LinkedIn-এ একটি কোম্পানির কর্মীদের তালিকা তৈরি করুন:
   - Google Dork: site:linkedin.com "works at" "company"

৪. Instagram-এ Instaloader দিয়ে পাবলিক প্রোফাইল বিশ্লেষণ করুন
```

### কঠিন (Hard) 🔴
```
১. একটি সম্পূর্ণ সোশ্যাল মিডিয়া প্রোফাইল বিশ্লেষণ করুন:
   a. সব প্ল্যাটফর্মে ইউজারনেম সার্চ
   b. পোস্টিং প্যাটার্ন বিশ্লেষণ (সময়, বিষয়)
   c. সম্পর্ক ম্যাপ তৈরি
   d. অবস্থান ইতিহাস বের করুন
   e. একটি সম্পূর্ণ রিপোর্ট তৈরি করুন

২. Python দিয়ে সোশ্যাল মিডিয়া OSINT অটোমেশন:
```

```python
# social_media_osint.py
import requests
import json
from datetime import datetime

class SocialMediaOSINT:
    """সোশ্যাল মিডিয়া OSINT অটোমেশন"""
    
    def __init__(self, username):
        self.username = username
        self.results = {
            'username': username,
            'platforms': {},
            'timestamp': datetime.now().isoformat()
        }
    
    def check_platform(self, platform, url):
        """একটি প্ল্যাটফর্মে ইউজারনেম চেক"""
        try:
            response = requests.get(url, timeout=10, 
                                   headers={'User-Agent': 'Mozilla/5.0'})
            exists = response.status_code == 200
            self.results['platforms'][platform] = {
                'url': url,
                'exists': exists,
                'status_code': response.status_code
            }
            return exists
        except Exception as e:
            self.results['platforms'][platform] = {
                'url': url,
                'exists': False,
                'error': str(e)
            }
            return False
    
    def check_all(self):
        """সব প্ল্যাটফর্মে চেক"""
        platforms = {
            'Twitter': f'https://twitter.com/{self.username}',
            'Instagram': f'https://instagram.com/{self.username}',
            'GitHub': f'https://github.com/{self.username}',
            'Reddit': f'https://reddit.com/user/{self.username}',
            'TikTok': f'https://tiktok.com/@{self.username}',
            'YouTube': f'https://youtube.com/@{self.username}',
            'Pinterest': f'https://pinterest.com/{self.username}',
            'Medium': f'https://medium.com/@{self.username}',
            'Telegram': f'https://t.me/{self.username}',
        }
        
        print(f"\n🔍 '{self.username}' ইউজারনেম চেক করা হচ্ছে...\n")
        
        for platform, url in platforms.items():
            exists = self.check_platform(platform, url)
            status = "✅ পাওয়া গেছে" if exists else "❌ পাওয়া যায়নি"
            print(f"  {platform}: {status} → {url}")
        
        return self.results
    
    def save_report(self, filename=None):
        """রিপোর্ট JSON-এ সেভ"""
        if not filename:
            filename = f"social_osint_{self.username}_{datetime.now().strftime('%Y%m%d')}.json"
        
        with open(filename, 'w', encoding='utf-8') as f:
            json.dump(self.results, f, indent=2, ensure_ascii=False)
        
        print(f"\n📄 রিপোর্ট সেভ হয়েছে: {filename}")

# ব্যবহার
if __name__ == "__main__":
    username = input("ইউজারনেম দিন: ")
    osint = SocialMediaOSINT(username)
    osint.check_all()
    osint.save_report()
```

```
৩. Telegram চ্যানেল মনিটরিং সিস্টেম তৈরি করুন
৪. একাধিক প্ল্যাটফর্মের ডেটা একত্র করে
   Maltego-তে ভিজুয়ালাইজ করুন
```

---

## পরবর্তী অধ্যায়
➡️ [04-Email-OSINT - ইমেইল OSINT](../04-Email-OSINT/README.md)
