# Sanjri Youth Foundation Website

> **Together For A Better Tomorrow**  
> Official website for Sanjri Youth Foundation — a volunteer-driven youth collective based in Gorwa, Vadodara, Gujarat, India.

---

## 🌐 Live Website

**URL:** [sanjriyouthfoundation.com](https://sanjriyouthfoundation.com) *(or your Netlify URL)*  
**Facebook:** [Sanjri Youth Foundation](https://www.facebook.com/share/17QJpF1PeW/?mibextid=wwXIfr)

---

## 📁 Project Structure

```
sanjri-website/
│
├── index.html              # Homepage
├── about.html              # About Us page
├── programs.html           # Our Programs page
├── gallery.html            # Photo Gallery with filters + lightbox
├── volunteer.html          # Volunteer sign-up page
├── donate.html             # Donate page with UPI QR code
├── contact.html            # Contact page with map + form
│
├── css/
│   └── style.css           # Main stylesheet (all pages)
│
├── js/
│   ├── script.js           # Core JS — navbar, counters, scroll reveal, scroll-to-top
│   ├── gallery.js          # Gallery filter + lightbox
│   └── form.js             # Form validation + success alerts
│
└── images/
    ├── logo.png            # Sanjri Youth Foundation logo (transparent PNG)
    ├── hero.jpg            # Homepage hero background
    ├── about.jpg           # About section photo
    ├── founder.jpg         # Founder/team group photo
    ├── upi-qr.png          # UPI QR code for donations (background removed)
    ├── gallery1–9.jpg      # Gallery photos
    ├── program-*.jpg       # Program-specific photos
    └── team1.jpg           # Team in action photo
```

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| HTML5 | Page structure and content |
| CSS3 | Custom styling and animations |
| JavaScript (Vanilla) | Interactivity — no frameworks |
| Bootstrap 5.3 | Responsive grid and components |
| Font Awesome 6.5 | Icons throughout the site |
| Google Fonts (Poppins) | Typography |

**No backend. No database. No PHP. No React. No Node.js.**  
100% static frontend — works with any file hosting.

---

## 📄 Pages

### `index.html` — Homepage
- Sticky navbar with hamburger menu on mobile
- Full-screen hero section with scroll animation and Ken Burns zoom effect
- Impact counters (animate on scroll): Blood Units, Medical Camps, Families Supported, Volunteers
- About snapshot with image + mission/vision
- Programs preview cards (6 cards + CTA)
- Founder quote section
- Gallery strip (4 photos)
- Call-to-action band
- Footer with Facebook link

### `about.html` — About Us
- Founding story grounded in real Gorwa/Vadodara details
- Mission & Vision cards
- 4 core values (Show Up First, Direct Service, Work With Partners, Youth-Led)
- Team in action photo section

### `programs.html` — Our Programs
Five programs in full detail, each with real photos and sub-point checklists:
1. Education Support
2. Women Empowerment
3. Community Welfare (with 4-photo thumbnail row)
4. Healthcare Programs (with 4-photo thumbnail row)
5. Youth Development

### `gallery.html` — Gallery
- 27 real photos from actual events
- Filter buttons: All / Blood Donation / Healthcare & Medical / Community Welfare / Civic & Youth / Events
- Click any photo → full-screen lightbox viewer
- Lightbox: previous/next arrows, keyboard navigation (← → Esc), click-outside-to-close
- Hover zoom + magnifying glass overlay on thumbnails

### `volunteer.html` — Volunteer
- 3 "why volunteer" cards
- 3-step "how it works" process
- Full sign-up form with live validation:
  - Name, Phone (10-digit), Email, Area, Age (14–80), Area of Interest, Availability, Message
  - Required consent checkbox
  - Green success alert on valid submission

### `donate.html` — Donate
- "Where your money goes" — 4 use-case cards
- **UPI QR code** (Ujjivan Small Finance Bank, background-removed PNG)
- UPI ID display: `UJJ83981798417@Ujjivan` with one-tap copy button
- Accepted apps: Google Pay, PhonePe, Paytm, Amazon Pay, BHIM, WhatsApp Pay
- "Other ways to help" — in-kind donations, blood donation, volunteering

### `contact.html` — Contact
- Real office address: B 10/11, Navdurga Society, Near Rupam Society, Gorwa, Vadodara, Gujarat 390016
- Email, office hours
- Contact form with validation (Name, Email, Phone optional, Subject, Message)
- OpenStreetMap embed
- Facebook social link

---

## 🎨 Design System

### Colors
```css
--syf-primary:      #0c7b43   /* Deep green — primary brand color */
--syf-primary-dark: #0a5e33   /* Darker green — hover states */
--syf-secondary:    #198754   /* Bootstrap success green */
--syf-accent:       #ffc107   /* Amber — highlights, stats, CTAs */
--syf-accent-dark:  #412402   /* Dark amber — text on amber backgrounds */
--syf-dark:         #0c2e1a   /* Very dark green — footer, stats band */
--syf-light-bg:     #f6f9f6   /* Off-white — alternating sections */
```

### Typography
- **Font:** Poppins (Google Fonts) — weights 300, 400, 500, 600, 700, 800
- **Headings:** 600–700 weight
- **Body:** 400–500 weight, 1.6–1.75 line height

### Breakpoints
```css
Large:   ≥992px   /* Full desktop layout */
Medium:  ≥768px   /* Tablet — 2-column grids */
Small:   ≥576px   /* Large phone */
XSmall:  <576px   /* Mobile — single column */
```

---

## ✨ Features

- **Sticky navbar** — shrinks on scroll, hamburger on mobile, auto-closes after link tap
- **Scroll reveal animations** — sections fade up into view as you scroll (IntersectionObserver)
- **Counter animation** — stats count up from 0 when scrolled into view
- **Scroll-to-top button** — appears after scrolling 400px, smooth scroll back to top
- **Gallery lightbox** — full-screen viewer with keyboard navigation
- **Gallery filter** — instant client-side category filtering, no page reload
- **Form validation** — HTML5 native + custom CSS feedback messages, green success alerts
- **UPI copy button** — one-tap copies UPI ID to clipboard with "Copied!" confirmation
- **Custom scrollbar** — green themed
- **Hover animations** — program cards, gallery thumbnails, footer links, social icons
- **Mobile-first responsive** — tested across all Bootstrap breakpoints

---

## 🚀 Deployment

### Netlify Drop (Fastest — no account needed)
1. Go to [app.netlify.com/drop](https://app.netlify.com/drop)
2. Drag the entire `sanjri-website` folder onto the page
3. Get a live `*.netlify.app` URL instantly

### Netlify with Account (Recommended — keeps same URL on updates)
1. Sign up at [netlify.com](https://netlify.com)
2. Go to **Sites** → drag and drop your folder
3. Re-drag to update anytime

### Custom Domain
1. Buy `sanjriyouthfoundation.com` at [Cloudflare Registrar](https://dash.cloudflare.com) (~$10.46/year, no markup)
2. In Netlify → **Domain settings** → **Add custom domain**
3. Add Cloudflare DNS records as instructed by Netlify
4. DNS propagates in 10–30 minutes

---

## ✏️ How to Edit Common Things

### Update the Facebook link
Search all `.html` files for:
```
facebook.com/share/17QJpF1PeW
```
Replace with your new URL.

### Update the office address
Edit `contact.html` — search for `Navdurga Society`.  
Update the `<p>` tag text and the map `src` URL.

### Update the UPI QR code
1. Replace `images/upi-qr.png` with your new QR image
2. Update the UPI ID text in `donate.html` — search for `UJJ83981798417@Ujjivan`

### Add a photo to the gallery
In `gallery.html`, add a new item inside the `#syfGalleryGrid` div:
```html
<div class="col-6 col-md-4 col-lg-3 syf-gallery-item" data-category="welfare">
  <a href="images/your-photo.jpg" class="syf-gallery-link" data-caption="Your caption here">
    <img src="images/your-photo.jpg" alt="Description" class="img-fluid syf-gallery-img">
  </a>
</div>
```
Categories: `blood` / `medical` / `welfare` / `civic` / `events`

### Update impact counter numbers
In `index.html`, find the `.syf-counter` elements and change `data-target`:
```html
<span class="syf-counter" data-target="1200">0</span>  <!-- change 1200 -->
```

### Update social media links
Search all `.html` files for `syf-social` — each page has one `<div class="syf-social">` in the footer.

---

## 📞 Organization Details

| Detail | Value |
|---|---|
| Organization | Sanjri Youth Foundation |
| Type | Volunteer-run youth NGO |
| Founded | 2017 |
| Location | Gorwa, Vadodara, Gujarat 390016 |
| Address | B 10/11, Navdurga Society, Near Rupam Society, Gorwa |
| Email | connect@sanjriyouthfoundation.org |
| Facebook | [Sanjri Youth Foundation](https://www.facebook.com/share/17QJpF1PeW/?mibextid=wwXIfr) |
| UPI ID | UJJ83981798417@Ujjivan |

---

## 📸 Photo Credits

All photos are real, original images from Sanjri Youth Foundation's actual events and programs — blood donation camps, medical checkups, ration drives, clothing donation (Neki Ki Deewar), vaccination drives, road safety painting, and community welfare activities in Gorwa, Vadodara.

No stock images were used anywhere on this site.

---

## 📝 License

This website was built exclusively for Sanjri Youth Foundation. All content, photos, and branding belong to Sanjri Youth Foundation. The code structure may be reused for other nonprofit projects with attribution.

---

*Built with care for the Sanjri Youth Foundation community — Gorwa, Vadodara, Gujarat.*
