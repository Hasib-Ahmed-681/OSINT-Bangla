# 🖼️ ইমেজ/ছবি OSINT (Image OSINT)

## ইমেজ OSINT কী?

ছবি থেকে তথ্য বের করার প্রক্রিয়া - রিভার্স ইমেজ সার্চ, মেটাডেটা (EXIF) বিশ্লেষণ, জিওলোকেশন এবং ফরেনসিক বিশ্লেষণ।

```
ছবি থেকে পাওয়া যায়:
├── মেটাডেটা / EXIF ডেটা
│   ├── ক্যামেরা মডেল
│   ├── তারিখ ও সময়
│   ├── GPS কোঅর্ডিনেট (অবস্থান)
│   ├── সফটওয়্যার (এডিটিং টুল)
│   └── রেজোলিউশন ও সেটিংস
├── রিভার্স ইমেজ সার্চ
│   ├── একই ছবি কোথায় ব্যবহৃত
│   ├── ছবির মূল উৎস
│   └── উচ্চতর রেজোলিউশনের কপি
├── মুখ চিনে নেওয়া (Face Recognition)
├── ভিজুয়াল ক্লু (ল্যান্ডমার্ক, সাইন, ভাষা)
└── ম্যানিপুলেশন শনাক্তকরণ
```

---

## রিভার্স ইমেজ সার্চ

### ১. Google Images
```
URL: https://images.google.com

পদ্ধতি:
- ক্যামেরা আইকনে ক্লিক → ছবি আপলোড বা URL দিন
- অথবা ছবিতে রাইট-ক্লিক → "Search image with Google"

শক্তি: বিশাল ইনডেক্স, ওয়েবসাইট সোর্স খোঁজায় ভালো
দুর্বলতা: ফেসিয়াল রিকগনিশন নেই
```

### ২. Yandex Images (সবচেয়ে শক্তিশালী)
```
URL: https://yandex.com/images/

পদ্ধতি:
- ক্যামেরা আইকনে ক্লিক → ছবি আপলোড

শক্তি: 
- মুখ চিনতে সবচেয়ে ভালো
- রাশিয়ান/পূর্ব ইউরোপীয় কন্টেন্টে অসাধারণ
- ছবির সামান্য পরিবর্তনও ধরতে পারে
- ক্রপ করা/ঘোরানো ছবিও খুঁজে পায়

দুর্বলতা: সাম্প্রতিক ইনডেক্সিং ধীর হতে পারে
```

### ৩. TinEye
```
URL: https://tineye.com

শক্তি:
- ৭০+ বিলিয়ন ইনডেক্সড ছবি
- সবচেয়ে পুরানো কপি খুঁজে দেয়
- ম্যানিপুলেটেড ছবিও ম্যাচ করে
- API আছে
- Sort by "Oldest" → মূল উৎস খোঁজা
```

### ৪. Bing Visual Search
```
URL: https://www.bing.com/images

শক্তি:
- Microsoft-এর AI ব্যবহার করে
- প্রোডাক্ট শনাক্তকরণে ভালো
```

### ৫. অন্যান্য রিভার্স ইমেজ সার্চ

| টুল | URL | বিবরণ |
|-----|-----|-------|
| **PimEyes** | pimeyes.com | মুখ চিনে সার্চ (পেইড) |
| **FaceCheck.ID** | facecheck.id | মুখ দিয়ে সোশ্যাল মিডিয়া সার্চ |
| **Baidu Images** | image.baidu.com | চীনা কন্টেন্টে শক্তিশালী |
| **Karma Decay** | karmadecay.com | Reddit-এ রিপোস্ট খোঁজা |
| **SauceNAO** | saucenao.com | অ্যানিমে/আর্ট সোর্স খোঁজা |
| **IQDB** | iqdb.org | অ্যানিমে/ম্যাঙ্গা সোর্স |

### সব সার্চ ইঞ্জিনে একসাথে সার্চ
```
# Search4faces.com - মুখ দিয়ে সোশ্যাল মিডিয়া সার্চ
# Lenso.ai - AI-চালিত রিভার্স ইমেজ সার্চ
```

---

## EXIF ডেটা বিশ্লেষণ

### EXIF কী?
EXIF (Exchangeable Image File Format) হলো ছবির সাথে সংরক্ষিত মেটাডেটা।

```
EXIF-এ থাকতে পারে:
├── ক্যামেরা তথ্য
│   ├── Make (নির্মাতা: Canon, Nikon, Samsung)
│   ├── Model (মডেল: iPhone 15, Galaxy S24)
│   ├── Lens (লেন্স তথ্য)
│   ├── Focal Length (ফোকাল লেন্থ)
│   ├── Aperture (এপার্চার)
│   ├── Shutter Speed (শাটার স্পিড)
│   └── ISO
├── সময় তথ্য
│   ├── Date/Time Original (তোলার তারিখ ও সময়)
│   ├── Date/Time Digitized
│   └── Date/Time Modified
├── GPS তথ্য 🎯
│   ├── Latitude (অক্ষাংশ)
│   ├── Longitude (দ্রাঘিমাংশ)
│   ├── Altitude (উচ্চতা)
│   └── GPS Timestamp
├── সফটওয়্যার
│   ├── Software (এডিটিং সফটওয়্যার)
│   ├── Creator Tool
│   └── Thumbnail
└── অন্যান্য
    ├── Image Description
    ├── Copyright
    ├── Author
    └── Comments
```

### EXIF বের করার টুলস

#### ExifTool (সবচেয়ে শক্তিশালী)
```bash
# ইনস্টল
# Windows: https://exiftool.org থেকে ডাউনলোড
# Linux: sudo apt install libimage-exiftool-perl
# macOS: brew install exiftool

# সব মেটাডেটা দেখা
exiftool image.jpg

# শুধু GPS তথ্য
exiftool -gpslatitude -gpslongitude image.jpg

# শুধু ক্যামেরা তথ্য
exiftool -make -model -datetime image.jpg

# সব ছবির মেটাডেটা (ফোল্ডার)
exiftool /path/to/folder/

# মেটাডেটা মুছে ফেলা
exiftool -all= image.jpg

# CSV আউটপুট
exiftool -csv *.jpg > metadata.csv

# JSON আউটপুট
exiftool -json image.jpg
```

#### Python দিয়ে EXIF
```python
# exif_analysis.py
from PIL import Image
from PIL.ExifTags import TAGS, GPSTAGS
import json

def get_exif_data(image_path):
    """ছবি থেকে EXIF ডেটা বের করা"""
    image = Image.open(image_path)
    exif_data = {}
    
    info = image._getexif()
    if info is None:
        print("❌ কোন EXIF ডেটা নেই!")
        return None
    
    for tag_id, value in info.items():
        tag = TAGS.get(tag_id, tag_id)
        
        if tag == 'GPSInfo':
            gps_data = {}
            for gps_tag_id, gps_value in value.items():
                gps_tag = GPSTAGS.get(gps_tag_id, gps_tag_id)
                gps_data[gps_tag] = gps_value
            exif_data['GPSInfo'] = gps_data
        else:
            exif_data[tag] = value
    
    return exif_data

def get_coordinates(exif_data):
    """GPS কোঅর্ডিনেট বের করা"""
    if 'GPSInfo' not in exif_data:
        return None
    
    gps = exif_data['GPSInfo']
    
    def convert_to_degrees(value):
        d = float(value[0])
        m = float(value[1])
        s = float(value[2])
        return d + (m / 60.0) + (s / 3600.0)
    
    try:
        lat = convert_to_degrees(gps['GPSLatitude'])
        if gps['GPSLatitudeRef'] == 'S':
            lat = -lat
        
        lon = convert_to_degrees(gps['GPSLongitude'])
        if gps['GPSLongitudeRef'] == 'W':
            lon = -lon
        
        return (lat, lon)
    except Exception:
        return None

def analyze_image(image_path):
    """ছবি বিশ্লেষণ"""
    print(f"\n🖼️ ছবি বিশ্লেষণ: {image_path}\n")
    
    exif = get_exif_data(image_path)
    if not exif:
        return
    
    # ক্যামেরা তথ্য
    print("📷 ক্যামেরা তথ্য:")
    for key in ['Make', 'Model', 'LensModel', 'Software']:
        if key in exif:
            print(f"  {key}: {exif[key]}")
    
    # তারিখ ও সময়
    print("\n📅 সময় তথ্য:")
    for key in ['DateTime', 'DateTimeOriginal', 'DateTimeDigitized']:
        if key in exif:
            print(f"  {key}: {exif[key]}")
    
    # GPS তথ্য
    coords = get_coordinates(exif)
    if coords:
        lat, lon = coords
        print(f"\n📍 GPS অবস্থান:")
        print(f"  অক্ষাংশ: {lat}")
        print(f"  দ্রাঘিমাংশ: {lon}")
        print(f"  Google Maps: https://www.google.com/maps?q={lat},{lon}")
        print(f"  OpenStreetMap: https://www.openstreetmap.org/?mlat={lat}&mlon={lon}")
    else:
        print("\n📍 GPS তথ্য নেই")
    
    # ছবির মাত্রা
    img = Image.open(image_path)
    print(f"\n📐 মাত্রা: {img.size[0]}x{img.size[1]} pixels")
    print(f"  ফরম্যাট: {img.format}")

# ব্যবহার
if __name__ == "__main__":
    path = input("ছবির পাথ দিন: ")
    analyze_image(path)
```

### অনলাইন EXIF টুলস
```
- exifdata.com - EXIF ভিউয়ার
- pic2map.com - ছবি থেকে মানচিত্র
- jimpl.com - মেটাডেটা এক্সট্র্যাক্টর
- fotoforensics.com - ফটো ফরেনসিক্স
- exif.regex.info/exif.cgi - EXIF ভিউয়ার
```

---

## ছবি ফরেনসিক্স

### ছবি ম্যানিপুলেশন শনাক্তকরণ

```
এডিটেড/ফেক ছবি শনাক্তের উপায়:

১. ELA (Error Level Analysis)
   - ছবির কম্প্রেশন লেভেল বিশ্লেষণ
   - এডিটেড অংশ ভিন্ন ELA দেখায়
   - FotoForensics.com দিয়ে চেক

২. মেটাডেটা অসামঞ্জস্যতা
   - তৈরির তারিখ ও সংশোধনের তারিখ ভিন্ন
   - সফটওয়্যার ফিল্ডে এডিটিং টুলের নাম

৩. ক্লোন ডিটেকশন
   - ছবির কোনো অংশ কপি-পেস্ট হয়েছে কি না

৪. JPEG কোয়ালিটি বিশ্লেষণ
   - একাধিক বার সেভ করলে কোয়ালিটি কমে

৫. ছায়া ও আলো বিশ্লেষণ
   - অসামঞ্জস্যপূর্ণ ছায়া বা আলোর দিক
```

### ফরেনসিক টুলস
```
- fotoforensics.com - ELA, মেটাডেটা, JPEG বিশ্লেষণ
- forensically.com - ব্রাউজার-ভিত্তিক ছবি ফরেনসিক্স
- imageforensic.org - ছবি বিশ্লেষণ
- 29a.ch/photo-forensics - কম্প্রেশন গোস্ট
- ghiro.readthedocs.io - ওপেন সোর্স ইমেজ ফরেনসিক্স
```

---

## AI-জেনারেটেড ছবি শনাক্তকরণ

```
AI-তৈরি ছবি শনাক্তের টুলস:
- hivemoderation.com/ai-generated-content-detection
- illuminarty.ai - AI ছবি ডিটেক্টর
- aiornot.com - AI না রিয়েল চেক
- isitai.com - AI ইমেজ ডিটেক্টর

AI ছবির লক্ষণ:
├── অস্বাভাবিক কান বা গহনা
├── ব্যাকগ্রাউন্ডে অসামঞ্জস্যতা
├── বিকৃত হাত/আঙুল
├── অপ্রাকৃতিক টেক্সচার
├── সিমেট্রিক ত্রুটি
└── টেক্সটে ভুল
```

---

## প্র্যাকটিস ১০: ইমেজ OSINT

### সহজ (Easy) 🟢
```
১. নিজের ফোনে তোলা ছবির EXIF চেক করুন
   (exifdata.com বা ExifTool ব্যবহার করে)
২. একটি ছবি দিয়ে Google রিভার্স ইমেজ সার্চ করুন
৩. একই ছবি Yandex ও TinEye-তে সার্চ করুন ও তুলনা করুন
৪. fotoforensics.com এ একটি ছবি আপলোড করুন
```

### মাঝারি (Medium) 🟡
```
১. ৫টি ভিন্ন ছবিতে ExifTool চালান ও তুলনা করুন
২. GPS সহ একটি ছবি থেকে অবস্থান বের করুন
৩. exif_analysis.py স্ক্রিপ্ট চালান
৪. একটি AI-তৈরি ছবি ও রিয়েল ছবি তুলনা করুন
৫. ফটো ফরেনসিক্স (ELA) ব্যবহার করুন
```

### কঠিন (Hard) 🔴
```
১. রিভার্স ইমেজ সার্চ চ্যালেঞ্জ:
   - Geoguessr (geoguessr.com) খেলুন
   - ছবি থেকে শুধু ভিজুয়াল ক্লু দিয়ে অবস্থান বের করুন

২. একটি ব্যাচ EXIF এক্সট্র্যাক্টর তৈরি করুন:
   - ফোল্ডারের সব ছবি স্ক্যান
   - GPS তথ্য ম্যাপে প্লট
   - CSV রিপোর্ট তৈরি
   
৩. ছবি ভেরিফিকেশন ওয়ার্কফ্লো তৈরি করুন:
   - রিভার্স ইমেজ সার্চ (৩+ সার্চ ইঞ্জিন)
   - EXIF বিশ্লেষণ
   - ELA বিশ্লেষণ
   - AI ডিটেকশন
   - ভেরিফিকেশন রিপোর্ট
```

---

## পরবর্তী অধ্যায়
➡️ [10-Geolocation-OSINT - জিওলোকেশন OSINT](../10-Geolocation-OSINT/README.md)
