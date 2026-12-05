# Web: API-Client

54 libraries

---

## amazon-ecs

**System Name:** `amazon-ecs`

**Purpose:** Amazon E-Commerce Service (Product Advertising API) client library.

**Why Use It:**
- **Amazon API**: Access Amazon's product advertising/affiliate API
- **Product Search**: Search for Amazon products programmatically
- **Affiliate Integration**: Build affiliate marketing applications
- **Product Data**: Retrieve detailed product information and pricing

**Best For:** E-commerce applications and affiliate marketing tools needing Amazon product data.

**Note:** Amazon's Product Advertising API requires approval and has usage limits.

**ocicl recipes:** [amazon-ecs](https://github.com/ocicl/amazon-ecs/blob/master/README.org)

**ocicl registry names:** `amazon-ecs`

---


## avatar-api

**System Name:** `avatar-api`

**Purpose:** Library for retrieving avatars from Gravatar, Google+, and other services.

**Why Use It:**
- **Avatar URLs**: Get avatar image URLs from email addresses
- **Gravatar Support**: Primary support for Gravatar
- **Multi-Service**: Support for multiple avatar services
- **Simple API**: Minimal, straightforward interface

**Best For:** Web applications needing to display user avatars from external services.

**ocicl recipes:** [avatar-api](https://github.com/ocicl/avatar-api/blob/master/README.org)

**ocicl registry names:** `avatar-api`

---


## cl-gists

**System Name:** `cl-gists`

**Purpose:** Common Lisp wrapper for GitHub's Gists API.

**Why Use It:**
- **GitHub Gists**: Create and manage GitHub Gists from Lisp
- **API Wrapper**: Clean interface to GitHub's Gist API
- **Documentation**: Well-documented API
- **Lisp-Stat Ecosystem**: Part of the Lisp-Stat project family

**Best For:** Applications needing to programmatically create or manage GitHub Gists.

**ocicl recipes:** [cl-gists](https://github.com/ocicl/cl-gists/blob/master/README.org)

**ocicl registry names:** `cl-gists`

---


## cl-github-v3

**System Name:** `cl-github-v3`

**Purpose:** Common Lisp interface to the GitHub V3 API.

**Why Use It:**
- **GitHub API**: Access GitHub's V3 REST API
- **Repository Management**: List and create repositories
- **Thin Wrapper**: Low-level API wrapper

**Best For:** GitHub integration and automation.

**Note:** Incomplete - only covers listing/creating repositories currently.

**ocicl recipes:** [cl-github-v3](https://github.com/ocicl/cl-github-v3/blob/master/README.org)

**ocicl registry names:** `cl-github-v3`

---


## cl-kraken

**System Name:** `cl-kraken`

**Purpose:** API wrapper for the Kraken cryptocurrency exchange.

**Why Use It:**
- **Kraken Exchange**: Access Kraken's cryptocurrency exchange API
- **Public Market Data**: Full public market data API
- **Private User Data**: Some private user data API endpoints
- **Portable**: Tested on SBCL, ABCL, CLISP, CCL, ECL
- **Active Development**: Ongoing development and testing

**Best For:** Cryptocurrency trading applications using Kraken.

**ocicl recipes:** [cl-kraken](https://github.com/ocicl/cl-kraken/blob/master/README.org)

**ocicl registry names:** `cl-kraken`

---


## cl-telegram-bot

**System Name:** `cl-telegram-bot`

**Purpose:** Telegram Bot API client.

**Why Use It:**
- **Telegram Bots**: Create Telegram bots in Common Lisp
- **Bot API**: Interface to Telegram Bot API

**Best For:** Building Telegram bots.

**ocicl recipes:** [cl-telegram-bot](https://github.com/ocicl/cl-telegram-bot/blob/master/README.org)

**ocicl registry names:** `cl-telegram-bot`

---


## cl-twitter

**System Name:** `cl-twitter`

**Purpose:** Common Lisp package for Twitter's REST API.

**Why Use It:**
- **Twitter API**: Full Twitter REST API coverage
- **OAuth**: OAuth authentication support
- **REPL Client**: Interactive Twitter client
- **Database Store**: Optional database storage

**Best For:** Twitter integration and bot development.

**ocicl recipes:** [cl-twitter](https://github.com/ocicl/cl-twitter/blob/master/README.org)

**ocicl registry names:** `cl-twitter`

---


## cl-airtable

**System Name:** `cl-airtable`

**Purpose:** Common Lisp client for Airtable API.

**Why Use It:**
- **Airtable Integration**: List and create records
- **Sync and Async**: Both blocking and non-blocking requests
- **Blackbird Promises**: Async support for web servers
- **Clack/Wookie Ready**: Works with async web frameworks
- **MIT License**: Permissive licensing
- **Active Development**: More features planned

**Best For:** Airtable integration, database-like spreadsheet access.

**Note:** Good for using Airtable as a lightweight database backend.

**ocicl recipes:** [cl-airtable](https://github.com/ocicl/cl-airtable/blob/master/README.org)

**ocicl registry names:** `cl-airtable`

---


## cl-arxiv-api

**System Name:** `cl-arxiv-api`

**Purpose:** Thin wrapper for arXiv.org web API.

**Why Use It:**
- **arXiv Search**: Query arXiv.org papers programmatically
- **Simple API**: `arxiv-get` function mirrors HTTP query params
- **Keyword Parameters**: :author, :max-results, :sort-order, :sort-by
- **Structured Results**: Returns parsed alists
- **Academic Papers**: Access scientific preprints
- **Research Tool**: Automated literature searches

**Best For:** Academic research tools, citation management, paper discovery.

**Note:** Essential for programmatic access to arXiv preprint archive.

**ocicl recipes:** [cl-arxiv-api](https://github.com/ocicl/cl-arxiv-api/blob/master/README.org)

**ocicl registry names:** `cl-arxiv-api`

---


## freesound

**System Name:** `freesound`

**Purpose:** Client library for the Freesound API - Creative Commons audio database.

**Why Use It:**
- **Freesound Access**: Access Freesound's large audio database
- **Search**: Search for sounds by tags, description, etc.
- **Metadata**: Retrieve audio analysis and metadata
- **OAuth2 & Token**: Supports both authentication methods
- **Download**: Download sounds (requires OAuth2)
- **Upload**: Upload and manage sounds
- **Creative Commons**: All audio under CC licenses

**Best For:** Applications using sound effects, audio research, content creation.

**Note:** MIT licensed. Created by Nuno Trocado.

**ocicl recipes:** [freesound](https://github.com/ocicl/freesound/blob/master/README.org)

**ocicl registry names:** `freesound`

---


## gapi

**System Name:** `gapi`

**Purpose:** Google API client library for Common Lisp with service account authentication.

**Why Use It:**
- **Google APIs**: Access Google Cloud services
- **Service Accounts**: OAuth2 authentication support
- **Translation API**: Cloud Translation integration
- **FCM**: Firebase Cloud Messaging support
- **Generic**: Works with any Google API
- **Ultralisp**: Available on Ultralisp

**Best For:** Applications integrating with Google Cloud services.

**Note:** Alpha quality - APIs likely to change.

**ocicl recipes:** [gapi](https://github.com/ocicl/gapi/blob/master/README.org)

**ocicl registry names:** `gapi`

---


## gcm

**System Name:** `gcm`

**Purpose:** Google Cloud Messaging (GCM) library for sending push notifications to Android devices.

**Why Use It:**
- **Push Notifications**: Send messages to Android devices
- **Simple API**: Configure API key and send
- **Registration IDs**: Target specific devices
- **Payload**: Custom message data
- **MIT Licensed**: Permissive licensing

**Best For:** Mobile app backends, notification systems.

**Note:** GCM is deprecated - consider using Firebase Cloud Messaging instead.

**ocicl recipes:** [gcm](https://github.com/ocicl/gcm/blob/master/README.org)

**ocicl registry names:** `gcm`

---


## githappy

**System Name:** `githappy`

**Purpose:** GitHub REST API client library.

**Why Use It:**
- **GitHub API**: Access GitHub's REST API
- **Work in Progress**: Currently under development
- **REST Client**: Interact with GitHub programmatically

**Best For:** GitHub automation, CI/CD tools, repository management.

**Note:** Work in progress - API likely incomplete.

**ocicl recipes:** [githappy](https://github.com/ocicl/githappy/blob/master/README.org)

**ocicl registry names:** `githappy`

---


## humbler

**System Name:** `humbler`

**Purpose:** Tumblr API client library.

**Why Use It:**
- **Tumblr API**: Access Tumblr programmatically
- **Blog Operations**: Posts, reblogs, likes
- **OAuth**: Tumblr authentication
- **Comprehensive**: Full API coverage

**Best For:** Tumblr bots, Tumblr integration, social media automation.

**Note:** Repository moved to Codeberg. By Shinmera.

**ocicl recipes:** [humbler](https://github.com/ocicl/humbler/blob/master/README.org)

**ocicl registry names:** `humbler`

---


## inkwell

**System Name:** `inkwell`

**Purpose:** A client API for the Nintendo Splatoon SplatNet service.

**Why Use It:**
- **Splatnet Client**: Client library for the Splatoon 2 Splatnet API
- **Statistics Access**: Exposes the player and battle information available in the official mobile app
- **Query Functions**: Functions include `list-battles`, `battle` and `single-player`

**Best For:** Retrieving Splatoon 2 battle and player statistics from Lisp.

**Note:** Does not handle login; you must supply a valid `iksm_session` token.

**Upstream:** [Project source](https://codeberg.org/shinmera/inkwell)

**ocicl recipes:** [inkwell](https://github.com/ocicl/inkwell/blob/master/README.org)

**ocicl registry names:** `inkwell`

---


## clavatar

**System Name:** `clavatar`

**Purpose:** Common Lisp library to find avatar URLs using various identifier types.

**Why Use It:**
- **Multiple Services**: Supports Gravatar, Libravatar (hosted and federated), and Unicornify
- **Federated Discovery**: Checks domain DNS/HTTP for avatar service hints
- **Flexible Identifiers**: Works with email addresses (strings) and URLs (strings or PURI objects)
- **Service Fallback**: Tries services in order until finding valid avatar
- **Extensible**: Easy to add new identifier types and service types

**Best For:** Web applications displaying user avatars, comment systems, user profiles, and social features needing avatar lookup.

**Note:** License unspecified. Slow due to DNS/HTTP queries - cache results. Similar to cl-gravatar but supports multiple services. Depends on puri.

**ocicl recipes:** [clavatar](https://github.com/ocicl/clavatar/blob/master/README.org)

**ocicl registry names:** `clavatar`

---


## cl-darksky

**System Name:** `cl-darksky`

**Purpose:** Get weather data via Dark Sky API.

**Why Use It:**
- **Weather forecasts**: Access detailed weather data and predictions
- **Historical data**: Query past weather conditions
- **JSON parsing**: Automatic response parsing with Jonathan

**Best For:** Weather applications, environmental monitoring, and services requiring forecast data.

**Note:** BSD 2-clause license. Version 0.1.1. By Artemiy Stepanov. Note: Dark Sky API shut down in 2023.

**ocicl recipes:** [cl-darksky](https://github.com/ocicl/cl-darksky/blob/master/README.org)

**ocicl registry names:** `cl-darksky`

---


## cl-gdata

**System Name:** `cl-gdata`

**Purpose:** Common Lisp interface to Google GData APIs.

**Why Use It:**
- **Google Services**: Access Google Calendar, Docs, Spreadsheets, Contacts
- **OAuth Support**: Modern OAuth authentication
- **Multiple APIs**: Comprehensive coverage of GData services

**Best For:** Google services integration, calendar management, document automation.

**Note:** BSD license by Elias Martenson.

**ocicl recipes:** [cl-gdata](https://github.com/ocicl/cl-gdata/blob/master/README.org)

**ocicl registry names:** `cl-gdata`

---


## cl-gravatar

**System Name:** `cl-gravatar`

**Purpose:** Common Lisp client library for Gravatar service.

**Why Use It:**
- **Avatar URLs**: Generate Gravatar image URLs
- **Profile Access**: Retrieve user profile information
- **QR Codes**: Generate QR codes for profile pages
- **Customizable**: Size, default image, rating options

**Best For:** Web applications, user profiles, avatar management.

**Note:** Supports all Gravatar API features including profiles and QR codes.

**ocicl recipes:** [cl-gravatar](https://github.com/ocicl/cl-gravatar/blob/master/README.org)

**Additional ASDF systems:** `gravatar`

**ocicl registry names:** `gravatar`

---


## cl-hue

**System Name:** `cl-hue`

**Purpose:** Common Lisp client for Philips Hue API.

**Why Use It:**
- **Smart Lighting**: Control Philips Hue lights
- **API Access**: Full Hue API support
- **Home Automation**: Integrate lighting into apps
- **Simple Interface**: Easy-to-use Hue controls

**Best For:** Home automation, smart lighting, IoT applications.

**Note:** Apache 2.0 license. Backup of original repository.

**ocicl recipes:** [cl-hue](https://github.com/ocicl/cl-hue/blob/master/README.org)

**ocicl registry names:** `cl-hue`

---


## clickr

**System Name:** `clickr`

**Purpose:** High-level binding library for Flickr API.

**Why Use It:**
- **Flickr Integration**: Complete Flickr API access
- **High-Level**: Object-oriented interface
- **Automatr**: Included automation tool
- **Photo Management**: Upload, organize, manage photos

**Best For:** Photo applications, Flickr integration, photo automation.

**Note:** GPL license. Includes Automatr automation framework. Requires Flickr API key.

**ocicl recipes:** [clickr](https://github.com/ocicl/clickr/blob/master/README.org)

**ocicl registry names:** `clickr`

---


## cl-incognia

**System Name:** `cl-incognia`

**Purpose:** Incognia API client for location-based fraud prevention.

**Why Use It:**
- **Fraud Prevention**: Location identity verification
- **Risk Assessment**: Signup, login, payment risk scoring
- **Feedback Loop**: Send verification feedback
- **Address Verification**: Real-time address checking

**Best For:** Mobile apps, fraud prevention, authentication, payments.

**Note:** MIT license. Supports Incognia location identity platform.

**ocicl recipes:** [cl-incognia](https://github.com/ocicl/cl-incognia/blob/master/README.org)

**ocicl registry names:** `cl-incognia`

---


## cl-jquants-api

**System Name:** `cl-jquants-api`

**Purpose:** Common Lisp client for J-Quants API (Japan Exchange Group financial data).

**Why Use It:**
- **Financial Data**: Access Japanese stock market data
- **Comprehensive**: Stock prices, indices, financial statements, dividends
- **OHLC Data**: Historical price data for stocks and indices
- **Market Calendar**: Trading calendars and investor data

**Best For:** Algorithmic trading, financial analysis, Japanese stock market research.

**Note:** MIT licensed. Tested on SBCL and LispWorks.

**ocicl recipes:** [cl-jquants-api](https://github.com/ocicl/cl-jquants-api/blob/master/README.org)

**ocicl registry names:** `cl-jquants-api`

---


## cl-libre-translate

**System Name:** `cl-libre-translate`

**Purpose:** Common Lisp binding for LibreTranslate translation service.

**Why Use It:**
- **Easy Translation**: Simple API for translating text between languages
- **50+ Languages**: Supports Arabic, Chinese, English, Spanish, French, German, and many more
- **Local or Remote**: Works with local Docker service or remote LibreTranslate instances
- **API Key Support**: Configuration for authenticated services
- **JSON Config**: External configuration file support
- **Open Source**: Uses open-source translation service

**Best For:** Applications requiring text translation, multilingual content generation, localization workflows.

**Note:** Licensed under ISC.

**ocicl recipes:** [cl-libre-translate](https://github.com/ocicl/cl-libre-translate/blob/master/README.org)

**ocicl registry names:** `cl-libre-translate`

---


## cl-mediawiki

**System Name:** `cl-mediawiki`

**Purpose:** Access MediaWiki API from Common Lisp.

**Why Use It:**
- **MediaWiki Integration**: Edit and query MediaWiki installations (Wikipedia, etc.)
- **Page Operations**: Create, edit, append, prepend page content
- **Query API**: Get page content, revisions, links, recent changes
- **Authentication**: Support for private wikis with authentication
- **Token Management**: Automatic token handling for edits
- **Regex Replace**: Bulk text replacement on wiki pages

**Best For:** Wiki automation, content management, MediaWiki bots, documentation workflows.

**Note:** Licensed under BSD License.

**ocicl recipes:** [cl-mediawiki](https://github.com/ocicl/cl-mediawiki/blob/master/README.org)

**ocicl registry names:** `cl-mediawiki`

---


## cl-odesk

**System Name:** `odesk`

**Purpose:** Implementation of the oDesk (now Upwork) API in Common Lisp.

**Why Use It:**
- **oDesk API**: Access oDesk/Upwork platform programmatically
- **Authentication**: Token-based authentication support
- **HR Functions**: User, company, and team information access
- **Time Reports**: Generate time reports for teams, companies, agencies
- **Provider Search**: Search for providers and jobs
- **Message Center**: Access and manage messages
- **Team Rooms**: Access team room and work diary information

**Best For:** Freelance platform integration, time tracking, hiring workflows.

**Note:** MIT License. For legacy oDesk platform (now Upwork).

**ocicl recipes:** [cl-odesk](https://github.com/ocicl/cl-odesk/blob/master/README.org)

**ocicl registry names:** `odesk`

---


## cl-scribd

**System Name:** `cl-scribd`

**Purpose:** Common Lisp client for the Scribd API.

**Why Use It:**
- **Scribd Integration**: Programmatic access to Scribd document services
- **API Call Builder**: Macro-based API call construction
- **Document Management**: Upload, download, and manage Scribd documents
- **Simple Interface**: Easy-to-use API wrapper for Scribd operations

**Best For:** Document sharing platforms, Scribd automation, content publishing.

**Note:** MIT License. Access requires Scribd API key.

**ocicl recipes:** [cl-scribd](https://github.com/ocicl/cl-scribd/blob/master/README.org)

**ocicl registry names:** `cl-scribd`

---


## cl-scrobbler

**System Name:** `cl-scrobbler`

**Purpose:** Last.fm scrobbling library for Common Lisp.

**Why Use It:**
- **Last.fm Integration**: Scrobble music playback to Last.fm
- **Session Management**: Automatic session key creation and restoration
- **Queue System**: Queue tracks for scrobbling when possible
- **Cache Support**: Built-in caching for offline scrobbling
- **Seek Tracking**: Track seeks and skips in addition to playback

**Best For:** Music players, media libraries, Last.fm integration.

**Note:** MIT License. Designed for integration with music applications.

**ocicl recipes:** [cl-scrobbler](https://github.com/ocicl/cl-scrobbler/blob/master/README.org)

**ocicl registry names:** `cl-scrobbler`

---


## cl-reddit

**System Name:** `cl-reddit`

**Purpose:** Reddit API wrapper for Common Lisp.

**Why Use It:**
- **Authentication**: User login with modhash and cookies
- **Search**: Keyword and subreddit search
- **Voting**: Upvote, downvote, unvote functionality
- **Comments**: Post and edit comments
- **Subscriptions**: Subscribe/unsubscribe to subreddits
- **User Text**: Edit user text on posts

**Best For:** Reddit bots, social media integration, content aggregation, automation.

**Note:** Simple API for Reddit interaction.

**ocicl recipes:** [cl-reddit](https://github.com/ocicl/cl-reddit/blob/master/README.org)

**ocicl registry names:** `cl-reddit`

---


## cl-yahoo-finance

**System Name:** `cl-yahoo-finance`

**Purpose:** Access Yahoo Finance stock quotes and historical data.

**Why Use It:**
- **Stock Quotes**: Retrieve current and historical stock data
- **Multiple Authors**: Community-maintained financial data access
- **Historical Data**: Access past stock prices and trends
- **Wiki Documentation**: Comprehensive usage examples on GitHub wiki

**Best For:** Financial applications, stock tracking, portfolio management, market analysis.

**Note:** ARCHIVED September 2025 - Yahoo Finance API no longer available. LLGPL license. Historical interest only.

**ocicl recipes:** [cl-yahoo-finance](https://github.com/ocicl/cl-yahoo-finance/blob/master/README.org)

**ocicl registry names:** `cl-yahoo-finance`

---


## CommonLispFred

**System Name:** `fred`

**Purpose:** Interface to Federal Reserve Economic Data (FRED) API.

**Why Use It:**
- **Economic Data**: Access Federal Reserve economic data series
- **Direct API**: Complete coverage of FRED API functions
- **Object-Oriented**: CLOS objects for categories, series, releases, sources, tags
- **Lazy Loading**: Queries generated on-demand when slots accessed
- **Historical Dates**: Special hist-date type for pre-1900 dates

**Best For:** Economic analysis, financial modeling, research, data visualization, time series analysis.

**Note:** Not endorsed by Federal Reserve. Requires API key. Uses s-xml and drakma. Comprehensive FRED coverage.

**ocicl recipes:** [CommonLispFred](https://github.com/ocicl/CommonLispFred/blob/master/README.org)

**ocicl registry names:** `fred`

---


## cl-weather-jp

**System Name:** `cl-weather-jp`

**Purpose:** Get weather information for locations in Japan.

**Why Use It:**
- **Japanese Weather**: Access Japanese weather data
- **Web Scraping**: Parses weather websites
- **Caching**: Built-in function-cache for efficiency
- **Easy API**: Simple weather lookup

**Best For:** Japanese weather applications, location-based services, weather widgets.

**Note:** BSD 2-Clause license. Version 0.1. Japan-specific weather data.

**ocicl recipes:** [cl-weather-jp](https://github.com/ocicl/cl-weather-jp/blob/master/README.org)

**ocicl registry names:** `cl-weather-jp`

---


## cl-telebot

**System Name:** `telebot`

**Purpose:** Telegram Bot API client for building Telegram bots.

**Why Use It:**
- **Bot Framework**: Complete Telegram Bot API implementation
- **Long Polling**: Built-in long polling support
- **Message Handling**: on-update method for custom logic
- **Echo Bot**: Includes ready-to-use echo bot
- **Reply Helpers**: Convenient reply and send-message functions

**Best For:** Telegram bots, chatbots, notifications, interactive services, automation.

**Note:** Simple API for rapid Telegram bot development. Supports custom bot classes.

**ocicl recipes:** [cl-telebot](https://github.com/ocicl/cl-telebot/blob/master/README.org)

**Additional ASDF systems:** `cl-telebot`

**ocicl registry names:** `cl-telebot`

---


## cl-textmagic

**System Name:** `cl-textmagic`

**Purpose:** TextMagic API client for sending SMS messages.

**Why Use It:**
- **SMS Sending**: Send text messages via TextMagic service
- **REST API**: HTTP-based API integration
- **Dexador**: Modern HTTP client for requests
- **JSON**: Automatic JSON encoding/decoding

**Best For:** SMS notifications, alerts, two-factor auth, messaging integrations.

**Note:** MIT License. Simple wrapper for TextMagic SMS service.

**ocicl recipes:** [cl-textmagic](https://github.com/ocicl/cl-textmagic/blob/master/README.org)

**ocicl registry names:** `cl-textmagic`

---


## oxenfurt

**System Name:** `oxenfurt`

**Purpose:** Client library for the Oxford dictionary API.

**Why Use It:**
- **Oxford API Client**: Client for the Oxford dictionary API with full access to the available REST endpoints
- **Native Lisp Results**: Transforms all results into native Lisp instances, such as `lexical-entry` objects
- **Inspectable Output**: `describe-tree` prints a result's nested structure, including etymologies, senses and grammatical features

**Best For:** Best for Lisp programs that look up word definitions and etymologies through the Oxford dictionary API.

**Note:** Requires an Oxford API app id and key, and is limited by your account's plan.

**Upstream:** [Project source](https://codeberg.org/shinmera/oxenfurt)

**ocicl recipes:** [oxenfurt](https://github.com/ocicl/oxenfurt/blob/master/README.org)

**Additional ASDF systems:** `oxenfurt`

**ocicl registry names:** `oxenfurt`

---


## Github-API-CL

**System Name:** `github-api-cl`

**Purpose:** Lightweight GitHub REST v3 API client SDK.

**Why Use It:**
- **GitHub Integration**: Access GitHub's REST API from Common Lisp
- **HTTP Support**: Built on Dexador for reliable HTTP requests
- **JSON Handling**: Automatic JSON parsing with Yason
- **OAuth Support**: Built-in authentication support

**Best For:** Automating GitHub operations and integrating GitHub with Lisp applications.

**Note:** Licensed under Apache. Author: ccQpein.

**ocicl recipes:** [Github-API-CL](https://github.com/ocicl/Github-API-CL/blob/master/README.org)

**ocicl registry names:** `github-api-cl`

---


## clohost

**System Name:** `clohost`

**Purpose:** A client library for the Cohost API.

**Why Use It:**
- **Cohost Integration**: Programmatic access to Cohost social media platform
- **JSON Handling**: Modern JSON parsing with com.inuoe.jzon
- **HTTP Client**: Drakma-based HTTP communication
- **Crypto Support**: Built-in cryptographic utilities
- **MIME Detection**: Automatic MIME type handling for uploads

**Best For:** Building applications that interact with the Cohost social media platform.

**Note:** Licensed under zlib. Author: Yukari Hafner.

**ocicl recipes:** [clohost](https://github.com/ocicl/clohost/blob/master/README.org)

**ocicl registry names:** `clohost`

---


## datamuse

**System Name:** `datamuse`

**Purpose:** Common Lisp library for accessing the Datamuse word-finding API.

**Why Use It:**
- **Word Finding**: Query for words by meaning, sound, spelling
- **Rhyme Detection**: Find rhyming words
- **API Access**: Access to comprehensive word relationship database
- **JSON Results**: Parse API responses automatically

**Best For:** Natural language processing, word games, and poetry applications.

**Note:** Licensed under MIT. Author: modula t.

**ocicl recipes:** [datamuse](https://github.com/ocicl/datamuse/blob/master/README.org)

**ocicl registry names:** `datamuse`

---


## jenkins

**System Name:** `jenkins.api`

**Purpose:** Bindings for Jenkins REST API.

**Why Use It:**
- **Jenkins Integration**: Control Jenkins CI from Lisp
- **REST API**: Complete Jenkins API bindings
- **Job Management**: Create, trigger, query jobs
- **Build Info**: Get build status and results
- **CI/CD**: Integrate with Jenkins pipelines
- **DSL**: High-level DSL for Jenkins operations

**Best For:** CI/CD automation, build tools, DevOps integration.

**Note:** Licensed under LLGPLv3. Author: Jan Moringen. Note: Actual system name is jenkins.api.

**ocicl recipes:** [jenkins](https://github.com/ocicl/jenkins/blob/master/README.org)

**ocicl registry names:** `jenkins.api`

---


## lispcord

**System Name:** `lispcord`

**Purpose:** A client library for the Discord bot API.

**Why Use It:**
- **Discord Bots**: Create Discord bots in Common Lisp
- **REST API**: Complete Discord REST API implementation
- **WebSockets**: Real-time event handling via WebSocket gateway
- **Rate Limiting**: Built-in rate limit handling
- **Cache System**: Efficient caching of Discord objects
- **Rich Types**: Classes for users, channels, guilds, messages, embeds
- **Permissions**: Discord permission system support
- **Emoji Support**: Custom and standard emoji handling
- **Event System**: Comprehensive event handling system

**Best For:** Building Discord bots, chat automation, server management tools, or integrating Discord with Common Lisp applications.

**ocicl recipes:** [lispcord](https://github.com/ocicl/lispcord/blob/master/README.org)

**ocicl registry names:** `lispcord`

---


## lunamech-matrix-api

**System Name:** `lunamech-matrix-api`

**Purpose:** An implementation of the Matrix API taken from LunaMech.

**Why Use It:**
- **Matrix Protocol**: Complete Matrix chat protocol implementation
- **REST API**: Full Matrix REST API coverage
- **User API**: Client-side Matrix operations
- **Admin API**: Server administration functionality
- **Spaces**: Matrix Spaces support
- **Sync**: Real-time synchronization
- **Events**: Matrix event handling
- **Multiple Versions**: Supports multiple Matrix API versions (v2-v13)
- **MOP Protocol**: Metaobject protocol for API calls

**Best For:** Building Matrix chat clients, bots, bridges, or integrating Matrix protocol into Common Lisp applications.

**ocicl recipes:** [lunamech-matrix-api](https://github.com/ocicl/lunamech-matrix-api/blob/master/README.org)

**ocicl registry names:** `lunamech-matrix-api`

---


## translate-client

**System Name:** `translate-client`

**Purpose:** A client to online web-server translators, currently only google translate.

**Why Use It:**
- **Translation API**: Google Translate access
- **HTTP Client**: Dexador-based
- **JSON**: Yason parsing
- **URI Handling**: QURI support
- **MIT License**: Permissive license

**Best For:** Applications needing automated text translation via Google Translate API.

**ocicl recipes:** [translate-client](https://github.com/ocicl/translate-client/blob/master/README.org)

**ocicl registry names:** `translate-client`

---


## studio-client

**System Name:** `studio-client`

**Purpose:** Client library for the Studio image hosting service.

**Why Use It:**
- **Image Hosting**: Upload and manage images on Studio
- **HTTP Client**: North-core integration for HTTP
- **JSON Support**: Com.inuoe.jzon for JSON parsing
- **Documentation**: Documentation-utils integration
- **API Client**: Programmatic Studio service access
- **zlib License**: Permissive licensing

**Best For:** Applications that need to integrate with the Studio image hosting service for image uploads and management.

**ocicl recipes:** [studio-client](https://github.com/ocicl/studio-client/blob/master/README.org)

**ocicl registry names:** `studio-client`

---


## cl-lastfm

**System Names:** `cl-lastfm-test`, `cl-lastfm`

**Purpose:** A Common Lisp wrapper around Last.fm 2.0 web service.

**Why Use It:**
- **Last.fm Wrapper**: Wraps the Last.fm 2.0 web service
- **API Coverage**: README checklist marks implemented methods such as `artist.getInfo`, `album.search` and `artist.getTopAlbums`
- **API Key**: Requests take a Last.fm API key

**Best For:** Fetching artist, album and other music data from Last.fm.

**Note:** Only part of the Last.fm API is implemented; the README marks the rest unchecked.

**Upstream:** [Project source](https://github.com/nlamirault/cl-lastfm)

**ocicl recipes:** [cl-lastfm](https://github.com/ocicl/cl-lastfm/blob/master/README.org)

**ocicl registry names:** `cl-lastfm`, `cl-lastfm-test`

---


## cl-telegram-bot-media

**System Name:** `cl-telegram-bot-media`

**Purpose:** Media files for cl-telegram-bot documentation.

**Upstream:** [Project source](https://github.com/40ants/cl-telegram-bot-media)

**ocicl recipes:** [cl-telegram-bot-media](https://github.com/ocicl/cl-telegram-bot-media/blob/master/README.org)

**ocicl registry names:** `cl-telegram-bot-media`

---


## cl-voipms

**System Name:** `voipms`

**Purpose:** Common Lisp HTTP api client to the voip.ms api.

**Why Use It:**
- **voip.ms Client**: HTTP API client for the voip.ms API
- **SMS Retrieval**: `voipms:get-sms` fetches messages by contact and start date
- **Auth Object**: `make-voipms-auth` holds the username and password

**Best For:** Accessing a voip.ms account from Lisp.

**Upstream:** [Project source](https://github.com/erjoalgo/cl-voipms)

**ocicl recipes:** [cl-voipms](https://github.com/ocicl/cl-voipms/blob/master/README.org)

**ocicl registry names:** `voipms`

---


## lastfm

**System Name:** `lastfm`

**Purpose:** Last.fm API for Common Lisp.

**Why Use It:**
- **Last.fm API**: Interface for the last.fm API, including services that need authentication
- **Song Generators**: Includes song generators for extra functionality
- **Config File**: API key and shared secret are stored in a `.lastfmrc` config file

**Best For:** Querying Last.fm data and services from Common Lisp.

**Note:** Requires a last.fm API key and shared secret.

**Upstream:** [Project source](https://github.com/mihaiolteanu/lastfm)

**ocicl recipes:** [lastfm](https://github.com/ocicl/lastfm/blob/master/README.org)

---


## lemmy-api

**System Names:** `lemmy-api`, `lemmy-api/base`

**Purpose:** Bindings to the Lemmy API.

**Why Use It:**
- **Lemmy Bindings**: Object-oriented bindings to the Lemmy API
- **OpenAPI Based**: Interfaces, endpoints, enums and types are defined according to the OpenAPI specification

**Best For:** Programs that interact with Lemmy instances from Common Lisp.

**Upstream:** [Project source](https://git.sr.ht/~yana/lemmy-api)

**ocicl recipes:** [lemmy-api](https://github.com/ocicl/lemmy-api/blob/master/README.org)

**ocicl registry names:** `lemmy-api`, `lemmy-api_slash_base`

---


## openweathermap

**System Name:** `openweathermap`

**Purpose:** Common Lisp client for the OpenWeatherMap API.

**Why Use It:**
- **Multiple APIs**: Client library for several OpenWeatherMap APIs, with modules for current weather, forecast, geocoding and air pollution
- **Simple Setup**: Configure the key with `configure-api-key`, then call functions like `fetch-current-weather`
- **Hash-Table Results**: JSON responses are decoded to hash-tables with string keys via `com.inuoe.jzon`, read with `ht-get`
- **Separate Test Suites**: Unit tests are separate from live-API integration tests, with per-API OpenAPI specs kept in the project

**Best For:** Best for Common Lisp programs that need weather, forecast or geocoding data from OpenWeatherMap.

**Note:** Under active development with large portions AI-assisted; requires an OpenWeatherMap API key.

**Upstream:** [Project source](https://github.com/DarrenN/openweathermap)

**ocicl recipes:** [openweathermap](https://github.com/ocicl/openweathermap/blob/main/README.org)

---


## pantry

**System Name:** `pantry`

**Purpose:** Common Lisp client for the Pantry JSON storage service.

**Why Use It:**
- **Pantry Client**: Client for the Pantry JSON storage service, which stores data in objects called baskets
- **Basket Operations**: Provides `create-basket`, `get-basket`, `update-basket` and `delete-basket`
- **Merging Updates**: `update-basket` merges new data with the existing basket contents
- **Automatic JSON**: Common Lisp data structures are converted to JSON, and non-object payloads are wrapped as `{"value": ...}`

**Best For:** Best for Lisp programs that keep small JSON settings or state in the Pantry cloud service.

**Note:** Requires dexador and com.inuoe.jzon.

**Upstream:** [Project source](https://github.com/dotemacs/pantry)

**ocicl recipes:** [pantry](https://github.com/ocicl/pantry/blob/main/README.org)

---


## slack-client

**System Name:** `slack-client`

**Purpose:** Slack Real Time Messaging API Client.

**Upstream:** [Project source](https://github.com/kkazuo/slack-client)

**ocicl recipes:** [slack-client](https://github.com/ocicl/slack-client/blob/master/README.org)

**ocicl registry names:** `slack-client`

---


## sprint-stars

**System Name:** `stars`

**Purpose:** Display the stars of a GitHub User.

**Upstream:** [Project source](https://github.com/z3t0/sprint-stars)

**ocicl recipes:** [sprint-stars](https://github.com/ocicl/sprint-stars/blob/master/README.org)

**ocicl registry names:** `stars`

---


## twfy

**System Name:** `twfy`

**Purpose:** Common Lisp bindings for the TheyWorkForYou API.

**Why Use It:**
- **API Bindings**: Wraps the TheyWorkForYou API for UK political data
- **Function Per Command**: Each API command has an exported function, e.g. `getMP` becomes `get-mp`
- **Response Decoding**: JS responses can be parsed into Lisp structures with CL-JSON
- **Output Formats**: `*output-format*` selects js, xml, php or rabx

**Best For:** Best for querying UK parliamentary data from Lisp.

**Note:** The author says it has rough edges and an API key is required.

**Upstream:** [Project source](https://github.com/jamtho/twfy)

**ocicl recipes:** [twfy](https://github.com/ocicl/twfy/blob/master/README.org)

**ocicl registry names:** `twfy`

---


## webapi

**System Name:** `webapi`

**Purpose:** CLOS-based wrapper builder for Web APIs.

**Why Use It:**
- **Request Classes**: Define each API request as a CLOS class with the `webapi:request-class` metaclass
- **Generic Hooks**: Specialize `request-path`, `query-parameters` and `parse` per request
- **Base URI**: A base class sets the API base URI through default initargs
- **Send Function**: `webapi:send` sends a request instance

**Best For:** Best for building CLOS-style client wrappers around web APIs such as GitHub's.

**Upstream:** [Project source](https://github.com/fukamachi/webapi)

**ocicl recipes:** [webapi](https://github.com/ocicl/webapi/blob/master/README.org)

**ocicl registry names:** `webapi`

---
