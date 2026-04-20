# Bhagya Laxmi Dairy Website

A premium, responsive static website built with HTML, CSS, and minimal JavaScript.

## Run on Laptop

1. Open a terminal in this project folder.
2. Start a local server:

```bash
python3 -m http.server 4173
```

3. Open this URL in your laptop browser:

```text
http://localhost:4173
```

---

## Run on Mobile Phone (Same Wi-Fi)

1. Keep the laptop server running:

```bash
python3 -m http.server 4173
```

2. Find your laptop IP address:

```bash
hostname -I
```

3. On your phone (connected to the same Wi-Fi), open:

```text
http://<YOUR_LAPTOP_IP>:4173
```

Example:

```text
http://192.168.1.12:4173
```

---

## Quick Mobile Checkpoints

- Navbar opens/closes correctly on small screens.
- Hero content and logo scale without clipping.
- Product/gallery cards stack in a single column on mobile.
- Branch map and contact form remain usable.

---

## Notes

- This is a static site (no backend required).
- Contact form is presentational (non-functional).
- For internet sharing restrictions (firewall), allow port `4173` on your laptop.
