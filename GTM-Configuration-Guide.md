# GTM + GA4 Implementation Guide for İstanbul Yerel Haberler

## 🚀 Phase 1: Install GTM Snippets

### Step 1: Replace GTM-XXXXXXX with your actual GTM Container ID
- Get your real GTM Container ID from Google Tag Manager
- Replace `GTM-XXXXXXX` in both snippets with your actual ID

### Step 2: Add Head Snippet
Add this code immediately after the opening `<head>` tag on ALL pages:

```html
<!-- Google Tag Manager -->
<script>(function(w,d,s,l,i){w[l]=w[l]||[];w[l].push({'gtm.start':
new Date().getTime(),event:'gtm.js'});var f=d.getElementsByTagName(s)[0],
j=d.createElement(s),dl=l!='dataLayer'?'&l='+l:'';j.async=true;j.src=
'https://www.googletagmanager.com/gtm.js?id='+i+dl;f.parentNode.insertBefore(j,f);
})(window,document,'script','dataLayer','GTM-XXXXXXX');</script>
<!-- End Google Tag Manager -->
```

### Step 3: Add Body Snippet
Add this code immediately after the opening `<body>` tag on ALL pages:

```html
<!-- Google Tag Manager (noscript) -->
<noscript><iframe src="https://www.googletagmanager.com/ns.html?id=GTM-XXXXXXX"
height="0" width="0" style="display:none;visibility:hidden"></iframe></noscript>
<!-- End Google Tag Manager (noscript) -->
```

## ⚙️ Phase 2: Configure GTM Container

### Variables to Create:
1. **GA4 Measurement ID** (Constant)
   - Value: `G-XXXXXXXXXX` (replace with your actual GA4 Measurement ID)

2. **Outbound Click URL** (Auto-Event Variable)
   - Type: Click URL

### Triggers to Create:
1. **Trigger – All Pages** (Page View)
   - Fire On: All Page Views

2. **Trigger – Newsletter Submit** (Form Submission)
   - Fire on Some Forms
   - Condition: Form Classes contains `newsletter` OR Form ID contains `subscribe`

3. **Trigger – Newsletter Button Click** (Click All Elements)
   - Condition: Click Text contains `Abone` OR Click Classes contains `newsletter-btn`

4. **Trigger – Outbound Links** (Click Just Links)
   - Condition: Click URL does not contain `istanbulyerelhaberler.com`
   - Wait for Tags: 2000ms

5. **Trigger – Scroll Depth** (Scroll Depth)
   - Vertical: 25, 50, 75, 90
   - Fire On: All Pages

### Tags to Create:
1. **GA4 – Configuration** (Google Tag)
   - ID: `{{GA4 Measurement ID}}`
   - Send Page View: ON
   - Trigger: All Pages

2. **GA4 – Event: newsletter_signup** (Google Tag)
   - Event Name: `newsletter_signup`
   - Parameters: method = form_submission
   - Trigger: Newsletter Submit

3. **GA4 – Event: newsletter_button_click** (Google Tag)
   - Event Name: `newsletter_button_click`
   - Parameters: button_text = `{{Click Text}}`
   - Trigger: Newsletter Button Click

4. **GA4 – Event: outbound_click** (Google Tag)
   - Event Name: `outbound_click`
   - Parameters: link_url = `{{Outbound Click URL}}`
   - Trigger: Outbound Links

5. **GA4 – Event: scroll_milestone** (Google Tag)
   - Event Name: `scroll_milestone`
   - Parameters: percent_scrolled = `{{Scroll Depth Threshold}}`
   - Trigger: Scroll Depth

### Built-in Variables to Enable:
- Click Element, Click Classes, Click ID, Click Text, Click URL
- Form Element, Form Classes, Form ID
- Scroll Depth Threshold
- Page URL, Page Path, Page Hostname

## 📊 Phase 3: GA4 Reports Setup

### Navigation Path Analysis:
1. Go to GA4 > Explore > Path Exploration
2. Save as "Navigation Flow — İstanbul Yerel Haberler"
3. Change Start Point to "Ending Point" on popular articles to see discovery paths

### Newsletter Conversion Funnel:
1. GA4 > Explore > Funnel Exploration
2. 4 steps: session_start → scroll_milestone → newsletter_button_click → newsletter_signup
3. Save as "Newsletter Conversion Funnel"

## 🔍 Phase 4: Validation Steps

### Tag Assistant Testing:
1. GTM > Preview > Enter site URL > Connect
2. Load article page → Confirm GA4 Configuration tag fires
3. Click newsletter button → Confirm newsletter_button_click fires
4. Submit newsletter form → Confirm newsletter_signup fires
5. Click external link → Confirm outbound_click fires with correct link_url
6. Scroll article → Confirm scroll_milestone fires at 25, 50, 75, 90
7. GA4 > Admin > DebugView → Confirm all events appear in real-time

## 🎯 Key Reports to Monitor:

### User Navigation Paths:
- **GA4 > Reports > Engagement > Pages and screens**
- **GA4 > Explore > Path Exploration** (saved report above)

### Newsletter Performance:
- **GA4 > Reports > Acquisition > Traffic acquisition**
- **GA4 > Explore > Funnel Exploration** (saved report above)

### Content Engagement:
- **GA4 > Reports > Engagement > Events** (scroll_milestone events)
- **GA4 > Reports > Engagement > Conversions** (newsletter_signup events)

## ⚠️ Important Notes:

1. **DO NOT** have both GTM GA4 tag AND direct GA4 snippet in HTML - this causes duplicate data
2. **Wait 24-48 hours** for standard reports to populate with meaningful data
3. **Test thoroughly** in Tag Assistant before publishing
4. **Publish container** with version name "Initial GA4 implementation"

## 📱 Mobile-Specific Considerations:

Your site has WhatsApp integration - ensure outbound link tracking captures:
- WhatsApp contact links
- Social media links (Facebook, Instagram, Twitter/X, YouTube)
- External news sources

## 🔧 Troubleshooting:

- **No page views**: Check GTM container ID and GA4 Measurement ID
- **No events firing**: Verify trigger conditions match actual HTML elements
- **Duplicate data**: Remove any direct GA4 snippets if using GTM
- **Missing outbound links**: Check Click URL trigger conditions

## 📈 Success Metrics:

Track these key metrics in GA4:
- **Page views per session** (content engagement)
- **Newsletter conversion rate** (audience building)
- **Scroll depth completion** (content quality)
- **Outbound click patterns** (user interests)
