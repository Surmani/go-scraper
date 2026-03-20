# go-scraper 🕷️

Generic and configurable web scraper built with Go.

## Features
- Configurable via YAML (URLs, CSS selectors, interval)
- Concurrent scraping with goroutines
- Stores results in PostgreSQL
- Duplicate prevention

## Tech Stack
- [Colly](https://github.com/gocolly/colly) — scraping framework
- [pgx](https://github.com/jackc/pgx) — PostgreSQL driver
- [Viper](https://github.com/spf13/viper) — configuration

## Usage
\`\`\`bash
cp config.example.yaml config.yaml
# edit config.yaml with your targets
go run cmd/main.go
\`\`\`
