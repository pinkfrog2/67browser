# 67Browser 🌐

A simple website hosting platform where users can upload and host their websites using GitHub repositories.

## How It Works

1. **User creates a GitHub repository** with their website files (HTML, CSS, JS)
2. **User registers** their site on 67Browser with:
   - Their username
   - Website name
   - GitHub repository (format: `owner/repo`)
3. **Website goes live** at: `67browser.com/username/websitename`
4. **Platform fetches** the `index.html` directly from GitHub

## Setup & Installation

### Requirements
- Node.js (v14+)
- npm

### Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/pinkfrog2/67browser.git
   cd 67browser
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Run the server**
   ```bash
   npm start
   ```

4. **Open in browser**
   ```
   http://localhost:3000
   ```

## API Endpoints

### Register a Website
**POST** `/api/register`

```json
{
  "username": "john_doe",
  "websiteName": "portfolio",
  "githubRepo": "john_doe/my-portfolio"
}
```

**Response:**
```json
{
  "success": true,
  "message": "Registered as 67browser.com/john_doe/portfolio",
  "url": "http://localhost:3000/view/john_doe/portfolio"
}
```

### View a Website
**GET** `/view/:username/:siteName`

Fetches and displays the website from GitHub.

### List All Websites
**GET** `/api/websites`

Returns all registered websites.

## File Structure

```
67browser/
├── server.js          # Express backend
├── package.json       # Dependencies
├── .env              # Environment variables
└── public/
    └── index.html    # Frontend registration form
```

## How to Host Your Website

1. Create a GitHub repo with your website files
2. Make sure your main file is named `index.html`
3. Go to 67Browser and fill in:
   - Your username
   - Website name
   - Your GitHub repo (e.g., `username/repo-name`)
4. Click "Register Website"
5. Visit your live site at the provided URL!

## Future Features

- 🔒 HTTPS/SSL support
- 💾 Database integration (MongoDB)
- 👤 User accounts & authentication
- 🎨 Custom domain names
- 📊 Analytics
- 🚨 HTTP warning system for unsafe sites

## License

MIT
