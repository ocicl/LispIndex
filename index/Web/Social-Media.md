# Web: Social-Media

4 libraries

---

## glacier

**System Name:** `glacier`

**Purpose:** Lightweight framework for creating Mastodon bots.

**Why Use It:**
- **Mastodon Bots**: Easy bot creation for Mastodon/Fediverse
- **Streaming**: Real-time websocket updates
- **Commands**: Easy command registration with prefix support
- **Scheduling**: after, after-every, on for timed posts
- **Tooter Integration**: Built on tooter library
- **Content Warnings**: Automatic CW generation
- **Handlers**: on-update, on-notification, on-delete callbacks
- **Polls**: Support for creating polls
- **BSD Licensed**: Open source

**Best For:** Social media bots, Mastodon automation, Fediverse integration.

**Note:** BSD 3-Clause license. Tooter objects throughout API.

**ocicl recipes:** [glacier](https://github.com/ocicl/glacier/blob/master/README.org)

**ocicl registry names:** `glacier`

---


## multiposter

**System Name:** `multiposter`

**Purpose:** Post to multiple social media platforms.

**Why Use It:**
- **Moved to Codeberg**: Project relocated in August 2025
- **By Shinmera**: Check https://shinmera.com/projects/multiposter

**Best For:** Social media posting, cross-posting.

**Note:** This repository no longer receives updates. Use Codeberg instead.

**ocicl recipes:** [multiposter](https://github.com/ocicl/multiposter/blob/master/README.org)

**ocicl registry names:** `multiposter`

---


## chirp

**System Name:** `chirp`

**Purpose:** Twitter API client library for Common Lisp with OAuth authentication and streaming support.

**Why Use It:**
- **Complete API Coverage**: Access to Twitter REST and Streaming APIs
- **OAuth Flow**: Built-in PIN-based and other authentication methods
- **Streaming Support**: Real-time timeline and user streams
- **Helper Functions**: Convenience methods for common operations
- **Entity Handling**: Functions for URLs, mentions, hashtags expansion
- **Rate Limiting**: Query and respect API rate limits

**Best For:** Twitter bots, social media monitoring, sentiment analysis, or building Twitter clients.

**Note:** DEPRECATED: Library will nag on load and may be intentionally broken. Twitter (X) has become problematic. Consider alternatives. API keys should be kept secret. Example keys provided for testing only.

**ocicl recipes:** [chirp](https://github.com/ocicl/chirp/blob/master/README.org)

**ocicl registry names:** `chirp`

---


## tooter

**System Name:** `tooter`

**Purpose:** A client library for Mastodon instances.

**Why Use It:**
- **Mastodon API**: Full Mastodon client
- **Social Media**: Interact with Mastodon
- **REST API**: HTTP-based API client
- **JSON Parsing**: Yason integration
- **Drakma**: HTTP requests
- **API v2 & v6**: Multiple API versions
- **Zlib License**: Very permissive
- **Well Documented**: Comprehensive documentation

**Best For:** Applications needing to interact with Mastodon social network, post content, or build Mastodon bots.

**ocicl recipes:** [tooter](https://github.com/ocicl/tooter/blob/master/README.org)

**ocicl registry names:** `tooter`

---
