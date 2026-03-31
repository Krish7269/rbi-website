# RBI Demo — React Design Document

> Extracted from rbi.org.in screenshots (March 31, 2026)
> Project: Demo clone for ComplianceLoop / KYC fintech context

---

## 1. Project Structure

```
rbi-demo/
├── public/
│   └── index.html
├── src/
│   ├── App.jsx
│   ├── index.css            ← global tokens + resets
│   ├── components/
│   │   ├── TopBar.jsx
│   │   ├── Header.jsx
│   │   ├── Navbar.jsx
│   │   ├── PreambleBanner.jsx
│   │   ├── BlueDivider.jsx
│   │   ├── CurrentRates.jsx
│   │   ├── WhatsNew.jsx
│   │   ├── FunctionwiseSites.jsx
│   │   ├── ConnectRegulate.jsx
│   │   ├── Footer.jsx
│   │   └── shared/
│   │       ├── AccordionRow.jsx
│   │       └── TabGroup.jsx
│   └── data/
│       ├── navItems.js
│       ├── newsItems.js
│       ├── ratesItems.js
│       └── functionsItems.js
└── package.json
```

---

## 2. Color Tokens

```css
/* src/index.css */
:root {
  /* Primary brand */
  --rbi-navy:        #1a3a6b;   /* nav bg, accordion bg, functionwise bg */
  --rbi-navy-hover:  #122d56;
  --rbi-gold:        #c8820a;   /* preamble banner bg, header accent */
  --rbi-gold-light:  #d4940f;

  /* Tabs / accent */
  --rbi-blue-tab:    #1e5096;   /* active ReKYC tab */
  --rbi-tab-border:  #b0b0b0;

  /* Dividers */
  --rbi-blue-bar:    #2a6db5;   /* thin blue divider below preamble */

  /* Backgrounds */
  --rbi-white:       #ffffff;
  --rbi-off-white:   #f5f5f5;
  --rbi-news-bg:     #f0ebe0;   /* warm beige for What's New panel */
  --rbi-topbar-bg:   #e8e8e8;

  /* Text */
  --rbi-text-dark:   #1a1a1a;
  --rbi-text-link:   #1a3a6b;   /* bold blue links in news */
  --rbi-text-gray:   #555555;
  --rbi-text-white:  #ffffff;

  /* Section headings */
  --rbi-section-title: #1a3a6b;

  /* Accordion chevron */
  --rbi-chevron:     #ffffff;

  /* Footer */
  --rbi-footer-dark: #2b2b2b;
  --rbi-footer-mid:  #d0d0d0;
}
```

---

## 3. Typography

| Role | Font | Weight | Size |
|---|---|---|---|
| Site name "Reserve Bank of India" | `Georgia`, serif | 700 | 26px |
| Tagline "India's Central Bank" | `Georgia`, serif | 400 | 13px |
| Nav items | `Arial`, sans-serif | 400 | 13px |
| Section headings (Current Rates, etc.) | `Arial`, sans-serif | 700 | 16px |
| Accordion row labels | `Arial`, sans-serif | 400 | 13px |
| News links | `Arial`, sans-serif | 700 | 13px |
| Preamble heading "PREAMBLE" | `Georgia`, serif | 700 | 24px |
| Preamble body | `Georgia`, serif | 400 | 14px |
| Footer links | `Arial`, sans-serif | 400 | 12px |

---

## 4. Component Specs

### 4.1 TopBar
```
Height: ~28px
Background: var(--rbi-topbar-bg)
Left content:
  - "Skip to main content" (underlined link)
  - Pipe separator
  - Live timestamp: "06:28:21 PM Tuesday, March 31, 2026"
Right content:
  - Accessibility font-size buttons: [T] [A+] [A] [A-] [■A] [A] [A]
  - Print icon
  - "Language" label
  - "हिंदी" link
```

### 4.2 Header
```
Height: ~100px
Background: var(--rbi-white)
Left: 
  - RBI circular logo (lion seal, ~80px diameter)
  - Stack: Hindi text "भारतीय रिज़र्व बैंक" (16px, navy)
             "Reserve Bank of India" (26px bold, navy)
             "India's Central Bank" (13px, gray)
Right:
  - "Kehta Hai" girl mascot logo (~80px)
Border-bottom: none (navbar provides separation)
```

### 4.3 Navbar
```
Height: ~40px
Background: var(--rbi-gold)
Items (13px, white, Arial):
  Home | About Us | Notifications ▾ | Press Releases |
  Speeches & Media Interactions ▾ | Publications ▾ |
  Legal Framework ▾ | Research ▾ | Statistics ▾ |
  Regulatory Reporting ▾

Hover: slight darken on var(--rbi-gold)
Dropdown: white panel with navy text links
Active indicator: underline or bold
```

### 4.4 PreambleBanner
```
Background: var(--rbi-gold)
Height: ~160px
Layout: image (RBI building, left ~220px) + text block
Text block:
  Heading: "PREAMBLE" (24px, Georgia, bold, black)
  Body: italic quote text (14px, Georgia, black, line-height 1.7)
  Quote: "to regulate the issue of Bank notes..."
```

### 4.5 BlueDivider
```
Height: 8px
Background: var(--rbi-blue-bar)
Full width
```

### 4.6 Main Content Grid (3-column layout)
```
Grid: [280px] [1fr] [280px]
Gap: 16px
Padding: 16px 24px
```

#### 4.6a CurrentRates (Left column)
```
Section title: "1. Current Rates" 
  - Color: var(--rbi-section-title), numbered, 16px bold

AccordionRow items (background: var(--rbi-navy), text: white, 13px):
  - Policy Rates        [▾]
  - Reserve Ratios      [▾]
  - Exchange Rates      [▾]
  - Lending / Deposit Rates [▾]
  - Market Trends       [▾]

Row height: 38px
Border-bottom: 1px solid rgba(255,255,255,0.15)
Chevron: white, right-aligned
On expand: white bg panel with rate table inside

Below: "2. Connect 2 Regulate" section (same accordion style)
```

#### 4.6b WhatsNew (Center, wide column)
```
TabGroup:
  Tabs: [What's New] [Sections Updated Today] [Citizen's Corner] [ReKYC]
  Active tab style: background var(--rbi-blue-tab), text white
  Inactive: border-bottom 2px solid #ccc, text navy
  
News list background: var(--rbi-news-bg) (~beige)
News items:
  - Each item: blue bold link text, 13px Arial
  - Divider: 1px dashed #ccc between items
  - Padding: 10px 14px
  
Bottom: "More" link, right-aligned, navy bold
Bottom bar: var(--rbi-gold) strip with live timestamp
```

#### 4.6c FunctionwiseSites (Right column)
```
Heading: "FUNCTIONWISE SITES"
  - Color: var(--rbi-navy), 15px bold, underlined or accented

Rows (background: var(--rbi-navy), text: white, 13px):
  - Monetary Policy             [▾]
  - Banker to Governments       [▾]
  - Currency Management         [▾]
  - Consumer Education          [▾]
  - Debt Management             [▾]
  - Enforcement                 [▾]
  - External Investments        [▾]
  (same AccordionRow component as left column)
```

---

### 4.7 Footer

#### More Links Section
```
Background: var(--rbi-footer-mid) (light gray)
Two-column grid of link groups:
Left cluster:
  Bank Holidays | COVID-19 Measures | Forms | RBI Kehta Hai
  Banking Glossary | E-LMS | IFSC/MICR Codes | RBI Core Values
  Citizen's Charter | Events | Important Websites | RTI Act
  Complaints | FAQs | Opportunities@RBI | Tenders
  Contact Us | Financial Education | RBI Clarifications

Right: FOLLOW RBI social icons
  RSS | Twitter (X logo)
  YouTube | Instagram
  Facebook | LinkedIn
  Download Mobile App → Play Store + App Store badges
```

#### Copyright Bar
```
Background: var(--rbi-footer-dark) (dark gray/charcoal)
Text: white, 12px Arial
Left: "© Reserve Bank of India. All Rights Reserved."
      "Website owned and managed by Reserve Bank of India. Contact us..."
      "Supports: Google Chrome 125+ | Firefox 126+ | ..."
Right: Sitemap | Disclaimer | Accessibility Statement | Screen Reader
       "Website last updated date: Mar 31, 2026"
```

---

## 5. Shared Components

### AccordionRow.jsx
```jsx
// Props: label (string), children (node)
// State: isOpen (bool)
// Renders: navy button row with chevron, expandable white panel
```

### TabGroup.jsx
```jsx
// Props: tabs (array of {id, label}), activeTab, onTabChange
// Renders: horizontal tab bar with active/inactive states
```

---

## 6. Data Files

### navItems.js
```js
export const navItems = [
  { label: "Home", path: "/" },
  { label: "About Us", path: "/about" },
  { label: "Notifications", path: "/notifications", hasDropdown: true },
  { label: "Press Releases", path: "/press-releases" },
  { label: "Speeches & Media Interactions", path: "/speeches", hasDropdown: true },
  { label: "Publications", path: "/publications", hasDropdown: true },
  { label: "Legal Framework", path: "/legal", hasDropdown: true },
  { label: "Research", path: "/research", hasDropdown: true },
  { label: "Statistics", path: "/statistics", hasDropdown: true },
  { label: "Regulatory Reporting", path: "/regulatory", hasDropdown: true },
];
```

### newsItems.js
```js
export const newsItems = [
  { id: 1, title: "Trade Relief Measures for Exporters", tab: "whatsNew" },
  { id: 2, title: "RBI defers implementation of the Amendment Directions on Capital Market Exposures to July 1, 2026", tab: "whatsNew" },
  { id: 3, title: "India's International Investment Position (IIP), December 2025", tab: "whatsNew" },
  { id: 4, title: "WMA Limit for Government of India for April - September 2026", tab: "whatsNew" },
  { id: 5, title: "Performance of Private Corporate Business Sector during Q3:2025-26", tab: "whatsNew" },
  { id: 6, title: "Perspectives on India's Growth: Last Four Decades to the Present - Speech by Dr. Poonam Gupta...", tab: "whatsNew" },
  { id: 7, title: "Finance Minister addresses the Central Board of Directors of Reserve Bank of India", tab: "whatsNew" },
  { id: 8, title: "Minutes of the Monetary Policy Committee Meeting, February 4 to 6, 2026", tab: "whatsNew" },
  { id: 9, title: "Recruitment related Announcements", tab: "whatsNew" },
];
```

### ratesItems.js
```js
export const ratesItems = [
  { label: "Policy Rates" },
  { label: "Reserve Ratios" },
  { label: "Exchange Rates" },
  { label: "Lending / Deposit Rates" },
  { label: "Market Trends" },
];
```

### functionsItems.js
```js
export const functionsItems = [
  "Monetary Policy",
  "Banker to Governments and Banks",
  "Currency Management",
  "Consumer Education and Protection",
  "Debt Management",
  "Enforcement",
  "External Investments and Operations",
];
```

---

## 7. Routing (React Router v6)

```jsx
// App.jsx
<Routes>
  <Route path="/" element={<HomePage />} />
  <Route path="/notifications" element={<NotificationsPage />} />
  <Route path="/press-releases" element={<PressReleasesPage />} />
  {/* etc */}
</Routes>
```

---

## 8. Dependencies

```json
{
  "dependencies": {
    "react": "^18.x",
    "react-dom": "^18.x",
    "react-router-dom": "^6.x"
  },
  "devDependencies": {
    "vite": "^5.x",
    "@vitejs/plugin-react": "^4.x"
  }
}
```

No Tailwind. Plain CSS modules or inline styles to match RBI's traditional look.

---

## 9. Layout Wireframe (ASCII)

```
┌─────────────────────────────────────────────────────────────┐
│ TopBar: skip | timestamp             accessibility | language│
├─────────────────────────────────────────────────────────────┤
│ Header: [RBI Logo] भारतीय रिज़र्व बैंक / RBI / Central Bk  │
│         Reserve Bank of India             [Kehta Hai mascot]│
├─────────────────────────────────────────────────────────────┤
│████ NAVBAR: Home | About | Notifications▾ | ... ███████████│
├─────────────────────────────────────────────────────────────┤
│ ██████████ PREAMBLE BANNER (gold bg + building image) ██████│
├─────────────────────────────────────────────────────────────┤
│ ████████████ BLUE DIVIDER ██████████████████████████████████│
├──────────────┬──────────────────────────┬───────────────────┤
│ Current Rates│ [WhatsNew][Sections][ReKYC│ FUNCTIONWISE     │
│ ▪ Policy     │ News item 1              │ ▪ Monetary Policy │
│ ▪ Reserve    │ News item 2              │ ▪ Banker to Govts │
│ ▪ Exchange   │ News item 3              │ ▪ Currency Mgmt   │
│ ▪ Lending    │ News item 4              │ ▪ Consumer Edu    │
│ ▪ Market     │ ...                      │ ▪ Debt Mgmt       │
│              │            [More]        │ ▪ Enforcement     │
│ Connect 2    │ [gold bar: timestamp]    │ ▪ Ext Investments │
│ Regulate     │                          │                   │
├──────────────┴──────────────────────────┴───────────────────┤
│ MORE LINKS: Bank Holidays | E-LMS | Forms | ...  FOLLOW RBI │
├─────────────────────────────────────────────────────────────┤
│ ██ COPYRIGHT BAR (dark) © Reserve Bank of India ███████████│
└─────────────────────────────────────────────────────────────┘
```

---

## 10. Notes for Demo

- The RBI logo and Kehta Hai mascot can be replaced with placeholder SVGs for the demo
- Live timestamp in TopBar: use `new Date().toLocaleString('en-IN', ...)`
- Timestamp in WhatsNew gold bar: same
- All accordion items can start collapsed; expand on click
- "ReKYC" tab can be pre-selected to highlight your ComplianceLoop use case
- For ComplianceLoop demo: hook WhatsNew tab into your own compliance news feed API
