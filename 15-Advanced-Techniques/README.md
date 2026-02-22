# ⚡ অ্যাডভান্সড OSINT টেকনিক (Advanced Techniques)

## স্বয়ংক্রিয় OSINT পাইপলাইন

### সম্পূর্ণ OSINT অটোমেশন ফ্রেমওয়ার্ক

```python
# osint_framework.py
"""
সম্পূর্ণ OSINT অটোমেশন ফ্রেমওয়ার্ক
ইনপুট: ডোমেইন, ইমেইল, ফোন, ইউজারনেম, বা IP
আউটপুট: সম্পূর্ণ OSINT রিপোর্ট
"""

import requests
import json
import csv
import socket
import ssl
import hashlib
from datetime import datetime
from concurrent.futures import ThreadPoolExecutor

class OSINTFramework:
    def __init__(self):
        self.results = {
            'timestamp': datetime.now().isoformat(),
            'targets': {},
        }
        self.session = requests.Session()
        self.session.headers.update({
            'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36'
        })
    
    # ===== ডোমেইন মডিউল =====
    def domain_recon(self, domain):
        """ডোমেইন রিকনেসান্স"""
        print(f"\n🌐 ডোমেইন রিকন: {domain}")
        result = {'domain': domain}
        
        # IP Resolution
        try:
            ip = socket.gethostbyname(domain)
            result['ip'] = ip
            print(f"  IP: {ip}")
        except Exception as e:
            result['ip_error'] = str(e)
        
        # HTTP Headers
        try:
            resp = self.session.get(f"https://{domain}", timeout=10)
            result['status'] = resp.status_code
            result['headers'] = dict(resp.headers)
            result['server'] = resp.headers.get('Server', 'Unknown')
            print(f"  Server: {result['server']}")
        except Exception:
            try:
                resp = self.session.get(f"http://{domain}", timeout=10)
                result['status'] = resp.status_code
            except Exception as e:
                result['http_error'] = str(e)
        
        # SSL Certificate
        try:
            ctx = ssl.create_default_context()
            with socket.create_connection((domain, 443), timeout=10) as sock:
                with ctx.wrap_socket(sock, server_hostname=domain) as ssock:
                    cert = ssock.getpeercert()
                    result['ssl'] = {
                        'issuer': dict(x[0] for x in cert['issuer']),
                        'expires': cert.get('notAfter'),
                        'san': [x[1] for x in cert.get('subjectAltName', [])]
                    }
                    print(f"  SSL Expires: {result['ssl']['expires']}")
        except Exception:
            pass
        
        # crt.sh সাবডোমেইন
        try:
            resp = self.session.get(
                f"https://crt.sh/?q=%.{domain}&output=json", timeout=15)
            if resp.status_code == 200:
                certs = resp.json()
                subdomains = set()
                for cert in certs:
                    name = cert.get('name_value', '')
                    for sub in name.split('\n'):
                        sub = sub.strip()
                        if sub and '*' not in sub:
                            subdomains.add(sub)
                result['subdomains'] = sorted(subdomains)
                print(f"  সাবডোমেইন: {len(subdomains)}টি পাওয়া গেছে")
        except Exception:
            pass
        
        self.results['targets'][f'domain_{domain}'] = result
        return result
    
    # ===== ইমেইল মডিউল =====
    def email_recon(self, email):
        """ইমেইল রিকনেসান্স"""
        print(f"\n📧 ইমেইল রিকন: {email}")
        result = {'email': email}
        
        domain = email.split('@')[1]
        result['domain'] = domain
        
        # Gravatar
        email_hash = hashlib.md5(email.lower().strip().encode()).hexdigest()
        gravatar_url = f"https://www.gravatar.com/avatar/{email_hash}?d=404"
        try:
            resp = self.session.get(gravatar_url, timeout=10)
            result['gravatar'] = resp.status_code == 200
            if result['gravatar']:
                result['gravatar_url'] = f"https://www.gravatar.com/avatar/{email_hash}"
                print(f"  Gravatar: পাওয়া গেছে")
        except Exception:
            pass
        
        # HIBP (API কী প্রয়োজন)
        result['hibp_check'] = f"https://haveibeenpwned.com/account/{email}"
        
        # Google Dorks তৈরি
        result['dorks'] = [
            f'"{email}"',
            f'"{email}" site:facebook.com',
            f'"{email}" site:linkedin.com',
            f'"{email}" filetype:pdf',
        ]
        
        self.results['targets'][f'email_{email}'] = result
        return result
    
    # ===== ইউজারনেম মডিউল =====
    def username_recon(self, username):
        """ইউজারনেম রিকনেসান্স"""
        print(f"\n👤 ইউজারনেম রিকন: {username}")
        result = {'username': username, 'found': [], 'not_found': []}
        
        platforms = {
            'GitHub': f'https://github.com/{username}',
            'Twitter': f'https://twitter.com/{username}',
            'Reddit': f'https://www.reddit.com/user/{username}',
            'Instagram': f'https://instagram.com/{username}',
            'GitLab': f'https://gitlab.com/{username}',
            'Keybase': f'https://keybase.io/{username}',
            'Medium': f'https://medium.com/@{username}',
        }
        
        def check(platform_url):
            platform, url = platform_url
            try:
                resp = self.session.get(url, timeout=10, allow_redirects=True)
                return (platform, url, resp.status_code == 200)
            except Exception:
                return (platform, url, False)
        
        with ThreadPoolExecutor(max_workers=5) as executor:
            futures = executor.map(check, platforms.items())
            for platform, url, found in futures:
                if found:
                    result['found'].append({'platform': platform, 'url': url})
                    print(f"  ✅ {platform}: {url}")
                else:
                    result['not_found'].append(platform)
        
        print(f"  📊 {len(result['found'])} পাওয়া গেছে, {len(result['not_found'])} পাওয়া যায়নি")
        
        self.results['targets'][f'username_{username}'] = result
        return result
    
    # ===== রিপোর্ট =====
    def generate_report(self, filename=None):
        """JSON রিপোর্ট তৈরি"""
        if not filename:
            filename = f"osint_report_{datetime.now().strftime('%Y%m%d_%H%M%S')}.json"
        
        with open(filename, 'w', encoding='utf-8') as f:
            json.dump(self.results, f, indent=2, ensure_ascii=False, default=str)
        
        print(f"\n{'='*50}")
        print(f"📄 রিপোর্ট সেভ হয়েছে: {filename}")
        print(f"   টার্গেট সংখ্যা: {len(self.results['targets'])}")
        return filename

# ব্যবহার
if __name__ == "__main__":
    osint = OSINTFramework()
    
    print("=" * 50)
    print("🔍 OSINT ফ্রেমওয়ার্ক")
    print("=" * 50)
    
    target_type = input("\nটার্গেট টাইপ (domain/email/username/all): ").strip()
    
    if target_type == "domain":
        domain = input("ডোমেইন: ").strip()
        osint.domain_recon(domain)
    elif target_type == "email":
        email = input("ইমেইল: ").strip()
        osint.email_recon(email)
    elif target_type == "username":
        username = input("ইউজারনেম: ").strip()
        osint.username_recon(username)
    elif target_type == "all":
        domain = input("ডোমেইন: ").strip()
        email = input("ইমেইল: ").strip()
        username = input("ইউজারনেম: ").strip()
        if domain: osint.domain_recon(domain)
        if email: osint.email_recon(email)
        if username: osint.username_recon(username)
    
    osint.generate_report()
```

---

## OSINT ডেটা ভিজুয়ালাইজেশন

### Gephi দিয়ে নেটওয়ার্ক গ্রাফ
```
Gephi (gephi.org):
- ওপেন সোর্স গ্রাফ ভিজুয়ালাইজেশন
- নোড ও এজ ভিত্তিক
- সম্পর্ক ম্যাপ তৈরি

ব্যবহার:
১. CSV/JSON থেকে ডেটা ইমপোর্ট
২. Nodes: ব্যক্তি, অ্যাকাউন্ট, ইমেইল, ফোন
৩. Edges: সম্পর্ক (বন্ধু, সহকর্মী, পরিবার)
৪. Layout অ্যালগরিদম প্রয়োগ
৫. ভিজুয়ালাইজেশন এক্সপোর্ট
```

### Python দিয়ে ভিজুয়ালাইজেশন
```python
# osint_visualization.py
import networkx as nx
import matplotlib.pyplot as plt
import json

def create_osint_graph(data_file):
    """OSINT ডেটা থেকে গ্রাফ তৈরি"""
    G = nx.Graph()
    
    # উদাহরণ ডেটা
    # কেন্দ্রীয় টার্গেট
    G.add_node("Target", type="person", color="red")
    
    # সোশ্যাল মিডিয়া
    platforms = ["Facebook", "Twitter", "LinkedIn", "Instagram"]
    for p in platforms:
        G.add_node(p, type="platform", color="blue")
        G.add_edge("Target", p, relation="account")
    
    # ইমেইল
    emails = ["target@gmail.com", "target@company.com"]
    for e in emails:
        G.add_node(e, type="email", color="green")
        G.add_edge("Target", e, relation="email")
    
    # সম্পর্ক
    connections = [("Person A", "বন্ধু"), ("Person B", "সহকর্মী")]
    for name, rel in connections:
        G.add_node(name, type="person", color="orange")
        G.add_edge("Target", name, relation=rel)
    
    # ভিজুয়ালাইজ
    plt.figure(figsize=(12, 8))
    pos = nx.spring_layout(G, k=2)
    
    colors = [G.nodes[n].get('color', 'gray') for n in G.nodes()]
    
    nx.draw(G, pos, with_labels=True, node_color=colors,
            node_size=2000, font_size=8, font_weight='bold',
            edge_color='gray', width=1.5)
    
    # এজ লেবেল
    edge_labels = nx.get_edge_attributes(G, 'relation')
    nx.draw_networkx_edge_labels(G, pos, edge_labels, font_size=7)
    
    plt.title("OSINT সম্পর্ক গ্রাফ")
    plt.savefig("osint_graph.png", dpi=150, bbox_inches='tight')
    plt.show()
    print("✅ গ্রাফ সেভ: osint_graph.png")

if __name__ == "__main__":
    create_osint_graph(None)
```

---

## Sock Puppet অ্যাডভান্সড টেকনিক

```
উন্নত সক পাপেট তৈরি:

১. পরিচয় তৈরি:
   - FakeNameGenerator.com দিয়ে পূর্ণ পরিচয়
   - thispersondoesnotexist.com দিয়ে ছবি
   - ব্যাকস্টোরি তৈরি (পেশা, শিক্ষা, শখ)

২. যোগাযোগ সেটআপ:
   - ProtonMail দিয়ে ইমেইল
   - TextNow/Google Voice দিয়ে ফোন নম্বর
   - VPN সবসময় ব্যবহার

৩. অ্যাকাউন্ট পরিপক্ব করা (Aging):
   - ধীরে ধীরে কার্যকলাপ বাড়ান
   - পোস্ট, লাইক, কমেন্ট করুন
   - বন্ধু/ফলোয়ার বাড়ান
   - ৩০+ দিন পুরানো করুন গবেষণায় ব্যবহারের আগে

৪. OPSEC নিয়মাবলী:
   - আসল অ্যাকাউন্ট থেকে সম্পূর্ণ আলাদা
   - আলাদা ব্রাউজার/VM
   - আলাদা VPN সার্ভার
   - কখনও আসল তথ্য মিশাবেন না
   - কুকিজ/ক্যাশ নিয়মিত পরিষ্কার
```

---

## API-ভিত্তিক OSINT

```python
# api_osint.py
"""
বিভিন্ন OSINT API ব্যবহার
API কী প্রয়োজন - নিজের কী ব্যবহার করুন
"""

import requests
import os

class APICollection:
    """OSINT API সংগ্রহ"""
    
    def __init__(self):
        # API কী গুলো এনভায়রনমেন্ট ভেরিয়েবল থেকে লোড
        self.keys = {
            'shodan': os.getenv('SHODAN_API_KEY', ''),
            'hunter': os.getenv('HUNTER_API_KEY', ''),
            'virustotal': os.getenv('VT_API_KEY', ''),
            'ipinfo': os.getenv('IPINFO_TOKEN', ''),
        }
    
    def shodan_host(self, ip):
        """Shodan হোস্ট তথ্য"""
        if not self.keys['shodan']:
            return {"error": "Shodan API কী নেই"}
        url = f"https://api.shodan.io/shodan/host/{ip}?key={self.keys['shodan']}"
        return requests.get(url).json()
    
    def hunter_domain(self, domain):
        """Hunter.io ডোমেইন সার্চ"""
        if not self.keys['hunter']:
            return {"error": "Hunter API কী নেই"}
        url = f"https://api.hunter.io/v2/domain-search?domain={domain}&api_key={self.keys['hunter']}"
        return requests.get(url).json()
    
    def virustotal_url(self, url_to_scan):
        """VirusTotal URL স্ক্যান"""
        if not self.keys['virustotal']:
            return {"error": "VirusTotal API কী নেই"}
        headers = {"x-apikey": self.keys['virustotal']}
        # URL ID তৈরি
        import base64
        url_id = base64.urlsafe_b64encode(url_to_scan.encode()).decode().strip("=")
        api_url = f"https://www.virustotal.com/api/v3/urls/{url_id}"
        return requests.get(api_url, headers=headers).json()
    
    def ipinfo_lookup(self, ip):
        """IPinfo লুকআপ"""
        token = f"?token={self.keys['ipinfo']}" if self.keys['ipinfo'] else ""
        url = f"https://ipinfo.io/{ip}/json{token}"
        return requests.get(url).json()

# ফ্রি API (কী ছাড়া)
def free_apis():
    """ফ্রি OSINT API উদাহরণ"""
    
    # IP-API (ফ্রি, কী প্রয়োজন নেই)
    ip = "8.8.8.8"
    resp = requests.get(f"http://ip-api.com/json/{ip}")
    print(f"IP-API: {resp.json()}")
    
    # crt.sh (সার্টিফিকেট)
    domain = "example.com"
    resp = requests.get(f"https://crt.sh/?q={domain}&output=json")
    print(f"crt.sh: {len(resp.json())} certificates")
    
    # URLhaus (ম্যালওয়্যার URL)
    resp = requests.post("https://urlhaus-api.abuse.ch/v1/url/",
                        data={"url": "https://example.com"})
    print(f"URLhaus: {resp.json()}")
```

---

## ওয়েব স্ক্র্যাপিং টেকনিক

```python
# web_scraping_osint.py
"""
OSINT-এর জন্য ওয়েব স্ক্র্যাপিং
সতর্কতা: robots.txt ও TOS মেনে চলুন
"""

import requests
from bs4 import BeautifulSoup
import re

class OSINTScraper:
    def __init__(self):
        self.session = requests.Session()
        self.session.headers.update({
            'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64)'
        })
    
    def extract_emails(self, url):
        """ওয়েবপেজ থেকে ইমেইল এক্সট্র্যাক্ট"""
        try:
            resp = self.session.get(url, timeout=10)
            # ইমেইল রেজেক্স
            emails = set(re.findall(
                r'[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}',
                resp.text
            ))
            return emails
        except Exception as e:
            return set()
    
    def extract_links(self, url):
        """ওয়েবপেজ থেকে লিঙ্ক এক্সট্র্যাক্ট"""
        try:
            resp = self.session.get(url, timeout=10)
            soup = BeautifulSoup(resp.text, 'html.parser')
            links = set()
            for a in soup.find_all('a', href=True):
                links.add(a['href'])
            return links
        except Exception:
            return set()
    
    def extract_social_media(self, url):
        """সোশ্যাল মিডিয়া লিঙ্ক এক্সট্র্যাক্ট"""
        social_patterns = {
            'facebook': r'facebook\.com/[\w.]+',
            'twitter': r'twitter\.com/[\w]+',
            'linkedin': r'linkedin\.com/in/[\w-]+',
            'instagram': r'instagram\.com/[\w.]+',
            'youtube': r'youtube\.com/[@\w]+',
            'github': r'github\.com/[\w-]+',
        }
        
        try:
            resp = self.session.get(url, timeout=10)
            found = {}
            for platform, pattern in social_patterns.items():
                matches = re.findall(pattern, resp.text)
                if matches:
                    found[platform] = list(set(matches))
            return found
        except Exception:
            return {}
    
    def extract_phone_numbers(self, url):
        """ফোন নম্বর এক্সট্র্যাক্ট"""
        try:
            resp = self.session.get(url, timeout=10)
            # বাংলাদেশি ফোন নম্বর
            bd_phones = set(re.findall(
                r'(?:\+?880|0)1[3-9]\d{8}', resp.text
            ))
            # সাধারণ ফোন নম্বর
            general = set(re.findall(
                r'\+?\d{1,4}[\s-]?\(?\d{1,3}\)?[\s-]?\d{3,4}[\s-]?\d{3,4}',
                resp.text
            ))
            return {'bd_phones': bd_phones, 'general': general}
        except Exception:
            return {}

# ব্যবহার
if __name__ == "__main__":
    scraper = OSINTScraper()
    url = input("URL দিন: ")
    
    print(f"\n📧 ইমেইল: {scraper.extract_emails(url)}")
    print(f"📱 সোশ্যাল মিডিয়া: {scraper.extract_social_media(url)}")
    print(f"📞 ফোন: {scraper.extract_phone_numbers(url)}")
```

---

## প্র্যাকটিস ১৫: অ্যাডভান্সড টেকনিক

### সহজ (Easy) 🟢
```
১. osint_framework.py চালান একটি ডোমেইন দিয়ে
২. free_apis() ফাংশন দিয়ে ফ্রি API ব্যবহার করুন
৩. web_scraping_osint.py দিয়ে একটি ওয়েবসাইট স্ক্র্যাপ করুন
```

### মাঝারি (Medium) 🟡
```
১. osint_framework.py-তে নতুন মডিউল যোগ করুন:
   - ফোন নম্বর মডিউল
   - IP মডিউল
২. API কী সেটআপ করুন (Shodan, Hunter, VirusTotal)
৩. osint_visualization.py দিয়ে গ্রাফ তৈরি করুন
```

### কঠিন (Hard) 🔴
```
১. সম্পূর্ণ OSINT অটোমেশন সিস্টেম তৈরি:
   - ওয়েব ইন্টারফেস (Flask/Django)
   - সব মডিউল ইন্টিগ্রেশন
   - স্বয়ংক্রিয় রিপোর্ট জেনারেশন
   - ডেটাবেস (SQLite/PostgreSQL)
   - API ইন্টিগ্রেশন
   - ভিজুয়ালাইজেশন ড্যাশবোর্ড
   
২. OSINT বট তৈরি (Telegram/Discord):
   - কমান্ড-ভিত্তিক OSINT সার্চ
   - /domain, /email, /username, /ip কমান্ড
   - স্বয়ংক্রিয় রিপোর্ট ডেলিভারি
```

---

## পরবর্তী অধ্যায়
➡️ [16-OPSEC - অপারেশনাল সিকিউরিটি](../16-OPSEC/README.md)
