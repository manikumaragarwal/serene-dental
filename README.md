# 🦷 Serene Dental Website

A professional, modern dental website template perfect for attracting local clients.

## 🚀 Quick Start (5 Minutes)

### Deploy to Netlify NOW:

1. **Download this folder** to your computer
2. Go to https://app.netlify.com/drop
3. **Drag the entire folder** onto the page
4. Your site is LIVE! 🎉

You'll get a free URL like: `https://your-site-name.netlify.app`

## ⚠️ CRITICAL: Before Showing to Clients

Open `index.html` and make these 3 changes:

### 1. Remove Line 9 (Canva SDK)
```html
<!-- DELETE THIS LINE: -->
<script src="/_sdk/element_sdk.js"></script>
```

### 2. Update WhatsApp Number (Line 1681)
```javascript
// FIND:
const whatsappNumber = '15551234567';

// CHANGE TO your actual WhatsApp business number:
const whatsappNumber = '12345678900'; // No + or spaces!
```

### 3. Update Contact Info (Lines 1471-1478)
```javascript
clinic_name: 'YOUR CLINIC NAME',
clinic_phone: '+1 (555) 123-4567',
clinic_email: 'your@email.com',
clinic_address: 'Your actual address'
```

That's it! You're ready to show clients.

## 📁 Files Included

- `index.html` - Your complete website
- `netlify.toml` - Netlify configuration (keeps this!)
- `SETUP_GUIDE.md` - Detailed instructions
- `CLIENT_PITCH.md` - How to sell to dentists

## 🎯 Features

✅ Modern, professional design
✅ Mobile responsive
✅ Dark mode toggle
✅ WhatsApp booking integration
✅ SEO optimized structure
✅ Fast loading
✅ No backend required
✅ Free to host

## 💰 Pricing for Dentists

**Suggested pricing:**
- Website Setup: $500-800 one-time
- Monthly Maintenance: $50-100/month
- Custom Domain: $15/year (pass through cost)

See `CLIENT_PITCH.md` for the full sales strategy.

## 📱 Custom Domain Setup

After deployment:
1. Click "Domain settings" in Netlify
2. Click "Add custom domain"
3. Buy domain or connect existing
4. SSL automatically enabled (free HTTPS)

Popular domains:
- yourdentalclinic.com
- drnamedentalcare.com
- citydentalclinic.com

## 🔧 Customization

### Change Colors
Edit line 16-30 in `index.html`:
```javascript
colors: {
  sage: '#7A9E9F',  // Main brand color
  cream: '#FAFAF8', // Background
  // Change these to client's brand colors
}
```

### Add Client Logo
Replace line 509-514 with:
```html
<img src="logo.png" alt="Client Name" class="h-10">
```

### Update Services
Edit the `services` array starting at line 875. Add/remove services as needed.

## 📊 Analytics Setup

Add Google Analytics (Free):
1. Create account at https://analytics.google.com
2. Get tracking ID (G-XXXXXXXXXX)
3. Add this after `<head>` tag:

```html
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXXXX');
</script>
```

## 🆘 Need Help?

Read the detailed `SETUP_GUIDE.md` for:
- Complete customization guide
- SEO optimization tips
- Troubleshooting
- Client pitch strategy

## ✅ Pre-Client Checklist

Before showing to dentists:

- [ ] WhatsApp number updated
- [ ] Contact info updated
- [ ] Canva SDK removed
- [ ] Tested on mobile
- [ ] All links work
- [ ] Images load properly
- [ ] Professional email ready

## 🎨 Demo

Your site will look like this professional dental website:
- Clean, modern design
- Easy navigation
- Mobile-first approach
- Professional imagery
- Clear call-to-actions

## 📞 Contact Form Options

**Current:** WhatsApp integration (works immediately)

**Alternative:** Switch to email forms:
- Netlify Forms (100/month free)
- Google Forms (unlimited, free)
- FormSpree (50/month free)

Instructions in `SETUP_GUIDE.md`

## 🚀 Ready to Land Clients!

This website is:
1. Production-ready
2. Mobile responsive
3. SEO optimized
4. Fast & secure
5. Easy to customize

Just update the contact info and you can start pitching to dentists today!

---

**Need updates?** Just edit `index.html`, save, and drag the folder to Netlify drop again. Your changes go live instantly.

**Want to sell more?** See `CLIENT_PITCH.md` for proven sales strategies and pricing packages.

Good luck! 🦷✨
