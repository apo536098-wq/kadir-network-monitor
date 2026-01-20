[requirements.txt](https://github.com/user-attachments/files/24751773/requirements.txt)# kadir-network-monitor
"Python ve Flask tabanlı, gerçek zamanlı ağ izleme ve cihaz durum takip sistemi. ICMP protokolü ile ağdaki cihazların uptime durumlarını anlık olarak raporlar."

[README.md](https://github.com/user-attachments/files/24751767/README.md)
# 🌐 Kadir Network Monitor

Bu proje, yerel veya uzak ağdaki cihazların durumunu anlık olarak izleyen web tabanlı bir dashboard'dur. 

### ✨ Özellikler
- **Gerçek Zamanlı Takip:** ICMP paketleri ile cihazların aktifliğini ölçer.
- **Modern UI:** Karanlık mod ve mobil uyumlu şık kart tasarımı.
- **Otomatik Yenileme:** Her 30 saniyede bir durumu günceller.
- **Hızlı Teşhis:** Erişilemeyen cihazları kırmızı renk ile anında raporlar.

### 🛠 Kurulum ve Kullanım
1. Projeyi indirin: `git clone https://github.com/Kadir/network-monitor.git`
2. Kütüphaneleri yükleyin: `pip install -r requirements.txt`
3. Çalıştırın: `python app.py`
4. Tarayıcıdan giriş yapın: `http://localhost:5000`


[Uploading reqflaskuirements.txt…]()


5. [app.py](https://github.com/user-attachments/files/24751772/app.py)
from flask import Flask, render_template_string
import os, platform, subprocess

app = Flask(__name__)

# İzlenecek cihazlar (Buraya istediğin IP'yi ekleyebilirsin)
DEVICES = [
    {"name": "Google DNS", "ip": "8.8.8.8"},
    {"name": "Local Gateway", "ip": "192.168.1.1"},
    {"name": "Cloudflare", "ip": "1.1.1.1"}
]

def ping(host):
    param = '-n' if platform.system().lower() == 'windows' else '-c'
    command = ['ping', param, '1', host]
    return subprocess.call(command, stdout=subprocess.DEVNULL, stderr=subprocess.STDOUT) == 0

HTML = """
<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <title>Kadir NetMonitor</title>
    <meta http-equiv="refresh" content="30">
    <style>
        body { font-family: 'Segoe UI', sans-serif; background: #0f172a; color: #f8fafc; display: flex; flex-direction: column; align-items: center; padding-top: 50px; }
        .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 20px; width: 80%; }
        .card { background: #1e293b; padding: 25px; border-radius: 15px; text-align: center; box-shadow: 0 4px 6px -1px rgba(0,0,0,0.1); border-top: 8px solid; transition: 0.3s; }
        .card:hover { transform: translateY(-5px); }
        .online { border-color: #22c55e; }
        .offline { border-color: #ef4444; }
        h1 { margin-bottom: 30px; color: #38bdf8; font-size: 2.5rem; }
        .status { font-weight: bold; font-size: 1.2rem; }
    </style>
</head>
<body>
    <h1>Ağ İzleme Paneli</h1>
    <div class="grid">
        {% for d in results %}
        <div class="card {{ 'online' if d.status == 'AKTİF' else 'offline' }}">
            <h3>{{ d.name }}</h3>
            <p>{{ d.ip }}</p>
            <div class="status">{{ d.status }}</div>
        </div>
        {% endfor %}
    </div>
</body>
</html>
"""

@app.route('/')
def home():
    results = []
    for d in DEVICES:
        s = "AKTİF" if ping(d.ip) else "ERİŞİLEMİYOR"
        results.append({**d, "status": s})
    return render_template_string(HTML, results=results)

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
