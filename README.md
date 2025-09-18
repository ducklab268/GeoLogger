# GeoLogger

## ⚠️ Notes
- **Without API key:** Only approximate coordinates / nearby area.  
- **With API key (Google / OSM):** You can convert coordinates into exact street address (reverse geocoding).  
- Browser geolocation accuracy depends on:  
  - GPS (most accurate on mobile).  
  - Wi-Fi networks.  
  - IP address (least accurate).  

### 🔎 Note about IP accuracy
This project logs the client **IP address** without using any external API.  
In many cases, the IP can reveal the user's approximate or sometimes very precise network location (depending on ISP records and Wi-Fi/GPS data).  
However, keep in mind that an IP address **does not always represent an exact street address**. Accuracy varies:  
- Mobile GPS → most accurate.  
- Wi-Fi based location → fairly accurate.  
- Pure IP-based location → often approximate, sometimes pointing to the ISP’s hub rather than the exact user.  

For guaranteed street-level addresses, a reverse-geocoding API (e.g., Google Maps Geocoding API or OpenStreetMap Nominatim) is required.

---

## 🔧 Hosting Instructions
- Upload `locate.html` and `store.php` to your server’s public directory (e.g., `public_html/` on Hostinger).  
- Open `https://yourdomain.com/locate.html`.  
- `location.txt` will be generated in the same folder automatically.  

---

## 🔐 Disclaimer
This project is for **educational purposes only**.  
Do **not** use it to collect user data without consent. Always respect privacy and laws.
