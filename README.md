# DreamGlow Quiz - Shopify & Klaviyo Integration

A premium interactive quiz funnel for the DreamGlow sleep & skin supplement, built for Shopify with Klaviyo email marketing integration.

## Overview

This quiz assesses users' sleep and skin health patterns, provides personalized feedback with animated visualizations, and recommends the DreamGlow supplement with a discount offer.

## Features

- **5-Question Assessment**: Sleep duration, bedtime, skin feel, stress level, supplement usage
- **Real-time Visual Feedback**: Animated SVG visualizations after each answer
- **Personalized Results**: Score breakdown with critical deficiency identification
- **Klaviyo Integration**: Tracks quiz events and stores results as profile properties
- **Email Template**: Ready-to-use Klaviyo email template for quiz promotion
- **Dark Luxury Design**: Premium aesthetic with gold accents
- **Mobile Responsive**: Optimized for all devices
- **No Dependencies**: Pure vanilla HTML/CSS/JS

## Files

```
cyraquiz/
├── demo.html                    # Standalone demo (open in browser)
├── email-quiz-teaser.html       # Klaviyo email template
├── README.md                    # This file
└── sections/
    └── quiz-dreamglow.liquid    # Shopify theme section
```

## Installation

### Shopify Theme

1. Copy `sections/quiz-dreamglow.liquid` to your theme's `/sections/` folder
2. Add the section to a page template:
   ```liquid
   {% section 'quiz-dreamglow' %}
   ```
3. Customize via Theme Editor (colors, text, product, discount code)

### Klaviyo Email

1. Create a new email in Klaviyo
2. Choose "Code your own" template
3. Paste contents of `email-quiz-teaser.html`
4. Update the CTA URL to your quiz page
5. Set up a flow targeting non-buyers

## Klaviyo Integration

### Events Tracked

| Event | Trigger |
|-------|---------|
| `Started DreamGlow Quiz` | User clicks "Start" |
| `Completed DreamGlow Quiz` | User finishes all questions |

### Profile Properties Set

| Property | Type | Description |
|----------|------|-------------|
| `Quiz_Sleep_Score` | Number | Average of Q1 + Q2 (0-3) |
| `Quiz_Skin_Score` | Number | Q3 score (0-3) |
| `Quiz_Recovery_Score` | Number | Average of Q4 + Q5 (0-3) |
| `Quiz_Total_Score` | Number | Sum of all scores (0-15) |
| `Quiz_Overall_Percent` | Number | Percentage (0-100) |
| `Quiz_Critical_Deficiency` | String | Lowest scoring area name |
| `Quiz_Critical_Deficiency_Category` | String | sleep/skin/recovery |
| `Quiz_Completed_Date` | String | ISO timestamp |

### Segmentation Examples

- **Quiz completers who haven't purchased**: `Quiz_Completed_Date is set` AND `Placed Order zero times`
- **Low sleep score**: `Quiz_Sleep_Score less than 2`
- **High stress deficiency**: `Quiz_Critical_Deficiency equals "Stres Yonetimi"`

## Quiz Flow

```
Intro Screen
    │
    ▼
Question 1: Sleep Duration (5 options)
    │ → Feedback Modal with Battery Visualization
    ▼
Question 2: Bedtime (3 options)
    │ → Feedback Modal with Clock Visualization
    ▼
Question 3: Skin Feel (3 options)
    │ → Feedback Modal with Hydration Visualization
    ▼
Question 4: Stress Level (3 options)
    │ → Feedback Modal with Cortisol Wave Visualization
    ▼
Question 5: Supplement Usage (3 options)
    │ → Feedback Modal with Calendar Visualization
    ▼
Email Capture (optional)
    │
    ▼
Results Screen
    ├── Overall Score (0-100%)
    ├── Category Breakdown (3 progress indicators)
    ├── Critical Deficiency Card
    └── Product Recommendation + Discount CTA
```

## Scoring System

Each answer is scored 1-3:
- **Score 1** (Red): Problematic state
- **Score 2** (Amber): Moderate state
- **Score 3** (Gold): Optimal state

### Deficiency Mapping

| Question | Deficiency | Recommended Ingredient |
|----------|------------|----------------------|
| Sleep Duration | Uyku Suresi | Melisa & Papatya |
| Bedtime | Uyku Zamani | Melisa & Papatya |
| Skin Feel | Cilt Nemlendirme | Hyaluronik Asit |
| Stress Level | Stres Yonetimi | Papatya |
| Supplement Usage | Takviye Rutini | Kolajen + Hyaluronik Asit |

## Customization

### Theme Editor Settings

- Quiz title and subtitle
- Start button text
- Email capture toggle
- Product selection
- Discount code and percentage
- Color scheme (gold, amber, red)

### CSS Variables

```css
--dg-primary-bg: #0A0F1C;
--dg-card-bg: #1F2937;
--dg-gold: #D4AF37;
--dg-amber: #F59E0B;
--dg-red: #EF4444;
--dg-text-primary: #F9FAFB;
--dg-text-secondary: #9CA3AF;
```

## Testing

1. Open `demo.html` in browser for standalone testing
2. On Shopify, add `?utm_source=test` to URL to verify UTM tracking
3. Complete quiz and check Klaviyo profile for properties
4. Verify events in Klaviyo Activity Feed

## License

Proprietary - Cyrasoul

## Support

For questions or issues, contact the development team.
