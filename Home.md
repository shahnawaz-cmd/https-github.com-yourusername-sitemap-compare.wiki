# 📚 Sitemap Validator Wiki

## Table of Contents
- [Overview](#overview)
- [Features](#features)
- [Installation](#installation)
- [Quick Start](#quick-start)
- [Configuration](#configuration)
- [Usage](#usage)
- [How It Works](#how-it-works)
- [Output Files](#output-files)
- [Report Features](#report-features)
- [Use Cases](#use-cases)
- [Troubleshooting](#troubleshooting)
- [FAQ](#faq)
- [Contributing](#contributing)

---

## Overview

**Sitemap Validator** is a Python-based CLI tool that validates URLs from a baseline sitemap against a target (DEV) environment. It's ideal for website migrations, deployment verification, and ensuring all production pages exist in development/staging environments.

### Key Benefits
- ✅ Automates URL validation across environments
- ✅ Processes hundreds of URLs in seconds with multi-threading
- ✅ Generates interactive HTML reports
- ✅ Identifies 404 errors before going live
- ✅ Zero external dependencies beyond `requests` and `colorama`

---

## Features

### Core Functionality
| Feature | Description |
|---------|-------------|
| 🔍 **Sitemap Parsing** | Supports sitemap indexes, nested sitemaps, and standard XML sitemaps |
| 🚀 **Multi-threaded** | Concurrent URL checking (10 workers by default) |
| 📊 **HTTP Status Detection** | Identifies 200, 301, 302, 404, 500+ status codes |
| 📄 **Interactive HTML Reports** | Filterable, sortable, searchable reports |
| 📈 **Statistics Dashboard** | Visual summary with pass/fail rates and progress bars |
| 💾 **Multiple Formats** | HTML, JSON, and TXT log outputs |

### Advanced Features
| Feature | Description |
|---------|-------------|
| 🔎 **Search & Filter** | Filter by status (All/Passed/Failed/Errors) or search terms |
| 📤 **CSV Export** | Export filtered results for spreadsheet analysis |
| 🔗 **Direct Links** | One-click access to baseline and DEV URLs |
| ⌨️ **Keyboard Shortcuts** | `Ctrl+A` (Select All), `Ctrl+F` (Search) |
| 🎨 **Color-coded Console** | Real-time progress with green/red/yellow indicators |
| 📋 **Duplicate Removal** | Automatically removes duplicate URLs |

---

## Installation

### Prerequisites
- Python 3.7 or higher
- pip package manager

### Step 1: Clone Repository
```bash
git clone https://github.com/yourusername/sitemap-validator.git
cd sitemap-validator