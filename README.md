# Instagram Profile Scraper

A Python client for scraping Instagram profiles using the [Lobstr.io Instagram Profile Scraper API](https://www.lobstr.io/store/instagram-profile-scraper).

This tool leverages Lobstr.io's asynchronous API to efficiently collect detailed data from public Instagram profiles at scale, without requiring you to manage accounts, proxies, or headless browsers.

## Features

-   **Rich Data**: Collects 70+ meaningful data points per Instagram profile.
-   **No Login Required**: Access public data without needing an Instagram account.
-   **Bulk Processing**: Upload lists of user URLs via `.txt`, `.csv`, or `.tsv` files.
-   **High Performance**: Async API architecture for fast, non-blocking scraping.
-   **Scalable**: No hard limit on the number of profiles you can scrape.
-   **Flexible Export**: Export results to CSV, or easily integrate with JSON, Google Sheets, S3, etc. via Lobstr.
-   **Scheduling**: Support for recurring profile monitoring (via the platform).
-   **Comprehensive**: Dedicated scrapers available for collecting all posts and Reels.
-   **Integrations**: Connect with 3000+ apps via Make.com.
-   **Memory Efficient**: Streams large result sets directly to disk.
-   **Interactive CLI**: Easy-to-use command line interface for managing scraping jobs (squids).

## Data Attributes

The scraper collects the following data points for each profile:

| | | |
|---|---|---|
| 🔗 all_external_urls[].url | 📝 all_external_urls[].title | 🏷️ all_external_urls[].link_type |
| 🌐 all_external_urls[].lynx_url | 📖 biography | 📞 business_contact_method |
| 📧 business_email | ☎️ business_phone_number | 🏢 category |
| 🔗 external_url.url | 📝 external_url.title | 🌐 external_url.lynx_url |
| 🏷️ external_url.link_type | 🆔 fbid | 👥 followers_count |
| 👤 follows_count | 👨💼 full_name | ⚙️ functions |
| 📺 has_channel | 🎬 has_clips | 📚 has_guides |
| ⭐ highlight_reel_count | 🎥 igtv_video_count | 💼 is_business_account |
| 🔒 is_private | 👔 is_professional_account | ✅ is_verified |
| 🆕 joined_recently | 🎬 latest_igtv_video.id | 🔗 latest_igtv_video.url |
| ❤️ latest_igtv_video.likes | 📝 latest_igtv_video.title | 👁️ latest_igtv_video.views |
| 💬 latest_igtv_video.caption | 💭 latest_igtv_video.comments | ⏱️ latest_igtv_video.duration |
| 📍 latest_igtv_video.location | 📅 latest_igtv_video.posted_at | 🔖 latest_igtv_video.shortcode |
| 🖼️ latest_igtv_video.thumbnail_url | 📸 latest_post.id | 🔗 latest_post.url |
| 📋 latest_post.type | ❤️ latest_post.likes | 👁️ latest_post.views |
| 💬 latest_post.caption | 💭 latest_post.comments | 🎥 latest_post.is_video |
| 📍 latest_post.location | 📅 latest_post.posted_at | 🔖 latest_post.shortcode |
| 🎵 latest_post.audio_info.audio_id | 🎶 latest_post.audio_info.song_name | 🎤 latest_post.audio_info.artist_name |
| 🔊 latest_post.audio_info.uses_original_audio | 📏 latest_post.dimensions.width | 📐 latest_post.dimensions.height |
| 🖼️ latest_post.display_url | 🔢 latest_post.media_count | 🏷️ latest_post.product_type |
| 🏷️ latest_post.tagged_users | 🔗 related_profiles[].username | 👨💼 related_profiles[].full_name |
| 🆔 native_id | 📊 posts_count | 🆔 profile_id |
| 👤 profile_picture_url | 🔗 profile_url | ⏰ scraping_time |
| 👤 username | | |

## Setup

1.  **Get your API Key**:
    To use this script, you need an API key. [Get your free API key here](https://app.lobstr.io/dashboard/api).

2.  **Install dependencies**:
    ```bash
    pip install -r requirements.txt
    ```

3.  **Configure Environment**:
    Create a `.env` file from the example:
    ```bash
    cp .env.example .env
    ```
    Then edit `.env` and paste your API key:
    ```
    API_KEY=your_lobstr_api_key_here
    ```

## Usage

You can run the scraper for a single profile or a batch of profiles.

### Scrape a Single Profile
```bash
python main.py --url https://instagram.com/cristiano
```

### Scrape Multiple Profiles
Create a file containing the URLs you want to scrape. Supported formats are:
-   **TXT** (`.txt`): One URL per line.
-   **CSV** (`.csv`): Must have a header row with a `url` column.
-   **TSV** (`.tsv`): Tab-separated values.

**Example `urls.txt`:**
```text
https://instagram.com/cristiano
https://instagram.com/leomessi
@therock
```

Run the scraper with the file:
```bash
python main.py --file urls.txt --slots 5
```

### Arguments
-   `--url`: Scrape a single specific URL.
-   `--file`: Path to a file containing a list of URLs.
-   `--slots`: (Optional) Number of concurrent scraping slots to use (default: 1).
-   `--verbose`: (Optional) Enable debug logging.

## Full Tutorial

Want to learn more about how this works? Check out the full tutorial:
[Read how to scrape Instagram profiles using Python](https://www.lobstr.io/blog/scrape-instagram-profiles-python)
