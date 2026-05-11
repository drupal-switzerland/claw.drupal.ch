# Setup Instructions

This file contains step-by-step instructions to get claw.drupal.ch running locally and deployed to Lagoon.

## Phase 1: Local Development Setup

### 1. Install Prerequisites

**macOS:**
```bash
brew install ddev/ddev/ddev
```

**Linux:**
```bash
curl -fsSL https://ddev.com/install.sh | bash
```

**Windows:**
Download installer from https://ddev.readthedocs.io/en/stable/users/install/ddev-installation/

### 2. Clone and Start

```bash
# Clone repository (or copy these files to your machine)
cd claw-drupal-ch

# Start ddev
ddev start

# Install Drupal via Composer
ddev composer install

# Install Drupal site
ddev drush si standard \
  --site-name="Claw Drupal CH" \
  --account-name=admin \
  --account-pass=admin \
  --yes

# Check installation
ddev drush status
```

### 3. Access Local Site

- **URL:** https://claw-drupal-ch.ddev.site
- **Admin:** https://claw-drupal-ch.ddev.site/user
- **Credentials:** admin / admin

### 4. Configure Lagoon Integration

```bash
# Enable amazee.io integration module
ddev drush en amazeeio -y

# Create Lagoon settings file
cat > web/sites/default/settings.lagoon.php << 'EOF'
<?php
/**
 * Lagoon Database connection.
 */
if (getenv('LAGOON')) {
  $databases['default']['default'] = [
    'driver' => 'mysql',
    'database' => getenv('MARIADB_DATABASE') ?: 'drupal',
    'username' => getenv('MARIADB_USERNAME') ?: 'drupal',
    'password' => getenv('MARIADB_PASSWORD') ?: 'drupal',
    'host' => getenv('MARIADB_HOST') ?: 'mariadb',
    'port' => 3306,
    'prefix' => '',
  ];
}

/**
 * Lagoon reverse proxy settings.
 */
if (getenv('LAGOON')) {
  $settings['reverse_proxy'] = TRUE;
  $settings['reverse_proxy_addresses'] = ['127.0.0.1'];
  $settings['reverse_proxy_header'] = 'HTTP_X_FORWARDED_FOR';
}

/**
 * Trusted host patterns.
 */
if (getenv('LAGOON_ROUTES')) {
  $settings['trusted_host_patterns'] = [
    '^claw\.drupal\.ch$',
    '^.*\.claw-drupal-ch\..*\.lagoon\.cloud$',
  ];
}
EOF

# Include Lagoon settings in main settings
echo "if (file_exists(__DIR__ . '/settings.lagoon.php')) { include __DIR__ . '/settings.lagoon.php'; }" >> web/sites/default/settings.php
```

## Phase 2: Git Repository Setup

### 1. Initialize Git

```bash
git init
git add .
git commit -m "Initial commit: Drupal site for claw.drupal.ch"
```

### 2. Create GitHub Repository

Option A - Via GitHub CLI:
```bash
gh repo create drupal-switzerland/claw-drupal-ch --public --source=. --remote=origin
git push -u origin main
```

Option B - Manual:
1. Go to https://github.com/drupal-switzerland/new
2. Repository name: `claw-drupal-ch`
3. Make it public
4. Don't initialize with README (we have one)
5. Create repository
6. Follow the "push existing repository" instructions

## Phase 3: Lagoon Setup

### 1. Install Lagoon CLI

**macOS:**
```bash
brew install lagoon
```

**Linux:**
```bash
curl -sL https://github.com/uselagoon/lagoon-cli/releases/latest/download/lagoon-cli-linux-amd64 -o /usr/local/bin/lagoon
chmod +x /usr/local/bin/lagoon
```

### 2. Configure Lagoon CLI

```bash
# Add Lagoon instance (adjust for your Lagoon setup)
lagoon config add -l amazeeio -g https://api.lagoon.amazeeio.cloud/graphql -H ssh.lagoon.amazeeio.cloud -P 32222

# Login
lagoon login
```

### 3. Create Lagoon Project

```bash
# Create project
lagoon add project -p claw-drupal-ch -g https://github.com/drupal-switzerland/claw-drupal-ch.git

# Add deploy target
lagoon add deployment -p claw-drupal-ch -n production -b main

# Add production environment
lagoon add environment -p claw-drupal-ch -e production
```

### 4. Configure SSH Access

```bash
# Add your SSH key to Lagoon (if not already done)
lagoon add sshkey --name "My Key" --pubkey "$(cat ~/.ssh/id_rsa.pub)"

# Test SSH access
ssh -p 32222 lagoon@ssh.lagoon.amazeeio.cloud
```

### 5. Deploy

```bash
# Push to trigger deployment
git push origin main

# Monitor deployment
lagoon list deployments -p claw-drupal-ch

# Once deployed, check logs
lagoon logs -p claw-drupal-ch -e production
```

## Phase 4: Post-Deployment

### 1. Verify Site

```bash
# Check site is accessible
curl -I https://claw.drupal.ch

# SSH into production
lagoon ssh -p claw-drupal-ch -e production

# Check Drupal status
drush status
```

### 2. Set Production Configuration

```bash
# Set production environment variables via Lagoon UI or CLI:
lagoon add variable -p claw-drupal-ch -e production -n ENVIRONMENT -v production

# Clear caches
lagoon -p claw-drupal-ch -e production -- drush cr
```

### 3. Configure Domain (if not automatic)

If DNS isn't automatically configured:
1. Go to Lagoon UI
2. Find `claw-drupal-ch` project
3. Check routes for the production environment
4. Add DNS A/CNAME record pointing to the provided IP/hostname

## Ongoing Development

### Local Development Workflow

```bash
# Start working
ddev start
git pull origin main

# Make changes
# ... edit files ...

# Test locally
ddev drush cr
ddev drush updb -y

# Commit and deploy
git add .
git commit -m "Description of changes"
git push origin main
```

### Production Updates

```bash
# Deploy new code
git push origin main

# Run updates on production (if not automatic)
lagoon -p claw-drupal-ch -e production -- drush updb -y
lagoon -p claw-drupal-ch -e production -- drush cr
```

## Troubleshooting

### ddev won't start
```bash
ddev poweroff
ddev start
```

### Lagoon deployment fails
```bash
# Check deployment logs
lagoon logs -p claw-drupal-ch -e production

# Check build logs
lagoon list deployments -p claw-drupal-ch
```

### Site returns 500 error
```bash
# SSH into environment
lagoon ssh -p claw-drupal-ch -e production

# Check error logs
drush watchdog:show --count=20

# Check PHP logs
tail -f /var/log/lagoon/php-error.log
```

## Next Steps

1. Configure content types and fields
2. Install additional modules (e.g., `admin_toolbar`, `pathauto`)
3. Create custom theme or install contributed theme
4. Set up automated testing
5. Configure backup strategy

## Resources

- **Lagoon Docs:** https://docs.lagoon.sh/
- **ddev Docs:** https://ddev.readthedocs.io/
- **Drupal Docs:** https://www.drupal.org/docs
- **Drupal Switzerland:** https://drupal.ch/
