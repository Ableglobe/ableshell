## This is Liam's website.

This is a [Next.js](https://nextjs.org/) project bootstrapped with [`create-next-app`](https://github.com/vercel/next.js/tree/canary/packages/create-next-app).

## Inspired/Tweaked, forked from turtleshell.me by Sasha Thomas https://github.com/sashathomas/turtleshell 

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/basic-features/font-optimization) to automatically optimize and load Inter, a custom Google Font.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js/) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/deployment) for more details.

## Deploy with Apache2

This project is configured for static export, making it compatible with Apache2 hosting.

### Step 1: Build the Static Site

First, build the project to generate static files:

```bash
npm install
npm run build
```

This creates an `out` directory containing all static files.

### Step 2: Copy Files to Apache Web Directory

Copy the contents of the `out` directory to your Apache web root:

```bash
sudo cp -r out/* /var/www/html/
# Or for a specific virtual host:
sudo cp -r out/* /var/www/your-site/
```

### Step 3: Configure Apache Virtual Host

Create or edit an Apache virtual host configuration:

```bash
sudo nano /etc/apache2/sites-available/your-site.conf
```

Add the following configuration:

```apache
<VirtualHost *:80>
    ServerName your-domain.com
    DocumentRoot /var/www/your-site

    <Directory /var/www/your-site>
        Options FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>

    # Handle client-side routing (SPA fallback)
    <IfModule mod_rewrite.c>
        RewriteEngine On
        RewriteBase /
        RewriteRule ^index\.html$ - [L]
        RewriteCond %{REQUEST_FILENAME} !-f
        RewriteCond %{REQUEST_FILENAME} !-d
        RewriteRule . /index.html [L]
    </IfModule>

    ErrorLog ${APACHE_LOG_DIR}/error.log
    CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
```

### Step 4: Enable Required Modules and Site

```bash
# Enable rewrite module for client-side routing
sudo a2enmod rewrite

# Enable the site
sudo a2ensite your-site.conf

# Restart Apache
sudo systemctl restart apache2
```

### Step 5: (Optional) Enable HTTPS with Let's Encrypt

```bash
sudo apt install certbot python3-certbot-apache
sudo certbot --apache -d your-domain.com
```

### Note on Base Path

The current `next.config.js` has `basePath: "/nextjs-github-pages"` configured. If you're hosting at the root of your domain, update `next.config.js`:

```javascript
const nextConfig = {
    output: "export",
    // basePath removed for root hosting
    images: {
        unoptimized: true,
    },
};
```

Then rebuild the project before deploying.
