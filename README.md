markdown# 🌟 Daily Horoscopes API

A simple and fast REST API that provides **daily horoscope readings for all 12 zodiac signs (in Turkish)**.  
Perfect for apps, websites, bots, and automation tools. Easy to integrate and reliable for daily usage.

---

## 🌐 Base URL
```
https://stockholm.keremiyo.com/webhook/burc-api
```

---

## 🔥 How to Fetch Data

Use any HTTP client (cURL, JavaScript `fetch`, Python `requests`, PHP, etc.).

### JavaScript (Fetch)
```javascript
fetch("https://stockholm.keremiyo.com/webhook/burc-api")
  .then(res => res.json())
  .then(data => console.log(data))
  .catch(err => console.error(err));
```

### cURL
```bash
curl https://stockholm.keremiyo.com/webhook/burc-api
```

### Python (requests)
```python
import requests
r = requests.get("https://stockholm.keremiyo.com/webhook/burc-api")
print(r.json())
```

### PHP (file_get_contents)
```php
<?php
$json = file_get_contents('https://stockholm.keremiyo.com/webhook/burc-api');
$data = json_decode($json, true);
print_r($data);
?>
```

---

## 📦 Response Format
```json
{
  "success": true,
  "count": 12,
  "data": [
    {
      "burc": "Koç",
      "tarih": "22 Kasım 2025, Cumartesi",
      "yorum": "Günlük yorum burada..."
    }
  ],
  "debug": { 
    "totalRows": 12, 
    "firstRow": "Koç", 
    "isHeaderSkipped": false 
  }
}
```

### Fields

- **success** — boolean, request status
- **count** — integer, number of signs returned (usually 12)
- **data** — array of horoscope objects with `burc`, `tarih`, `yorum`
- **debug** — optional debugging information

---

## 💡 Quick Usage Tips

- Cache the response server-side and refresh once per day to reduce requests.
- To get a single sign client-side, filter the `data` array by `burc` (e.g. "Koç").
- Map Turkish `burc` names to your app labels/icons if you need English or localized names.

### Example: Get only "Koç" (JavaScript)
```javascript
fetch("https://stockholm.keremiyo.com/webhook/burc-api")
  .then(r => r.json())
  .then(json => {
    const koc = json.data.find(x => x.burc === 'Koç');
    console.log(koc);
  });
```

---

## ⚙️ No API Key Required

✅ **100% free**  
✅ **Unlimited usage**  
✅ **No authentication required**  
✅ **No rate limiting**

---

## 🎯 Ideal For

- 📱 Mobile apps
- 🌐 Websites
- 🤖 Telegram / Discord bots
- 🔗 n8n / Zapier / Make.com automations
- 📝 Daily horoscope content generation

---

## 🔮 Available Zodiac Signs

1. **Koç** (Aries)
2. **Boğa** (Taurus)
3. **İkizler** (Gemini)
4. **Yengeç** (Cancer)
5. **Aslan** (Leo)
6. **Başak** (Virgo)
7. **Terazi** (Libra)
8. **Akrep** (Scorpio)
9. **Yay** (Sagittarius)
10. **Oğlak** (Capricorn)
11. **Kova** (Aquarius)
12. **Balık** (Pisces)

---

## 📣 Notes

- Data is provided in **Turkish** and updated daily.
- If you want a shorter README, a Turkish translation, or badges, feel free to customize this template.

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

## ⭐ Show Your Support

If you find this API useful, please give it a star ⭐ on GitHub!

---

**Made by ❤️ Keremiyo**
