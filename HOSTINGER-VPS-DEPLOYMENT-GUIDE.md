# Hostinger VPS Deployment Guide
## Deploy Second Support Accounting Platform on Your Own VPS

This guide will help you deploy your Second Support accounting platform on Hostinger VPS with PostgreSQL database.

---

## PART 1: Prepare Your VPS Server

### 1.1 Connect to Your Hostinger VPS
```bash
# SSH into your VPS (replace with your details)
ssh root@your-vps-ip-address
# or
ssh username@your-vps-ip-address
```

### 1.2 Update System Packages
```bash
# Update package lists
apt update && apt upgrade -y

# Install essential packages
apt install -y curl wget git nginx certbot python3-certbot-nginx
```

### 1.3 Install Node.js 20
```bash
# Install Node.js 20.x
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
apt-get install -y nodejs

# Verify installation
node --version
npm --version
```

### 1.4 Install PostgreSQL
```bash
# Install PostgreSQL
apt install -y postgresql postgresql-contrib

# Start and enable PostgreSQL
systemctl start postgresql
systemctl enable postgresql

# Create database and user
sudo -u postgres psql << EOF
CREATE DATABASE second_support_db;
CREATE USER second_support_user WITH PASSWORD 'your_secure_password_here';
GRANT ALL PRIVILEGES ON DATABASE second_support_db TO second_support_user;
ALTER USER second_support_user CREATEDB;
\q
EOF
```

---

## PART 2: Download and Deploy Your Application

### 2.1 Download Project Files
**Option A: From Replit (if you haven't uploaded to GitHub)**
1. Download ZIP from Replit (three dots menu → Download as ZIP)
2. Upload ZIP to your VPS using SCP:
```bash
# From your local machine
scp second-support-project.zip root@your-vps-ip:/home/
```

**Option B: From GitHub (if you've uploaded to GitHub)**
```bash
# Clone from GitHub
cd /home/
git clone https://github.com/YOUR_USERNAME/second-support-accounting.git
cd second-support-accounting
```

### 2.2 Extract and Setup (if using ZIP)
```bash
cd /home/
unzip second-support-project.zip
cd second-support-accounting  # or your extracted folder name
```

### 2.3 Install Dependencies and Build
```bash
# Install all dependencies
npm install

# Build the production version
npm run build

# Verify build completed successfully
ls -la dist/
```

---

## PART 3: Configure Environment Variables

### 3.1 Create Production Environment File
```bash
# Create .env file
nano .env
```

### 3.2 Add Environment Variables
```env
# Production Configuration
NODE_ENV=production
PORT=3000

# Database Configuration (replace with your actual password)
DATABASE_URL=postgresql://second_support_user:your_secure_password_here@localhost:5432/second_support_db

# Session Security (generate a secure random string)
SESSION_SECRET=your_super_secure_session_secret_minimum_32_characters_long

# Optional: App Configuration
APP_NAME=Second Support Accounting
COMPANY_NAME=VoM Company
```

### 3.3 Generate Secure Session Secret
```bash
# Generate a secure session secret
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
# Copy the output and use it as SESSION_SECRET in your .env file
```

---

## PART 4: Setup Database Tables

### 4.1 Initialize Database Schema
```bash
# Push database schema
npm run db:push

# Verify tables were created
sudo -u postgres psql -d second_support_db -c "\dt"
```

### 4.2 Create Demo User (Optional)
```bash
# Connect to database
sudo -u postgres psql -d second_support_db

# Create demo user
INSERT INTO company_users (id, email, password, company_id, company_name, first_name, last_name, is_active) 
VALUES ('demo-user-123', 'demo@company.com', '$2b$10$P9ENS6lzhMYXn/j3aY0G4env.xQ6w2HTUe2NULY0w7yScHyYICjxe', 'vomcompany', 'VoM Company', 'Demo', 'User', true);

# Exit database
\q
```

---

## PART 5: Setup Process Manager (PM2)

### 5.1 Install PM2
```bash
# Install PM2 globally
npm install -g pm2

# Create PM2 ecosystem file
nano ecosystem.config.js
```

### 5.2 PM2 Configuration
```javascript
module.exports = {
  apps: [{
    name: 'second-support-accounting',
    script: 'dist/index.js',
    instances: 1,
    autorestart: true,
    watch: false,
    max_memory_restart: '1G',
    env: {
      NODE_ENV: 'production',
      PORT: 3000
    }
  }]
};
```

### 5.3 Start Application with PM2
```bash
# Start the application
pm2 start ecosystem.config.js

# Save PM2 configuration
pm2 save

# Setup PM2 to start on system boot
pm2 startup

# Check application status
pm2 status
pm2 logs second-support-accounting
```

---

## PART 6: Configure Nginx Reverse Proxy

### 6.1 Create Nginx Configuration
```bash
# Create site configuration
nano /etc/nginx/sites-available/second-support
```

### 6.2 Nginx Configuration File
```nginx
server {
    listen 80;
    server_name your-domain.com www.your-domain.com;  # Replace with your domain

    # Serve static files directly
    location /uploads/ {
        alias /home/second-support-accounting/uploads/;
        expires 1y;
        add_header Cache-Control "public, immutable";
    }

    # Proxy API requests to Node.js
    location /api/ {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;
    }

    # Serve React app for all other requests
    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;

        # Handle React Router
        try_files $uri $uri/ @fallback;
    }

    location @fallback {
        proxy_pass http://localhost:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### 6.3 Enable Site and Start Nginx
```bash
# Enable the site
ln -s /etc/nginx/sites-available/second-support /etc/nginx/sites-enabled/

# Test Nginx configuration
nginx -t

# Start and enable Nginx
systemctl start nginx
systemctl enable nginx

# Restart Nginx
systemctl restart nginx
```

---

## PART 7: Setup SSL Certificate (HTTPS)

### 7.1 Install SSL Certificate
```bash
# Make sure your domain points to your VPS IP first
# Then run certbot
certbot --nginx -d your-domain.com -d www.your-domain.com

# Test automatic renewal
certbot renew --dry-run
```

---

## PART 8: Configure Firewall

### 8.1 Setup UFW Firewall
```bash
# Enable UFW
ufw enable

# Allow SSH (important - don't lock yourself out!)
ufw allow ssh
ufw allow 22

# Allow HTTP and HTTPS
ufw allow 80
ufw allow 443

# Allow PostgreSQL (only from localhost)
ufw allow from 127.0.0.1 to any port 5432

# Check firewall status
ufw status
```

---

## PART 9: Final Testing and Verification

### 9.1 Test Application
```bash
# Check if application is running
pm2 status

# Check application logs
pm2 logs second-support-accounting

# Test local access
curl -I http://localhost:3000/health

# Test external access
curl -I http://your-domain.com/health
```

### 9.2 Verify All Services
```bash
# Check Nginx status
systemctl status nginx

# Check PostgreSQL status
systemctl status postgresql

# Check PM2 processes
pm2 list

# Test database connection
sudo -u postgres psql -d second_support_db -c "SELECT COUNT(*) FROM company_users;"
```

### 9.3 Access Your Application
1. Open browser and go to: `https://your-domain.com`
2. You should see the VoM login page
3. Login with demo credentials:
   - Email: `demo@company.com`
   - Password: `demo123`

---

## PART 10: Maintenance and Monitoring

### 10.1 Regular Maintenance Commands
```bash
# Update application (when you have new code)
cd /home/second-support-accounting
git pull  # if using git
npm install
npm run build
pm2 restart second-support-accounting

# Backup database
sudo -u postgres pg_dump second_support_db > backup_$(date +%Y%m%d_%H%M%S).sql

# View application logs
pm2 logs second-support-accounting

# Monitor system resources
htop
df -h
free -m
```

### 10.2 Automated Backups (Optional)
```bash
# Create backup script
nano /home/backup_db.sh
```

```bash
#!/bin/bash
# Database backup script
BACKUP_DIR="/home/backups"
DB_NAME="second_support_db"
DATE=$(date +%Y%m%d_%H%M%S)

mkdir -p $BACKUP_DIR
sudo -u postgres pg_dump $DB_NAME > $BACKUP_DIR/backup_$DATE.sql

# Keep only last 7 days of backups
find $BACKUP_DIR -name "backup_*.sql" -mtime +7 -delete
```

```bash
# Make script executable
chmod +x /home/backup_db.sh

# Add to crontab for daily backups
crontab -e
# Add this line: 0 2 * * * /home/backup_db.sh
```

---

## Troubleshooting Common Issues

### Issue: Application Won't Start
**Solutions:**
```bash
# Check logs
pm2 logs second-support-accounting

# Check environment variables
cat .env

# Verify database connection
npm run db:push

# Restart application
pm2 restart second-support-accounting
```

### Issue: Database Connection Failed
**Solutions:**
```bash
# Check PostgreSQL status
systemctl status postgresql

# Test database connection
sudo -u postgres psql -d second_support_db

# Verify DATABASE_URL format
echo $DATABASE_URL
```

### Issue: 502 Bad Gateway
**Solutions:**
```bash
# Check if app is running on port 3000
netstat -tlnp | grep 3000

# Check Nginx configuration
nginx -t

# Restart services
pm2 restart second-support-accounting
systemctl restart nginx
```

### Issue: SSL Certificate Problems
**Solutions:**
```bash
# Renew certificate
certbot renew

# Check certificate status
certbot certificates

# Test nginx configuration
nginx -t
```

---

## Security Best Practices

1. **Change Default Passwords**: Update PostgreSQL and user passwords
2. **Regular Updates**: Keep system and packages updated
3. **Firewall**: Only open necessary ports
4. **Backup Strategy**: Implement regular database backups
5. **SSL Certificate**: Always use HTTPS in production
6. **Environment Variables**: Never commit .env files to version control
7. **User Permissions**: Don't run applications as root
8. **Log Monitoring**: Regularly check application and system logs

---

## Performance Optimization

1. **PM2 Clustering**: Scale to multiple CPU cores
2. **Nginx Caching**: Add caching for static assets
3. **Database Indexing**: Add indexes for frequently queried columns
4. **File Compression**: Enable gzip in Nginx
5. **CDN**: Use CDN for static assets if needed

---

## Success Checklist

- [ ] ✅ VPS server updated and configured
- [ ] ✅ Node.js 20 installed
- [ ] ✅ PostgreSQL installed and configured
- [ ] ✅ Application files uploaded and built
- [ ] ✅ Environment variables configured
- [ ] ✅ Database schema initialized
- [ ] ✅ Demo user created
- [ ] ✅ PM2 process manager configured
- [ ] ✅ Nginx reverse proxy configured
- [ ] ✅ SSL certificate installed
- [ ] ✅ Firewall configured
- [ ] ✅ Application accessible via domain
- [ ] ✅ Login functionality tested
- [ ] ✅ All features working properly

**Congratulations! Your Second Support accounting platform is now live on your own Hostinger VPS!**

**Application URL**: `https://your-domain.com`
**Admin Login**: `demo@company.com` / `demo123`