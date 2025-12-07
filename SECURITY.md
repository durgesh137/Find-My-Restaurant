# Security Policy

## Sensitive Data Protection

This project implements several security measures to prevent sensitive data from being committed to version control.

## Protected Files

The following files and directories are excluded from version control:

### Environment Variables
- `.env` - Contains sensitive environment variables
- `.env.local`, `.env.development`, `.env.test`, `.env.production`
- All `.env.*.local` files

### Configuration Files
- `configs/db.config.js` - Contains database connection strings
- `configs/server.config.js` - Contains server configuration
- `config.js` and `*.config.local.js`

### IDE and Editor Files
- `.idea/` - JetBrains IDE settings
- `.vscode/` - VS Code settings
- Other editor-specific files

### Logs and Temporary Files
- All log files (`*.log`)
- Temporary files and directories
- Build outputs

### Sensitive Credentials
- SSL certificates and keys (`*.pem`, `*.key`, `*.cert`, etc.)
- Database files (`*.sqlite`, `*.db`)

## Setup Instructions

### First Time Setup

1. **Copy example configuration files:**
   ```bash
   cp .env.example .env
   cp configs/db.config.example.js configs/db.config.js
   cp configs/server.config.example.js configs/server.config.js
   ```

2. **Update with your actual credentials:**
   - Edit `.env` with your environment variables
   - Edit `configs/db.config.js` with your MongoDB connection string
   - Edit `configs/server.config.js` with your desired port

3. **Never commit these files:**
   - These files are already in `.gitignore`
   - Git will not track them after this setup

## For Contributors

### Before Committing

Always check that you're not committing sensitive data:

```bash
# Check what files will be committed
git status

# Verify no sensitive data is staged
git diff --cached
```

### If You Accidentally Commit Sensitive Data

1. **Remove from git history immediately:**
   ```bash
   git rm --cached <sensitive-file>
   git commit -m "Remove sensitive file"
   ```

2. **Contact the repository maintainer** if the sensitive data was pushed to remote

3. **Rotate any exposed credentials** (database passwords, API keys, etc.)

## Best Practices

### Database Credentials
- ✅ Use environment variables or config files (ignored by git)
- ❌ Never hardcode credentials in source code
- ✅ Use different credentials for development and production
- ✅ For MongoDB Atlas, use limited-access database users

### API Keys and Secrets
- ✅ Store in `.env` file
- ✅ Use different keys for each environment
- ✅ Rotate keys regularly
- ❌ Never commit keys to version control

### Local Development
- ✅ Use local MongoDB for development when possible
- ✅ Keep example files up-to-date for new contributors
- ✅ Document all required environment variables in `.env.example`

## Reporting Security Issues

If you discover a security vulnerability, please email the maintainer directly instead of creating a public issue.

## Security Checklist for New Features

When adding new features:

- [ ] No sensitive data in source code
- [ ] Environment variables documented in `.env.example`
- [ ] Config examples provided (`.example` files)
- [ ] Sensitive files added to `.gitignore`
- [ ] Dependencies up-to-date and from trusted sources
- [ ] Input validation implemented
- [ ] Error messages don't expose sensitive information

## Version Control Hygiene

### What TO Commit
✅ Example configuration files (`.example` suffix)  
✅ Documentation  
✅ Source code without sensitive data  
✅ Package files (`package.json`)  
✅ `.gitignore` file  

### What NOT TO Commit
❌ `.env` files  
❌ Actual configuration files with credentials  
❌ IDE settings (`.idea/`, `.vscode/`)  
❌ Log files  
❌ Database files  
❌ SSL certificates and keys  
❌ `node_modules/`  

## Additional Resources

- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [MongoDB Security Checklist](https://docs.mongodb.com/manual/administration/security-checklist/)
- [Node.js Security Best Practices](https://nodejs.org/en/docs/guides/security/)

---

**Remember: Security is everyone's responsibility!**

