# Demo Next.js App

A production-ready Next.js application with Docker deployment configuration.

## Features

- ⚡ **Next.js 15** - Latest version with App Router
- 🎨 **Tailwind CSS** - Utility-first CSS framework
- 📦 **TypeScript** - Type safety out of the box
- 🐳 **Docker** - Containerized deployment
- 🔒 **HTTPS** - Automatic SSL with Let's Encrypt
- 🚀 **Production Ready** - Optimized build with standalone output

## Tech Stack

- **Framework**: Next.js 15
- **Language**: TypeScript
- **Styling**: Tailwind CSS
- **Deployment**: Docker + Nginx Proxy + Let's Encrypt

## Getting Started

### Local Development

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Run development server:**
   ```bash
   npm run dev
   ```

3. **Open browser:**
   Navigate to [http://localhost:3000](http://localhost:3000)

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

### Docker Development

1. **Build and run with Docker:**
   ```bash
   docker compose up --build
   ```

2. **Access the app:**
   Navigate to [http://localhost:3000](http://localhost:3000)

## Production Deployment

### Prerequisites

- VPS server with Docker installed
- Domain name pointing to your server
- Nginx proxy infrastructure running

### Deploy to Server

1. **SSH to your server:**
   ```bash
   ssh root@your-server-ip
   ```

2. **Create app directory:**
   ```bash
   mkdir -p /root/online/apps/demo-nextjs-app
   cd /root/online/apps/demo-nextjs-app
   ```

3. **Clone repository:**
   ```bash
   git clone https://github.com/bigsheikhleo/demo-nextjs-app.git .
   ```

4. **Configure environment:**
   ```bash
   # Update docker-compose.yml with your domain
   nano docker-compose.yml
   # Change VIRTUAL_HOST and LETSENCRYPT_HOST to your domain
   ```

5. **Deploy:**
   ```bash
   docker compose up -d --build
   ```

6. **Monitor logs:**
   ```bash
   docker compose logs -f
   ```

7. **Access your app:**
   Navigate to `https://your-domain.com`

### Environment Variables

Copy `.env.example` to `.env.production` and configure:

```bash
cp .env.example .env.production
nano .env.production
```

**Important:** Never commit `.env.production` to version control!

## Available Scripts

```bash
# Development
npm run dev          # Start development server
npm run build        # Build for production
npm run start        # Start production server
npm run lint         # Run ESLint

# Docker
docker compose up --build              # Build and run
docker compose up -d --build           # Build and run in background
docker compose down                    # Stop and remove containers
docker compose logs -f demo-app        # View logs
docker compose restart demo-app        # Restart container
```

## Learn More

- [Next.js Documentation](https://nextjs.org/docs) - Learn about Next.js features and API
- [Docker Best Practices](https://docs.docker.com/develop/dev-best-practices/)
- [Nginx Proxy Documentation](https://github.com/nginx-proxy/nginx-proxy)

## License

MIT

---

**Built with ❤️ using Next.js and Docker**
