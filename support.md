---
title: GusHealth Support
---

# GusHealth — Support

GusHealth is a personal calorie, protein, exercise, and weight tracker for iPhone. This page covers how to get help.

## Getting help

For questions, bug reports, or feedback, email:

📧 **gustavo.murad.psi@gmail.com**

Replies happen within a few business days. Mention your iOS version and GusHealth app version (Settings → About) if reporting a bug.

## Frequently asked

**Q: Is GusHealth free?**
A: Yes. There are no in-app purchases or subscriptions.

**Q: Does GusHealth need an internet connection?**
A: No, not for normal use. Everything works offline. The optional "AI Assist" feature needs internet to talk to the AI provider you choose, Google Gemini or Anthropic Claude.

**Q: How do I set up AI Assist?**
A: First choose your provider in Settings → AI Assistant → Provider. Google Gemini is the default. You then add your own API key for that provider:

- **Google Gemini** (free for personal use): Tap Add Meal → AI Assisted, OR Settings → AI Assistant → Google Gemini API key. The in-app walkthrough has 7 steps and takes about 30 seconds. You'll need a free Google account.
- **Anthropic Claude** (paid): Tap Add Meal → AI Assisted, OR Settings → AI Assistant → Anthropic API key. The in-app walkthrough has 6 steps and shows you how to get a key from the Anthropic Console. You'll need an Anthropic account with a payment method.

**Q: Where is my data stored?**
A: On your device. Optionally, you can enable iCloud backup in Settings, which syncs your data to your own private iCloud database. The developer of GusHealth has no access to your data either way.

**Q: How do I delete all my data?**
A: Settings → Data → Erase all GusHealth data. Three scopes available: erase logs only, logs + iCloud copy, or everything (full reset including profile and both AI keys).

**Q: Can I export my data?**
A: Yes — Settings → Data → Export my data. Produces a single JSON file with everything; share via the iOS share sheet (Files, Mail, AirDrop, etc.).

**Q: Why isn't the widget showing?**
A: After installing or updating GusHealth, open the app once and let it run for ~10 seconds (this triggers iOS to register the widget extension). Then long-press an empty area of your home screen, tap +, search "GusHealth".

**Q: Does GusHealth share my data with anyone?**
A: The only data transmitted off your device is (1) the optional iCloud sync to your own private iCloud container and (2) the meal/workout description you type when using AI Assist, which is sent directly from your device to the AI provider you selected, using YOUR API key for that provider. That is Google's Gemini API if you chose Google Gemini, or Anthropic's API if you chose Anthropic Claude. The two providers have different rules for how they may use that text. See the [privacy policy](privacy.html) for details.

## Privacy

The full privacy policy is at: [Privacy Policy](privacy.html).

## Acknowledgments

GusHealth was built by Gus Murad. Calculations use the Mifflin-St Jeor BMR formula, the 2024 ACSM Adult Compendium of Physical Activities for MET values, USDA FoodData Central for nutrition reference data, and the ISSN position-stand for protein recommendations. AI estimates are powered by Google Gemini or Anthropic Claude, depending on the provider you choose.
