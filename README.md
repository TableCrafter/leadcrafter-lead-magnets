# LeadCrafter - Grand Slam Lead Magnets

[![WordPress Plugin Version](https://img.shields.io/wordpress/plugin/v/leadcrafter-lead-magnets.svg?style=flat-square)](https://wordpress.org/plugins/leadcrafter-lead-magnets/)
[![License](https://img.shields.io/badge/License-GPL%20v2-blue.svg?style=flat-square)](https://www.gnu.org/licenses/gpl-2.0.html)

Build high-converting lead magnets in WordPress with AJAX-powered forms, Kit.com integration, and a data-resilience fallback that ensures you never lose a subscriber.

[WordPress.org listing](https://wordpress.org/plugins/leadcrafter-lead-magnets/) | [Report an issue](https://github.com/TableCrafter/leadcrafter-lead-magnets/issues)

---

**LeadCrafter - Grand Slam Lead Magnets** is the ultimate multi-service platform for creators who want to build high-converting audiences. Craft **Grand Slam Lead Magnets** and capture **Qualified Leads** across multiple email service providers, starting with Kit.com (ConvertKit) integration.

## The Strategic Advantage

- **Value-First Lead Generation:** Offer massive value upfront to build trust and authority.
- **Grand Slam Magnets:** Optimized form layouts designed for high conversion and low friction.
- **Qualified Leads:** Sync high-intent subscribers directly to your email marketing platform (starting with Kit.com).
- **Zero Friction:** AJAX-powered submissions mean no page reloads, keeping users in your content loop.
- **Fail-Safe Delivery:** Our "Data Resilience" bridge ensures you never lose a single lead, even if the API connection hiccups.

## Installation

1. Upload the `leadcrafter-lead-magnets` folder to the `/wp-content/plugins/` directory, or install directly from [WordPress.org](https://wordpress.org/plugins/leadcrafter-lead-magnets/).
2. Activate the plugin through the **Plugins** menu in WordPress.
3. Go to **Settings > LeadCrafter** to configure your API credentials and form settings.

## Usage

Use the following shortcode to drop your lead magnet anywhere:

```text
[leadcrafter]
```

**Attributes (Customize Your Offer):**
- `form_id`: Override the default form ID.
- `title`: Your compelling headline.
- `button_text`: The call to action (e.g., "Claim This Offer").
- `placeholder`: Email input placeholder text.

Example:
```text
[leadcrafter title="Get The Strategic Checklist" button_text="I Want This!"]
```

## Security

- Protected by WordPress nonces.
- Server-side proxy keeps your API Secret hidden from the public.
- Sanitized data ensuring high-quality, safe lead capture.

---

Part of the Crafter plugin family by [TableCrafter](https://github.com/TableCrafter).
