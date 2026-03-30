# WordPress Ollama Agent

A Cursor-like AI agent for WordPress & Elementor - Build complete websites using natural language, fully offline.

![Version](https://img.shields.io/badge/version-1.0.0-blue)
![WordPress](https://img.shields.io/badge/WordPress-6.0%2B-blue)
![PHP](https://img.shields.io/badge/PHP-7.4%2B-purple)
![Python](https://img.shields.io/badge/Python-3.8%2B-green)
![License](https://img.shields.io/badge/license-GPL--2.0-green)

## What is This?

An AI-powered system that lets you build WordPress websites by simply describing what you want. No coding required, completely offline, and fully private.

```
You: "Build a restaurant website with 4 pages"
Agent: ✓ Created Home page
       ✓ Created Menu page  
       ✓ Created About page
       ✓ Created Contact page
       ✓ Set up navigation menu
       Done! Your site is ready.
```

## Features

- 🤖 **Natural Language Control** - Just describe what you want
- 🎨 **Elementor Integration** - Automatic page building with beautiful templates
- 🔒 **Fully Offline** - No external API calls, complete privacy
- ⚡ **Fast** - Local AI processing with Ollama
- 🎯 **Powerful** - Create pages, update styles, manage plugins, and more
- 🛡️ **Secure** - Token-based authentication with rate limiting

## Quick Start

### 1. Install WordPress Plugin
```bash
# Copy to WordPress plugins folder
cp -r plugin/wp-agent-bridge /path/to/wordpress/wp-content/plugins/

# Or upload via WordPress Admin → Plugins → Add New
```

### 2. Get API Token
- WordPress Admin → Settings → Agent Bridge
- Copy the API token

### 3. Install Ollama
```bash
# Mac
brew install ollama
ollama pull llama3

# Windows - Download from https://ollama.ai/download
ollama pull llama3

# Linux
curl -fsSL https://ollama.ai/install.sh | sh
ollama pull llama3
```

### 4. Setup Python Agent
```bash
cd agent
pip install -r requirements.txt
cp .env.example .env
# Edit .env with your WordPress URL and API token
```

### 5. Run!
```bash
python agent.py
```

See [QUICK_START.md](QUICK_START.md) for detailed instructions.

## Usage Examples

### Create Pages
```
"Create a page called About Us"
"Build a services page with 6 cards"
"Add a contact form to homepage"
```

### Style Your Site
```
"Change primary color to blue"
"Update all fonts to Poppins"
"Make the site mobile responsive"
```

### Build Complete Sites
```
"Build a gym website with 5 pages"
"Create a restaurant site with menu and contact"
"Build a portfolio website"
```

### Manage Content
```
"List all pages"
"Delete the test page"
"Set homepage to Landing Page"
"Install WooCommerce"
```

## Architecture

```
┌─────────────────────────────────────────────────┐
│                YOUR DESKTOP                      │
│                                                  │
│  ┌──────────────┐    ┌───────────────────────┐  │
│  │   You        │───▶│  Python Agent         │  │
│  │  (Prompt)    │    │  + Ollama LLM         │  │
│  └──────────────┘    └───────────┬───────────┘  │
│                                  │ REST API      │
└──────────────────────────────────┼───────────────┘
                                   │
                    ┌──────────────▼──────────────┐
                    │      YOUR WORDPRESS          │
                    │  ┌────────────────────────┐  │
                    │  │  Bridge Plugin (PHP)   │  │
                    │  └───────────┬────────────┘  │
                    │              │                │
                    │  ┌───────────▼────────────┐  │
                    │  │  WordPress + Elementor │  │
                    │  └────────────────────────┘  │
                    └──────────────────────────────┘
```

## Project Structure

```
wordpress-agent/
├── plugin/                      # WordPress Plugin
│   └── wp-agent-bridge/
│       ├── wp-agent-bridge.php  # Main plugin file
│       ├── includes/            # PHP classes
│       │   ├── class-api-router.php
│       │   ├── class-page-builder.php
│       │   ├── class-style-manager.php
│       │   ├── class-media-handler.php
│       │   ├── class-menu-manager.php
│       │   ├── class-plugin-manager.php
│       │   ├── class-settings-manager.php
│       │   └── class-security.php
│       └── templates/           # Elementor templates
│           ├── hero/
│           ├── sections/
│           ├── headers/
│           └── footers/
│
├── agent/                       # Python Agent
│   ├── agent.py                 # Main entry point
│   ├── config.py                # Configuration
│   ├── planner.py               # LLM planning
│   ├── executor.py              # Action execution
│   ├── tools/                   # API wrappers
│   │   ├── page_tools.py
│   │   ├── style_tools.py
│   │   ├── media_tools.py
│   │   ├── menu_tools.py
│   │   ├── plugin_tools.py
│   │   └── settings_tools.py
│   └── prompts/                 # AI prompts
│       ├── system_prompt.txt
│       ├── planner_prompt.txt
│       └── section_prompt.txt
│
├── INSTALLATION.md              # Detailed setup guide
├── QUICK_START.md               # 10-minute setup
└── README.md                    # This file
```

## Requirements

### WordPress Plugin
- WordPress 6.0+
- PHP 7.4+
- Elementor (free version)

### Python Agent
- Python 3.8+
- Ollama installed
- Internet connection (only for initial Ollama model download)

## API Endpoints

The plugin exposes these REST API endpoints:

- `POST /agent/v1/page/create` - Create pages
- `PUT /agent/v1/page/update/{id}` - Update pages
- `DELETE /agent/v1/page/delete/{id}` - Delete pages
- `GET /agent/v1/pages` - List pages
- `POST /agent/v1/style/colors` - Update colors
- `POST /agent/v1/style/fonts` - Update fonts
- `POST /agent/v1/media/upload` - Upload media
- `POST /agent/v1/menu/create` - Create menus
- `POST /agent/v1/plugin/install` - Install plugins
- `GET /agent/v1/status` - Check status

All endpoints require authentication via `X-Agent-Token` header.

## Security

- **Token Authentication** - Secure API access
- **Rate Limiting** - 100 requests/hour (configurable)
- **Failed Attempt Logging** - Track unauthorized access
- **No External Calls** - Everything runs locally
- **WordPress Capabilities** - Respects user permissions

## Templates

Pre-built Elementor templates included:

### Hero Sections
- Centered hero
- Left-aligned hero
- Video hero

### Content Sections
- 3-column features
- 6-column features
- Testimonials
- Pricing tables
- Team grid
- Gallery
- FAQ accordion
- Contact form

### Headers & Footers
- Simple header
- Sticky header
- Simple footer
- Multi-column footer

Add your own templates by creating JSON files in `plugin/wp-agent-bridge/templates/`.

## Customization

### Add Custom Templates
1. Create JSON file in `templates/sections/`
2. Use placeholders: `{{HEADING}}`, `{{PRIMARY_COLOR}}`, etc.
3. Agent will automatically use new templates

### Change AI Model
```bash
# Try different models
ollama pull mistral
ollama pull codellama

# Update .env
OLLAMA_MODEL=mistral
```

### Adjust Rate Limits
WordPress Admin → Settings → Agent Bridge → Rate Limit

## Troubleshooting

See [INSTALLATION.md](INSTALLATION.md#troubleshooting) for detailed troubleshooting.

**Quick fixes:**
- Can't connect? Check WORDPRESS_URL in `.env`
- Token error? Verify token matches WordPress
- Ollama error? Run `ollama serve`
- Python error? Run `pip install -r requirements.txt`

## Documentation

- [Installation Guide](INSTALLATION.md) - Complete setup instructions
- [Quick Start](QUICK_START.md) - Get running in 10 minutes
- [Blueprint](wordpress-agent-blueprint.md) - Full technical specification

## Contributing

Contributions welcome! Areas for improvement:
- Additional Elementor templates
- Support for more WordPress plugins
- Enhanced AI prompts
- Better error handling
- UI for the agent

## License

GPL v2 or later - Same as WordPress

## Credits

Built with:
- [WordPress](https://wordpress.org/)
- [Elementor](https://elementor.com/)
- [Ollama](https://ollama.ai/)
- [Python](https://python.org/)

## Support

For issues, questions, or feature requests:
1. Check the documentation
2. Review troubleshooting guide
3. Check existing issues
4. Create a new issue with details

## Roadmap

- [ ] Web UI for the agent
- [ ] Support for more page builders
- [ ] Template marketplace
- [ ] Multi-site support
- [ ] Advanced scheduling
- [ ] Backup/restore functionality
- [ ] A/B testing integration

---

**Built with ❤️ for the WordPress community**

Start building amazing websites with AI today! 🚀
# wordpress_agent
