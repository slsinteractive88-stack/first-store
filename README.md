# First Store - Revenue-Generating Platform

This is your first Netlify-hosted storefront with automated content management via **Netlify CMS** and **GitHub Actions**.

## 🚀 Quick Start

### 1. Initialize Git Repository
```bash
cd ~/hermes/web-stores/first-store
git init
git add .
git commit -m "Initial setup for First Store"

# Create a remote repository (e.g., on GitHub)
git remote add origin https://github.com/YOUR_USERNAME/first-store.git
git push -u origin main
```

### 2. Create Netlify Account & Project
1. Go to [Netlify](https://www.netlify.com)
2. Sign up (free tier available)
3. Create a new site and connect your GitHub repository

### 3. Configure Environment Variables
In your Netlify dashboard, add these environment variables:
- `NETLIFY_SITE_ID`: Your site ID (found in Netlify dashboard)
- `NETLIFY_AUTH_TOKEN`: Your auth token (generate at https://app.netlify.com/settings/tokens)
- `GITHUB_TOKEN`: Your GitHub PAT (already saved in `.env`)

### 4. Deploy
Netlify will automatically build and deploy your site when you push to the `main` branch.

## 📋 What's Included

- **HTML5 Template**: Clean, responsive design ready for customization
- **Netlify CMS Integration**: Automatic content management from your browser
- **GitHub Actions CI/CD**: Automated deployment pipeline
- **Environment Configuration**: Pre-configured `.env` file with your GitHub PAT

## 🎯 Next Steps

1. **Push to Git**: Initialize the repository and push your code
2. **Connect Netlify**: Link your GitHub repo in Netlify dashboard
3. **Add Content**: Use the admin panel to add your first product/service
4. **Go Live**: Your site will automatically deploy with your new content

## 💡 Customization Tips

- Edit `index.html` to customize the design
- Update `content/config.yml` for Netlify CMS settings
- Modify `.github/workflows/deploy.yml` to adjust deployment behavior

## 📊 Monitoring & Analytics

Your site is now ready for traffic. Consider adding:
- Google Analytics (in Netlify dashboard)
- Custom tracking pixels
- Revenue analytics tools

## 🛠️ Tech Stack

- **Frontend**: HTML5, CSS3
- **CMS**: Netlify CMS (formerly Decap CMS)
- **Hosting**: Netlify (Free tier, scales to Pro at ~$15/month)
- **CI/CD**: GitHub Actions (Automated deployment)

## 📞 Support

For help or questions, check the [Netlify CMS documentation](https://www.netlifycms.org/docs/) and your Netlify dashboard.

---

**Ready to earn your first $1?** 🎉
Edit the admin panel and add your first product, service, or content piece.
