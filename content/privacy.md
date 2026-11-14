---
title: "Privacy"
description: "How 1 in 7 handles your data. Spoiler: by default, nothing leaves your device."
date: "2026-05-28"
lastmod: "2026-05-28"
draft: false
toc: false
search: false
tags: ["privacy", "data"]
keywords: ["privacy", "data handling", "GDPR"]
---

# Privacy

This site is built to handle your data with care. Symptom information is sensitive, and we treat it that way.

## What stays on your device

Everything below lives only in your browser. It is **never transmitted** to any server, never read by us, and never shared with third parties.

| What | Where |
|---|---|
| Symptom quiz answers (current session) | In-memory only; cleared when you navigate away. Nothing is saved. |
| Symptom tracker entries | IndexedDB database `endo-tracker` (on your device only) |
| Theme preference (light/dark) | `localStorage` key `theme` |
| Language preference | `localStorage` key `site-language` |
| Sidebar expand/collapse state | `localStorage` key `sidebar-groups` |

You can clear all of this at any time using your browser's "Clear site data" option, or use the button below.

<div id="clear-data-section">
<button type="button" id="clear-my-data" class="home-hero-cta-secondary" style="cursor:pointer; display:inline-block; margin-top:0.5rem;">Clear my data</button>
<p id="clear-data-msg" aria-live="polite" style="margin-top:0.5rem;"></p>
</div>

<script>
document.getElementById('clear-my-data').addEventListener('click', function() {
    var msg = document.getElementById('clear-data-msg');
    try {
        localStorage.clear();
        var dbs = ['endo-tracker'];
        var deleted = 0;
        dbs.forEach(function(name) {
            var req = indexedDB.deleteDatabase(name);
            req.onsuccess = function() { deleted++; if (deleted === dbs.length) msg.textContent = 'All site data cleared.'; };
            req.onerror = function() { deleted++; if (deleted === dbs.length) msg.textContent = 'localStorage cleared. Some databases could not be deleted.'; };
        });
        if (typeof indexedDB === 'undefined') msg.textContent = 'localStorage cleared.';
    } catch(e) {
        msg.textContent = 'Error: ' + e.message;
    }
});
</script>

## What we send to third parties

By default: **nothing**.

The only third-party submission on the site is the surgery cost reporting form on the [Surgery Costs](/surgery-costs/) page, sent to [Formspree](https://formspree.io). That form is **opt-in only**; you choose to fill it in and submit. Without that action, no data leaves your device.

## Fonts and analytics

- **Fonts:** The Figtree typeface is self-hosted from this domain. We do not load fonts from Google Fonts or any other third-party CDN, so your IP is not shared with font providers.
- **Analytics:** We do not run any analytics tracker (no Google Analytics, no Plausible, no Fathom, no Heap).
- **Cookies:** This site sets no cookies of any kind.

## Data sharing

We do not sell, rent, or share your data with anyone. Because we do not collect data in the first place, there is nothing to sell.

## Your rights under GDPR / CCPA

You have the right to know what data we hold about you, to have it deleted, and to opt out of any processing. Because we do not store data on our servers, this is straightforward: clear your browser's site data and the slate is wiped clean.

If you submitted the surgery cost form, you can request deletion of that submission by emailing [privacy@1in7.info](mailto:privacy@1in7.info).

## Children

This site contains medical information that may not be appropriate for children under 13. We do not knowingly collect any information from children.

## Changes to this notice

If we change anything that affects what data is collected or how it's used, the change will be flagged at the top of this page for at least 90 days, and the date below will be updated.

*Last updated: 2026-05-28*
