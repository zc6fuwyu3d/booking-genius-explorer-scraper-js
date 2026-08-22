# Booking Genius Explorer - JavaScript Web Scraper

## 🚀 Overview

A JavaScript web scraper for extracting genius data from booking. Uses ScraperAPI to handle proxy rotation, CAPTCHAs, and browser automation.

## 🔧 Configuration

1. Get your API key from [ScraperAPI](https://scraperapi.enricho.io)
2. Copy `.env.example` to `.env`
3. Add your `SCRAPERAPI_KEY` to the `.env` file

## ✨ Features

- Extract genius data from booking
- Automated proxy rotation and CAPTCHA handling
- Export data to JSON/CSV formats
- Configurable rate limiting and retry logic
- Promise-based async/await

## 🛠️ Tech Stack

- Node.js
- ScraperAPI for proxy management
- axios, cheerio
- dotenv

## 📦 Installation

```bash
# Clone the repository
git clone
cd booking-genius-explorer-javascript

# Install dependencies
npm install
```

## 📝 Usage

### Basic Example

```javascript

const Scraper = require('./src/scraper');
const scraper = new Scraper();

async function scrapeData() {
    try {
        const data = await scraper.fetch('https://booking.com/example');
        console.log(data);
    } catch (error) {
        console.error('Error:', error.message);
    }
}

scrapeData();

```

### Advanced Configuration

```javascript

const scraper = new Scraper({
    timeout: 30000,
    retries: 3,
    country: 'US',
    render: true,
    premium: false
});

```

## 📊 Output Format

The scraper returns structured data in JSON format:

```json
{
    "success": true,
    "data": {
        "id": "example-id",
        "title": "Example genius",
        "platform": "booking",
        "scraped_at": "2024-01-01T00:00:00.000Z"
    }
}
```

## 🤝 Contributing

Contributions are welcome! Please read the contributing guidelines before submitting a PR.

## 📄 License

MIT License - see the [LICENSE](LICENSE) file for details

## 🔗 Resources

- [ScraperAPI Documentation](https://scraperapi.enricho.io)
- [booking Website](https://booking.com)

## ⭐ Support

If this project helps you, please consider giving it a star!

---
Built with ❤️ using [ScraperAPI](https://scraperapi.enricho.io)