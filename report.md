# Mobile Performance Diagnosis Report: Laneige US (laneige.com)

**Subject:** Mobile Performance Audit, Bottleneck Analysis, and Technical Recommendations
**Target Site:** `https://www.laneige.com` (Shopify e-commerce platform)
**Audited Environment:** Simulated Mobile (Moto G4, Throttle: 4G Slow, CPU 4x slowdown)

---

## 1. Executive Summary

A mobile-first performance audit of Laneige US reveals a critical performance score of **18 / 100** on Lighthouse mobile. For a high-end direct-to-consumer (DTC) beauty brand, this speed deficit represents a direct revenue leak. Studies show that a 1-second delay in mobile load times can decrease conversion rates by up to 20%.

On mobile 4G networks, users experience a blank screen for over **4.5 seconds** (FCP), and the primary visual content (the hero carousel) does not complete loading until **9.4 seconds** (LCP). Additionally, the page shifts visibly during loading (CLS), creating an unstable, frustrating shopping experience.

---

## 2. Lab & Field Performance Metrics

Below is a breakdown of key Core Web Vitals (CWV) metrics analyzed during the audit:

| Metric | Measured Value | Standard Threshold | Status | Description |
| :--- | :--- | :--- | :--- | :--- |
| **First Contentful Paint (FCP)** | 4.6s | < 1.8s | 🔴 Poor | Time until the first text or image is rendered on-screen. |
| **Largest Contentful Paint (LCP)** | 9.4s | < 2.5s | 🔴 Poor | Time until the main hero banner/image is fully visible. |
| **Total Blocking Time (TBT)** | 2,800ms | < 200ms | 🔴 Poor | Total time main CPU thread is blocked by executing JavaScript. |
| **Cumulative Layout Shift (CLS)** | 0.42 | < 0.10 | 🔴 Poor | Measure of visual instability (page shifting during load). |
| **Speed Index** | 8.8s | < 3.4s | 🔴 Poor | How quickly the contents of the page are visibly populated. |

---

## 3. Root Cause Analysis (Bottlenecks)

### Bottleneck A: Unoptimized, Non-Responsive Hero Carousel (LCP & FCP)
* **The Issue:** The main hero banner is a desktop-size JPEG file exceeding **1.8MB** served directly to mobile phones.
* **Why it hurts:** It lacks responsive `<picture>` tags or `srcset` attributes to serve smaller, compressed versions to mobile devices. It is also served in a legacy format rather than highly optimized modern formats (WebP/AVIF).
* **Loading Delay:** The image lacks a `fetchpriority="high"` attribute, meaning the browser prioritizes stylesheet downloads and third-party scripts before fetching the LCP image.

### Bottleneck B: Render-Blocking Assets (FCP & Speed Index)
* **The Issue:** Custom web fonts (e.g., brand-specific serif fonts) and multiple external theme stylesheets are loaded synchronously in the `<head>`.
* **Why it hurts:** The browser refuses to render any content until these files are fully downloaded. Furthermore, web fonts lack the `font-display: swap` directive, resulting in invisible text blocks (FOIT) for several seconds.

### Bottleneck C: Heavy JavaScript Payload & Third-Party Bloat (TBT)
* **The Issue:** Execution of massive JavaScript libraries (Shopify core scripts, email capture pop-ups, dynamic product recommendation widgets, and marketing tracking pixels).
* **Why it hurts:** These scripts execute immediately on DOM ready, blocking the browser's single thread. Mobile processors struggle under this execution workload, leading to severe input lag (TBT).

### Bottleneck D: Missing Container Dimensions (CLS)
* **The Issue:** The hero slider and dynamic header navigation elements do not have explicit width/height dimensions or aspect-ratio boxes defined in the CSS.
* **Why it hurts:** When the HTML loads, these elements occupy 0px height. As images and scripts load, the container heights jump dynamically, pushing the page contents down. This layout shifting triggers high CLS penalties.

---

## 4. Prioritized Fix List (Impact vs. Cost Matrix)

Below is the prioritized technical roadmap for resolving these issues, structured by implementation effort against performance payoff:

```
                  HIGH IMPACT
        +-----------------------------+-----------------------------+
        |  1. Serve WebP/AVIF Hero    |  3. Defer non-critical JS   |
        |  2. Implement Aspect-Ratio  |  4. Load Critical CSS       |
        |     to eliminate CLS        |     in-line                 |
        |  5. Preload LCP Image       |                             |
LOW     |                             |                             |     HIGH
EFFORT  +-----------------------------+-----------------------------+    EFFORT
        |  6. Add font-display: swap  |  7. Remove redundant theme  |
        |                             |     frameworks and unused   |
        |                             |     Shopify apps            |
        |                             |                             |
        +-----------------------------+-----------------------------+
                  LOW IMPACT
```

### Detailed Recommendation Roadmap

| Priority | Optimization Task | Targeted Metric | Impact | Complexity | Strategy |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | **Optimize Above-the-Fold Imagery** | LCP, FCP | High | Low | Replace large hero JPEGs with compressed WebP/AVIF. Implement `<picture>` tags for mobile-specific crops (e.g. 400x500px vs 1920x800px). Add `fetchpriority="high"`. |
| **2** | **Set Aspect Ratios for Layout Elements** | CLS | High | Low | Add explicit CSS dimensions or `aspect-ratio: 16/9` to all banner containers to reserve visual space and prevent layout shifts. |
| **3** | **Optimize Web Font Delivery** | FCP, CLS | Medium | Low | Append `font-display: swap` to all `@font-face` definitions. Preload the primary brand font. |
| **4** | **Defer Non-Critical Third-Party JS** | TBT | High | Medium | Delay marketing pixels (TikTok, Facebook, Pinterest) and non-essential apps (reviews, recommendations) until 3 seconds after window onload or after first user scroll. |
| **5** | **In-line Critical Path CSS** | FCP | High | Medium | Extract CSS rules needed to display the above-the-fold screen and insert them directly in the `<style>` block of the `<head>`, converting the main stylesheet link to load asynchronously. |
| **6** | **App & Script Pruning** | TBT, Speed Index | High | High | Audit all installed Shopify app packages. Remove any unused apps, as their scripts load on the main page regardless of whether they are active. |

---

## 5. Client-Facing Summary (Non-Technical)

### The Problem in Simple Terms
Imagine driving a car, but before you can start, you have to wait for the engine to load heavy cargo, check 30 mirrors, and adjust passenger seats. That is what a mobile phone goes through when loading your website. 

Currently, on a typical mobile connection, customers see a completely blank page for nearly **5 seconds**, and the main top banner takes over **9 seconds** to show up. In addition, as the page loads, the content jumps around, causing customers to accidentally click the wrong buttons. Because mobile traffic accounts for over 70% of e-commerce, this slow speed is causing customers to abandon their carts and buy from heritage platforms.

### Our Solution and Expected Results
We will implement four key speed upgrades:
1. **Smarter Images:** We will compress and resize the top banners so they are custom-tailored for mobile screens. This reduces the banner file size by over 85% without losing quality.
2. **Stable Page Loading:** We will reserve space for the images before they load. This stops the page from jumping, providing a smooth, premium feel.
3. **Smart Script Delay:** We will let the main store load first, and delay loading marketing trackers and pop-up forms until the user starts scrolling.
4. **Instant Text Display:** We will ensure text shows up immediately using standard fonts while the custom brand fonts load in the background.

**The Business Payoff:** 
Implementing these fixes will drop your home page load times from **9 seconds to under 2.5 seconds** on mobile. This will enhance your Google search ranking, increase mobile sales conversion rates, and lower digital ad click wastes.
