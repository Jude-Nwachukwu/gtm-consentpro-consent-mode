# ConsentPro Consent Mode

A Google Tag Manager custom tag template for implementing Google Consent Mode v2 with [ConsentPro](https://consentpro.com) — without writing a single line of code.

---

## Overview

This template connects ConsentPro's consent management platform to Google Consent Mode v2 directly inside GTM. It handles both the **Default** command (setting the initial consent state on page load) and the **Update** command (pushing the visitor's actual choices after they interact with the consent banner).

Whether you want to set a blanket denied state at startup or pull live consent choices straight from ConsentPro, this template gives you full control through a simple tag configuration — no custom HTML, no manual scripting.

---

## When to Use This Template

Use this template if you are running ConsentPro as your consent management platform on a website that uses Google Tag Manager and you need to implement Google Consent Mode v2. You will typically deploy two separate tags using this template — one for the Default command and one for the Update command.

---

## Features

- Set default consent states as all denied, all granted, or dynamically resolved from ConsentPro
- Update consent states automatically when a visitor makes or changes their choices
- Supports all seven Google Consent Mode v2 consent types
- Optional URL passthrough for ad click and session data
- Optional ads data redaction when ad consent is denied
- Optional dataLayer event push on every consent action
- Native ConsentPro event listener support for automatic real-time updates
- Console logging for easy debugging during development
- Reads ConsentPro's own first-party cookie as a fallback when the consent API has not yet initialised

---

## Installation

### From the Community Template Gallery *(coming soon)*

Once published, you can add this template directly inside GTM:

1. In your GTM container, go to **Templates**
2. Click **Search Gallery** in the Tag Templates section
3. Search for **ConsentPro Consent Mode**
4. Click the template and select **Add to workspace**

### From GitHub

1. Download the `.tpl` file from this repository
2. In GTM, go to **Templates** and click **New** under Tag Templates
3. Click the **⋮ menu** (top right) and select **Import**
4. Select the downloaded `.tpl` file
5. Save the template

---

## Setup: Two Tags, One Purpose

You need two separate tags using this template — one running the Default command and one running the Update command. They do different jobs and fire at different times.

---

## Tag Configuration

### Consent Mode Command

The first thing you configure is which command the tag should execute.

| Option | What it does |
|---|---|
| **Default** | Sets the initial consent state before any visitor interaction |
| **Update** | Sends the visitor's actual consent choices to Google |

---

### Default Command Settings

Use the Default command on your **Consent Initialization** trigger so it fires as early as possible on every page.

#### Wait Time Before Consent Update

How long (in milliseconds) Google tags should pause and wait for a consent update before they fire. The default is 500ms, which works for most setups. Increase this if ConsentPro takes longer to initialise on your site — for example, if it loads via an async script.

#### Apply a Default Value to All Consent Types

This dropdown controls how the initial consent state is set for each consent type you have selected below it.

| Option | What it does |
|---|---|
| **Denied** | Sets all selected consent types to denied at startup. Recommended for GDPR and most privacy-first implementations. |
| **Granted** | Sets all selected consent types to granted at startup. Only use this where you have a lawful basis to do so without prior consent. |
| **Use Consent API** | Reads the visitor's existing consent choices from ConsentPro (via the ConsentPro API or first-party cookie) and uses those as the default. Useful for returning visitors who have already made their choices. Falls back to denied if no choices are found. |

#### Consent Types (Default)

These checkboxes control which consent types are included in the default command. All are enabled by default. Untick any that are not relevant to your implementation.

| Consent Type | What it covers |
|---|---|
| **security_storage** | Authentication and fraud prevention. Mapped to ConsentPro's Essential category — always granted. |
| **analytics_storage** | Analytics cookies such as session duration and page views |
| **functionality_storage** | Cookies that support site features like language preferences |
| **personalization_storage** | Personalisation cookies such as saved preferences or recommendations |
| **ad_storage** | Advertising cookies |
| **ad_user_data** | Sending user data to Google for advertising purposes |
| **ad_personalization** | Personalised advertising |

---

### Update Command Settings

The Update command reads the visitor's actual consent choices from ConsentPro and sends them to Google. Configure this tag to fire after the visitor has interacted with the consent banner.

#### Consent Types (Update)

Same set of consent types as above. Untick any that do not apply. The template maps each consent type to the corresponding ConsentPro consent category automatically.

| GTM Consent Type | ConsentPro Category |
|---|---|
| security_storage | Essential (always granted) |
| analytics_storage | Analytics |
| functionality_storage | Personalization |
| personalization_storage | Personalization |
| ad_storage | Marketing |
| ad_user_data | Marketing |
| ad_personalization | Marketing |

#### Use The ConsentPro Native Update Event

When this is ticked, the tag does not rely solely on a GTM trigger to fire the update. Instead, it fires immediately when the tag executes and also listens for ConsentPro's own `consent-updated` event — so every time a visitor changes their choices, Google Consent Mode is updated automatically without needing a separate GTM trigger or custom event setup.

This is the recommended option for most implementations. Leave it unticked only if you prefer to control the update timing entirely through your own GTM triggers.

---

### Advanced Consent Settings

These settings are optional and apply to both the Default and Update commands.

#### Enable URL Passthrough for Ad Click and Session Data

When ad consent has not been granted, Google tags cannot store ad click identifiers in cookies. Enabling this option passes that information through the URL instead, which can help preserve some conversion measurement accuracy in a consent-denied state. Only enable this if you have reviewed Google's guidance on URL passthrough and it suits your setup.

#### Enable Ads Data Redaction

When enabled, advertising identifiers are stripped from network requests made by Google Ads and Floodlight tags whenever ad consent is denied. Enabling this alongside URL passthrough gives you a more privacy-compliant measurement setup for visitors who have not consented to advertising.

#### Push Consent Actions to the Data Layer

When ticked, the tag pushes a dataLayer event each time a consent command executes. This is useful for triggering other tags or for debugging. The event names are:

| Command | dataLayer event name |
|---|---|
| Default | `gtm_cp_cm_default` |
| Update | `gtm_cp_cm_update` |

---

### Optional Config

#### Enable Logging to Console

Tick this during development or testing to see detailed log messages in the browser console. Each step of the consent resolution process is logged — which source provided the consent choices, what was sent to Google, and which dataLayer events were pushed.

Turn this off before publishing to production.

---

## Triggering Recommendations

| Tag | Recommended Trigger |
|---|---|
| Default command | Consent Initialization — All Pages |
| Update command (with **Use ConsentPro Native Update Event** ticked) | DOM Ready or Window Loaded |
| Update command (without the native event option) | Custom Event matching your ConsentPro banner interaction event |

The Default tag must fire as early as possible — Consent Initialization ensures it runs before any other tags are evaluated. The Update tag needs to fire after ConsentPro has loaded and the visitor's choices are available.

---

## How Consent Is Resolved

When the **Update** command or the **Use Consent API** default option needs to read consent choices, it looks in two places in order:

1. **ConsentPro API** — reads live choices directly from ConsentPro if it has already initialised on the page
2. **ConsentPro cookie** — reads the `fs-consent` first-party cookie that ConsentPro writes after a visitor makes their choices, as a fallback for pages where the API may not yet be available

If neither source has data, the update is skipped (trigger mode) or falls back to denied (API default mode). See the [ConsentPro developer documentation](https://docs.consentpro.com/v2/developer/api) for more on the consent API and cookie structure.

---

## Testing

1. Add the template to your GTM workspace and create your two tags (Default and Update)
2. Enable **Enable Logging to Console** on both tags during testing
3. Open GTM Preview Mode and load your site
4. Open your browser's developer console
5. Check for `ConsentPro CM:` log messages confirming which command ran, which consent source was used, and what payload was sent to Google
6. Accept or decline consent in the banner and verify the Update tag fires and logs the correct choices
7. Confirm consent state changes in the Google tag diagnostics panel or via `window.google_tag_data.ics.entries` in the console

Once everything looks correct, untick **Enable Logging to Console** and publish.

---

## Troubleshooting

| Issue | Likely cause | Fix |
|---|---|---|
| Default tag fires but consent state is not being set | Tag is not firing on Consent Initialization | Change the trigger to **Consent Initialization — All Pages** |
| Update tag fires but choices are not reaching Google | ConsentPro has not finished loading when the tag fires | Enable **Use The ConsentPro Native Update Event** so the tag listens for ConsentPro's own update signal |
| Consent choices show as denied even though the visitor accepted | The Update tag is not firing after banner interaction | Check your trigger setup or enable the native event listener option |
| No console logs appearing | Logging is not enabled | Tick **Enable Logging to Console** in Optional Config |
| Tag fires but the console shows no consent choices found | ConsentPro API and cookie are both unavailable at that point | Ensure ConsentPro loads before your GTM container, or increase the **Wait Time Before Consent Update** value |

---

## Notes and Limitations

- This template is designed for **web containers only**. Server-side GTM is not supported.
- ConsentPro must be installed and running on your site for the Update command and the **Use Consent API** default option to work. The template cannot create consent choices — it only reads and forwards them.
- The `security_storage` consent type is always set to granted, as ConsentPro treats Essential cookies as non-optional.
- `functionality_storage` is mapped to ConsentPro's Personalization category, as ConsentPro does not have a separate functionality consent type.

---

## License

This template is released under the [Apache 2.0 License](LICENSE).

---

## Useful Resources

This template is maintained by the team at **Dumb Data** — we build GTM templates, measurement tools, and practical resources for analytics and tracking professionals.

- 🌐 [dumbdata.co](https://dumbdata.co/)
- 📦 [More GTM Custom Templates](https://dumbdata.co/gtm-custom-templates/)
- 🛠️ [Tools and Templates](https://dumbdata.co/tools-and-templates/)
- 📝 [Blog](https://dumbdata.co/blog/)
- 🔍 [Free GA4 Audit Tool](https://dumbdata.co/tools-and-templates/free-google-analytics-ga4-audit-tool/?ref=popup)
- 🔗 [Free UTM Audit Tool](https://dumbdata.co/tools-and-templates/free-utm-audit-tool/?ref=popup)
- 📬 [Contact Us](https://dumbdata.co/contact-us/)
