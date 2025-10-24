# Deployment Guide - Ahmed Azeez Hasan Website

## Quick Start (5 minutes)

### Option 1: GitHub Pages (Recommended)

1. **Create a GitHub account** (if you don't have one)
   - Visit https://github.com/signup
   - Complete the registration process

2. **Create a new repository**
   - Click "+" in top right corner → New repository
   - Name it: `ahmed-azeez-blog` (or any name you prefer)
   - Choose "Public" for visibility
   - Click "Create repository"

3. **Upload files to GitHub**
   - Click "uploading an existing file" link
   - Drag and drop all project files
   - Add commit message: "Initial commit"
   - Click "Commit changes"

4. **Enable GitHub Pages**
   - Go to repository Settings → Pages
   - Under "Build and deployment":
     - Source: Deploy from a branch
     - Branch: main
     - Folder: / (root)
   - Click Save

5. **Access your website**
   - Your site will be at: `https://yourusername.github.io/ahmed-azeez-blog/`
   - Wait 1-2 minutes for GitHub to build and deploy

### Option 2: Netlify (Even Easier)

1. **Visit netlify.com** and sign up with GitHub
2. **Click "New site from Git"**
3. **Select your repository** (after uploading to GitHub)
4. **Configure build settings:**
   - Build command: (leave empty)
   - Publish directory: (leave empty)
5. **Click Deploy**
6. Your site will be live in seconds!

### Option 3: Vercel

1. **Visit vercel.com** and sign up with GitHub
2. **Import your GitHub repository**
3. **Click Deploy**
4. Your site will be live immediately!

## Customization Before Deployment

### 1. Update Personal Information

**In index.html:**
```html
<h1>Your Full Name</h1>
<p>Your Title | Your Affiliation</p>
```

**In about.html:**
- Update biography section
- Update education and experience
- Update skills and competencies

**In contact.html:**
- Update email address
- Update LinkedIn profile URL
- Update location and timezone

**In all HTML files:**
- Update footer with your information
- Update social media links

### 2. Add Your Photo

1. Prepare a headshot photo (JPG or PNG, 400x400px recommended)
2. Save as `assets/images/headshot.jpg`
3. Repeat for Open Graph image as `assets/images/og-image.jpg`

### 3. Update Content

**Blog Posts:**
- Edit existing posts in `posts/` folder
- Add new posts following the same template
- Update blog.html with new post metadata

**Publications:**
- Edit the publications array in `publications.html`
- Add your actual publications
- Update publication types and years

**Research:**
- Update research.html with your actual research areas
- Update projects.html with your projects
- Update thesis.html with your thesis information

**CV:**
- Edit cv.html with your actual information
- Update education, experience, skills, publications

### 4. Update Meta Tags

In each HTML file, update:
```html
<meta name="description" content="Your description here">
<meta property="og:title" content="Your Title">
<meta property="og:description" content="Your description">
<meta property="og:url" content="https://yourdomain.com">
```

## Domain Setup

### Using a Custom Domain

**With GitHub Pages:**
1. Buy a domain from GoDaddy, Namecheap, etc.
2. In your domain registrar, update DNS settings:
   - Type: A
   - Name: @
   - Value: 185.199.108.153 (GitHub's IP)
3. In GitHub repository Settings → Pages:
   - Custom domain: yourdomain.com
   - Check "Enforce HTTPS"

**With Netlify:**
1. Buy a domain from any registrar
2. In Netlify, go to Domain settings
3. Add your custom domain
4. Update DNS records as instructed

**With Vercel:**
1. Buy a domain from any registrar
2. In Vercel, go to Settings → Domains
3. Add your custom domain
4. Update DNS records as instructed

## Testing Before Going Live

1. **Test locally:**
   ```bash
   python -m http.server 8000
   # Visit http://localhost:8000
   ```

2. **Check all links:**
   - Navigation links work
   - Internal page links work
   - External links open correctly

3. **Test responsive design:**
   - Open in Chrome DevTools (F12)
   - Test on mobile (375px), tablet (768px), desktop (1920px)
   - Check that layout adapts properly

4. **Test dark mode:**
   - Click the moon icon in header
   - Verify dark mode activates
   - Refresh page—dark mode should persist

5. **Test forms:**
   - Fill out contact form
   - Verify validation works
   - Test email submission

6. **Test browser compatibility:**
   - Chrome/Edge
   - Firefox
   - Safari
   - Mobile browsers

7. **Check accessibility:**
   - Use keyboard to navigate (Tab key)
   - Verify all interactive elements are reachable
   - Check color contrast
   - Verify alt text on images

8. **Test performance:**
   - Use Google PageSpeed Insights
   - Check Lighthouse scores
   - Verify images load quickly

## Post-Deployment

### 1. Monitor Performance
- Check Google Analytics (add tracking ID to index.html)
- Monitor uptime with Uptime Robot
- Track SEO with Google Search Console

### 2. Keep Content Updated
- Update blog regularly
- Add new publications
- Update research projects
- Keep CV current

### 3. Backup Your Site
- Keep a local copy of all files
- Use Git for version control
- Backup database if using one (not applicable for static site)

### 4. Security
- Enable HTTPS (automatic with GitHub Pages, Netlify, Vercel)
- Keep contact form secure (use server-side validation if adding backend)
- Regularly update any external dependencies

## Troubleshooting

### Site Not Appearing
- Wait 2-5 minutes for initial deployment
- Check that files are in correct location
- Verify index.html exists in root directory
- Check GitHub Pages settings

### Links Not Working
- Verify file names match exactly (case-sensitive)
- Check relative paths (use ../ to go up directories)
- Test in different browsers

### Images Not Showing
- Verify image files exist in assets/images/
- Check image paths in HTML
- Use absolute paths if needed

### Dark Mode Not Working
- Clear browser cache
- Check browser console for JavaScript errors
- Verify assets/js/main.js is loading

### Styling Issues
- Clear browser cache (Ctrl+Shift+Delete)
- Check that Tailwind CDN is loading
- Verify custom CSS in assets/css/style.css

## Advanced: Adding a Backend

If you want to add backend functionality (e.g., email form submission, database):

1. **Option A: Formspree**
   - Update contact form action to Formspree endpoint
   - No backend needed, form submissions via email

2. **Option B: Netlify Forms**
   - Add `netlify` attribute to form
   - Netlify handles submissions automatically

3. **Option C: Custom Backend**
   - Use Node.js/Express, Python/Flask, etc.
   - Deploy to Heroku, Railway, or similar
   - Update form action to backend endpoint

## Getting Help

- GitHub Pages Help: https://docs.github.com/en/pages
- Netlify Docs: https://docs.netlify.com/
- Vercel Docs: https://vercel.com/docs
- Web Accessibility: https://www.w3.org/WAI/

---

**Your website is ready to go live! 🚀**

For questions, refer to the main README.md file.
