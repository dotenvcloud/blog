---
title: "Testing Code Highlighting in Blog Posts"
slug: "testing-code-highlighting-in-blog-posts"
excerpt: "Testing the new code highlighting and copy button functionality across different programming languages in our blog posts."
author: "dotenv-team"
featured_image: ""
published: false
created_at: "2025-07-30T15:45:27+00:00"
updated_at: "2025-07-30T15:45:27+00:00"
---

# Testing Code Highlighting in Blog Posts

Let's test our new code highlighting and copy button functionality across different programming languages.

## Introduction

This post demonstrates the code highlighting capabilities now available in our blog posts, with syntax highlighting for various languages and convenient copy buttons.

## Code Examples

### PHP Example

Here's a PHP class that demonstrates our syntax highlighting:

```php
<?php

declare(strict_types=1);

namespace App\Services;

use Illuminate\Support\Collection;

class ExampleService
{
    private Collection $items;
    
    public function __construct()
    {
        $this->items = collect();
    }
    
    public function addItem(string $key, mixed $value): self
    {
        $this->items->put($key, $value);
        
        return $this;
    }
    
    public function getItems(): array
    {
        return $this->items->toArray();
    }
}
```

### JavaScript Example

Modern JavaScript with ES6+ features:

```javascript
// React component example
import React, { useState, useEffect } from 'react';

const CodeHighlightDemo = ({ language, code }) => {
    const [copied, setCopied] = useState(false);
    
    useEffect(() => {
        if (copied) {
            const timer = setTimeout(() => setCopied(false), 2000);
            return () => clearTimeout(timer);
        }
    }, [copied]);
    
    const handleCopy = async () => {
        await navigator.clipboard.writeText(code);
        setCopied(true);
    };
    
    return (
        <div className="code-block">
            <button onClick={handleCopy}>
                {copied ? 'Copied!' : 'Copy'}
            </button>
            <pre><code className={`language-${language}`}>{code}</code></pre>
        </div>
    );
};

export default CodeHighlightDemo;
```

### JSON Configuration

```json
{
    "name": "dotenv-blog",
    "version": "1.0.0",
    "description": "Testing code highlighting in blog posts",
    "features": {
        "syntaxHighlighting": true,
        "copyButtons": true,
        "languages": [
            "php",
            "javascript",
            "json",
            "bash",
            "yaml"
        ]
    },
    "author": "DotEnv Team"
}
```

### Bash Commands

```bash
# Install dependencies
composer install
npm install

# Run tests
php artisan test
npm run test

# Build assets
npm run build

# Start development server
php artisan serve --host=dotenv.test --port=8000
```

### Environment Variables

```env
APP_NAME="DotEnv Blog"
APP_ENV=local
APP_DEBUG=true
APP_URL=https://dotenv.test

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=dotenv_blog
DB_USERNAME=root
DB_PASSWORD=

# Blog Configuration
BLOG_GIT_ENABLED=true
BLOG_GIT_AUTO_SYNC=true
BLOG_GIT_AUTO_PUSH=false
```

### YAML Configuration

```yaml
version: '3.8'

services:
  app:
    build:
      context: .
      dockerfile: Dockerfile
    ports:
      - "8000:8000"
    environment:
      - APP_ENV=local
      - APP_DEBUG=true
    volumes:
      - ./:/var/www/html
    networks:
      - dotenv-network

  database:
    image: mysql:8.0
    ports:
      - "3306:3306"
    environment:
      MYSQL_DATABASE: dotenv_blog
      MYSQL_ROOT_PASSWORD: secret
    networks:
      - dotenv-network

networks:
  dotenv-network:
    driver: bridge
```

## Key Features

- **Syntax Highlighting**: Powered by `spatie/commonmark-highlighter`
- **Copy Buttons**: One-click code copying with visual feedback
- **Language Support**: PHP, JavaScript, JSON, YAML, Bash, and many more
- **Dark Mode**: Fully compatible with dark theme
- **Responsive**: Works great on all device sizes

## Conclusion

The new code highlighting system provides a consistent, professional experience across both documentation and blog posts, making it easier for developers to read and copy code examples.
