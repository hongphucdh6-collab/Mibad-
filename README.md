# Mi Band GPS Navigator PWA 1.1

## New in 1.1
- Test notification button: requests iOS web-app notification permission and asks the Service Worker to display a local notification.
- Test notification content: "RẼ PHẢI · Đường phía trước · 150 m".

## Deploy
Host these files on HTTPS. One iPhone-only route:
1. Create a GitHub repository from Safari.
2. Upload `index.html`, `manifest.webmanifest`, `sw.js`, `icon.svg`.
3. Repository Settings → Pages → Deploy from branch → main → /root.
4. Open the HTTPS Pages URL in Safari.
5. Share → Add to Home Screen.
6. Launch from Home Screen, allow location, then press "Gửi thông báo thử tới iPhone".

## Test with Mi Fitness
1. First confirm the test notification appears in iPhone Notification Center.
2. Open iPhone Settings → Notifications and find the installed web app name if listed.
3. In Mi Fitness, check whether that app appears in App notifications and enable it if available.
4. Trigger another test notification and observe the band.
If the web app is not listed by Mi Fitness or the notification is not mirrored, this PWA cannot bypass that limitation.

## Limitations
- Prototype only; not a native iOS app.
- No direct write API to Band 9 Active.
- Background GPS is not reliable as a PWA and is not implemented as a continuous navigation service.
- Public OSM Nominatim and OSRM endpoints are demo/best-effort only; production use requires a compliant service.
- Do not use while operating a vehicle; set destination before departure.
