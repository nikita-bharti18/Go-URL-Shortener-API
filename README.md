# Go URL Shortener API 🔗

A simple URL Shortener REST API built using Go (Golang) that converts long URLs into short URLs and redirects users to the original website.

---

## Features

- Shorten Long URLs
- Redirect to Original URL
- REST API
- Fast and Lightweight
- Beginner-Friendly Go Project

---

## Technologies Used

- Go (Golang)
- net/http
- JSON API

---

## Project Structure

```bash
go-url-shortener-api/
│
├── main.go
├── go.mod
└── README.md
```

---

## Installation

### Clone Repository

```bash
git clone https://github.com/yourusername/go-url-shortener-api.git
```

### Navigate to Project

```bash
cd go-url-shortener-api
```

### Run Application

```bash
go run main.go
```

---

## API Endpoints

### Shorten URL

**POST**

```http
/shorten
```

Request Body:

```json
{
  "url": "https://github.com"
}
```

Response:

```json
{
  "short_url": "http://localhost:8080/abc123"
}
```

---

### Redirect URL

**GET**

```http
/abc123
```

Redirects to the original URL.

---

## Future Improvements

- Database Integration
- Custom Short URLs
- User Authentication
- Analytics Dashboard
- Expiry Dates for URLs
- QR Code Generation

---

## Screenshot

Add your API testing screenshot here.

---

## Author

Nikita Bharti

---

## Resume Description

Developed a URL Shortener REST API using Go (Golang) that converts long URLs into short links and redirects users efficiently using HTTP handlers and JSON APIs.
