# IronPulse Fitness — Claude Code Build Prompt

Build a single-page React website (one `.jsx` or `.html` file) that is a detailed recreation of this fitness gym template: **https://flexova-fitness-gym-website-template.webflow.io/**

The site is for a **fictional gym called "IronPulse Fitness"** located at **845 West Plant Street, Winter Garden, FL 34787**.

- **Phone:** (407) 555-8320
- **Email:** hello@ironpulsewg.com
- **Hours:** Mon–Fri 5:30 AM – 9:00 PM | Sat–Sun 7:00 AM – 6:00 PM

Please visit/fetch the URL above to see the exact visual design, layout, animations, and structure. Recreate it as closely as possible with these specifications:

---

## Design System & Colors

- **Dark/black background** (`#0a0a0a` or similar very dark tone) throughout the entire site
- **Bright lime/neon green accent** (`#CCFF00` or similar yellow-green) used for buttons, highlights, badges, borders, and hover states
- **White text** for headings and body copy
- **Gray text** (`#888` or similar) for secondary/muted text
- Clean, modern **sans-serif font** (use Inter or similar from Google Fonts)
- **Rounded corners** on cards, buttons, and UI elements
- Subtle **hover animations** on interactive elements

---

## Sections to Build

Build the following sections in order, matching the reference site as closely as possible:

### 1. Sticky Navbar

- Logo text **"IronPulse"** on the left
- Nav links: About, Membership, Classes, Services, Blog, Contact
- **"Join Now"** CTA button with the green accent
- Sticky on scroll with a slight background blur/darken effect

### 2. Hero Section

- Full-width dark section with a large bold headline: **"Stronger Starts Here"**
- Subheadline: *"A modern fitness space in Winter Garden built to help you train smarter, move better, and feel your absolute best."*
- Two CTA buttons: **"Join Membership"** (green filled) and **"Explore Classes"** (outlined/ghost)
- Small floating badge/pill in the upper area: **"Members' Favorite — 4.8 Rated by 2,000+ locals"**
- Use a dark gradient or overlay suggesting a gym background

### 3. About Section

- **Left side:** Large image placeholder (dark gray rounded rectangle with overlay text "Image")
- **Right side:**
  - Small green label: *"IronPulse. Made to Move You."*
  - Heading: **"Move better. Get stronger."**
  - Two paragraphs of gym copy about personalized training and expert coaching:
    - *"We believe fitness should feel clear, motivating, and achievable. Every session is designed to help you move better, build real strength, and follow a routine that actually works for your body. No confusion. No guesswork. Just focused, meaningful training."*
    - *"We pair expert coaching with practical guidance so you always know what to do next — whether you're lifting, stretching, or working on your endurance. Our programs evolve with you, ensuring steady progress without overwhelming your schedule."*
  - 4 small feature pills/tags: **Certified Trainers**, **Flexible Memberships**, **Personalized Workouts**, **Modern Equipment**
  - Two buttons: **"About IronPulse"** and **"Join Membership"**

### 4. Stats Counter Row

A horizontal row of 4 animated counting stats with the green accent color on the numbers:

| Stat | Value |
|------|-------|
| Active Members | 850+ |
| Certified Trainers | 40+ |
| Weekly Classes | 230+ |
| Success Rate | 98%+ |

Use a **count-up animation** that triggers when the section scrolls into view (Intersection Observer).

### 5. Services Section

- Header label: *"What We Offer"*
- Heading: **"Your goals. Our guidance. Real results."**
- 5 service cards in a vertical accordion or stacked layout, each with a number (01–05), title, description, and small tag pills
- Each card has an image placeholder on one side, text on the other
- Use a hover or click expand interaction if possible

| # | Service | Tags |
|---|---------|------|
| 01 | **Personal Training** — One-on-one coaching tailored to your body, pace, and goals. Customized sessions, expert guidance, measurable progress. | 1:1 Coaching, Form Guidance, Motivation, Progress Tracking, Expert Support |
| 02 | **Nutrition Coaching** — Personalized diet plans, meal guidance, and lifestyle adjustments to help you build healthy, sustainable habits. | Meal Plans, Healthy Habits, Diet Guidance, Sustainable Results |
| 03 | **Group Classes** — High-energy classes for strength, HIIT, mobility, and endurance. Train together, stay motivated, push further. | High Energy, Strength & HIIT, Community Drive, Instructor-Led |
| 04 | **Body Transform** — Structured 8–12 week programs designed for serious results. Track progress weekly with dedicated support. | 8–12 Weeks, Full Program, Goal Driven, Weekly Check-ins |
| 05 | **Online Coaching** — Remote workouts, weekly check-ins, and digital progress tracking — perfect for those who want flexibility. | Remote Training, Weekly Calls, Digital Tracking, Flexible Access |

### 6. Trainers Section

- Header: *"Meet Our Trainers"*
- Heading: **"World-class trainers focused on your goals."**
- 4 trainer cards in a grid or horizontal scroll
- Each card: image placeholder, name, role title, short description, **"Book a Session"** green button

| Name | Role | Description |
|------|------|-------------|
| Ethan Walker | Strength & Conditioning Coach | Helps you build power, improve form, and follow a structured path to progress. |
| Lena Matthews | Yoga & Mobility Specialist | Guides you through flexibility, recovery, balance, and mindful movement. |
| Carlos Bennett | HIIT & Functional Performance Trainer | Delivers high-energy, results-driven sessions that push you further every week. |
| Sophie Mitchell | Nutrition & Weight Management Coach | Supports your goals with practical meal strategies tailored to your lifestyle. |

### 7. Pricing / Membership Section

- Header: *"Membership Plans"*
- Heading: **"Flexible options for every lifestyle."**
- 3 pricing cards side by side

| Tier | Name | Price | Includes |
|------|------|-------|----------|
| BASIC | Day Pass | $29.49/month | Single-day access, limited facility, no coach included, ideal for travelers & first-time visitors |
| PRO ⭐ | Personal Training | $249.99/month | Full access, 1:1 dedicated coach, custom workout plans, weekly check-ins, locker rooms & showers. **Highlight this card with a green border or accent as the recommended option.** |
| ELITE | Unlimited Classes | $149.99/month | Full access, unlimited classes, class-based tracking, locker rooms & showers, month-to-month |

Each card lists what's included as a checklist and has a **"Book a Membership"** button.

### 8. Partner Logos Strip

- Label: *"Trusted by Enterprise Leaders and Partners"*
- Horizontal row of 5–6 placeholder partner/sponsor logo boxes (gray rounded rectangles)
- Optionally a subtle auto-scrolling marquee

### 9. How It Works Section

- Header: *"How It Works"*
- Heading: **"Simple steps to start your fitness journey with confidence."**
- 3 steps with image placeholders and numbered cards:

| Step | Title | Description |
|------|-------|-------------|
| 01 | Start With a Consultation | We learn about your goals, lifestyle, and fitness level to create the right strategy for you. |
| 02 | Get Your Custom Training Plan | Your coach builds a personalized workout routine designed around your body, pace, and long-term goals. |
| 03 | Track Progress & Improve Weekly | We monitor your results and support you every step so you stay consistent and see real change. |

### 10. Testimonials Section

- Header badge: *"Members' Favorite — 4.8 Rated"*
- Heading: **"What Our Members Say — Real experiences. Real transformations."**
- 4–6 testimonial cards in a horizontal scroll or carousel
- Each card: quote, member name, join date

| Member | Quote | Joined |
|--------|-------|--------|
| Daniel Mercer | "IronPulse completely changed the way I approach fitness. The trainers are supportive, the programs are structured, and the environment keeps me motivated every single week." | Nov 2025 |
| Olivia Hart | "I finally found a gym that understands my goals. The personalized workouts and progress tracking helped me stay consistent and see real results." | Oct 2025 |
| Lucas Bennett | "The group classes are high-energy and super fun. I've met amazing people here and feel stronger than ever." | Oct 2025 |
| Emma Collins | "From nutrition coaching to mobility sessions, everything feels professional and tailored. IronPulse makes fitness simple." | Oct 2025 |
| Marcus Ellington | "Every session feels purposeful. The coaches push you without overwhelming you, and the progress I've made in three months is unbelievable." | Oct 2025 |
| Sofia Grant | "IronPulse gave me structure, accountability, and a routine I actually enjoy. It's the first gym where I truly feel supported." | Sep 2025 |

### 11. FAQ Section

**"Frequently Asked Questions"** — 8 collapsible accordion items:

1. **Do I need prior fitness experience to join?** — Not at all. Our programs are designed for every level — from complete beginners to advanced athletes. Your coach will tailor everything to your pace.
2. **How does the membership work?** — You can choose from monthly, yearly, or flexible plans. Each membership includes different access levels such as classes, training sessions, or full gym access.
3. **Do you offer personal training?** — Yes. Our certified trainers provide one-on-one coaching customized to your goals, schedule, and fitness level.
4. **Can I pause or cancel my membership?** — Absolutely. You can pause or cancel your plan anytime with no hidden charges. Just contact our support team before your billing cycle.
5. **Are group classes included in the membership?** — Most plans include group classes. Some advanced programs or specialty workshops may require an additional fee.
6. **Do you offer nutrition guidance?** — Yes. We provide personalized nutrition plans, meal guidance, and habit coaching to support your training.
7. **What should I bring for my first session?** — Just comfortable workout clothes, a water bottle, and a positive mindset. We'll take care of the rest.
8. **Do you have online coaching options?** — Yes. You can train remotely with custom workouts, weekly check-ins, and progress tracking from anywhere in the world.

### 12. Contact Section

- **Left side:** Contact info (email, phone, reply time *"Replies within 2 business days"*) with an image placeholder
- **Right side:** Contact form with fields:
  - First Name
  - Last Name
  - Email
  - Phone
  - Dropdown: "Choose our services" (Personal Training, Nutrition Coaching, Group Classes, Body Transform, Online Coaching)
  - Message textarea
  - Green **Submit** button

### 13. CTA Banner

- Heading: **"Don't Wait for 'Someday'"**
- Subtext: *"Train with structure. Build momentum. See the difference."*
- **"Start Training"** button

### 14. Newsletter Strip

- *"Subscribe — Get weekly training tips, nutrition guidance, and simple habits to help you stay consistent."*
- Email input + **Subscribe** button

### 15. Footer

- Logo **"IronPulse"** top left
- Three columns:
  - **Contact Details:** hello@ironpulsewg.com, (407) 555-8320
  - **Company:** About, Membership, Classes, Services, Blog, Contact
  - **Hours:** Mon–Fri 5:30 AM – 9:00 PM | Sat–Sun 7:00 AM – 6:00 PM
- Address: **845 West Plant Street, Winter Garden, FL 34787** with a **"View in Map"** link
- Copyright: **© 2026 IronPulse Fitness. All rights reserved.**

---

## Technical Requirements

- **Single file** (React `.jsx` with Tailwind utility classes, or a single `.html` file with embedded CSS/JS)
- **Fully responsive** (mobile, tablet, desktop)
- **Smooth scroll navigation** — clicking nav links scrolls to the corresponding section
- **Count-up animation** on stats using Intersection Observer
- **FAQ accordion** with open/close toggle
- **Testimonial horizontal scroll** or carousel
- All image slots should be **dark gray rounded placeholder boxes** (no external images needed)
- Use placeholder text **exactly as described above** — do NOT use lorem ipsum
- Green accent (`#CCFF00`) for all interactive elements, buttons, highlights, and accents
- Dark background (`#0a0a0a`) everywhere
- **Polished, production-quality visual design** matching the reference as closely as possible
