# LinkedIn post: AirBnb App

## Files to upload
| File | Use |
|---|---|
| `AirBnbApp_LinkedIn.mp4` | **Main video.** 1080×1350 (4:5 vertical), 1:39, captions burned in (most people watch muted) |
| `AirBnbApp_LinkedIn_cover.png` | Thumbnail: in the video editor choose **Thumbnail → Upload** |
| `AirBnbApp_LinkedIn_no_captions.mp4` + `AirBnbApp_LinkedIn_captions.srt` | Alternative: upload the clean video and attach the .srt under **Captions** (LinkedIn's own toggleable captions). Use one approach or the other, not both |

---

## Post text (copy everything between the lines)

---
What really happens when you click "Book" on a hotel app? 🏨

I built an Airbnb-style hotel booking backend to find out, and the hard parts weren't where I expected.

🔧 Stack: Java 21 · Spring Boot 3 · Spring Security + JWT · PostgreSQL · Stripe

What it does
• Guests search hotels by city and dates, see live prices, book rooms and pay with Stripe Checkout
• Hotel managers list hotels and rooms, control inventory and surge pricing, and get revenue reports

The interesting engineering 👇
1️⃣ No double bookings: inventory is one row per room per day, and a pessimistic write lock makes concurrent bookings wait instead of overselling
2️⃣ Booking as a state machine: RESERVED → GUESTS_ADDED → PAYMENTS_PENDING → CONFIRMED. Only a signature-verified Stripe webhook can confirm a booking
3️⃣ Dynamic pricing with the Decorator pattern: base price × surge × occupancy × urgency × holiday, recalculated by an hourly @Scheduled job
4️⃣ Stateless auth: short-lived JWT access tokens plus a refresh token in an HttpOnly cookie, with role-based access (GUEST / HOTEL_MANAGER)

🎥 The video walks through the architecture and a live run: search → booking → webhook → confirmed → revenue report.

Next up: auto-releasing expired reservations and integration tests with Testcontainers.

💻 Code: https://github.com/Puneetjeswani-i/airBnbApp

What would you add or do differently? I'd love feedback from backend folks 🙌

#Java #SpringBoot #BackendDevelopment #SystemDesign #RESTAPI #PostgreSQL #Stripe #SoftwareEngineering #LearningInPublic
---

## Tips
- **Course credit:** the package name is `com.codingshuttle…`, so if you built this while following a Coding Shuttle course, add a line like "Built while learning with @Coding Shuttle". Recruiters respect it, and people will notice the package name anyway.
- **First comment:** pin a comment with the GitHub link too (and the full 50-minute walkthrough if you upload it to YouTube). Some people only click links from comments.
- **Best time:** weekday mornings (Tue–Thu, 8–10 am your time) usually get the most reach.
- **Tag** 2–3 relevant people or companies at most; more than that looks spammy.
- **Reply** to every comment in the first hour, because that early engagement boosts reach.
- **Shorter caption option:** keep the hook, the stack, points 1–3 and the GitHub link if you want a tighter post.
