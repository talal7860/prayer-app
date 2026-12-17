# Store listing (search optimization)

Applied 18 Dec 2026: Google Play's listing (sent for Google's review) and the App Store's
promotional text. The App Store name, subtitle, keywords and description are on version **1.3.1**
in App Store Connect and go live when that version is approved.

Targets: **"adhan times"**, **"adhan app"**, **"prayer times"**. Also the spellings people use
for the same thing: athan, azan, adan, ezan, salah, salat, namaz.

## Where it stands (18 Dec 2026)

| Search | CA | US | GB | AE | PK |
|---|---|---|---|---|---|
| adhan times | 3 | 5 | 4 | 7 | 41 |
| adhan app | not in top 200 | – | – | – | – |
| prayer times | not in top 200 | – | – | – | – |

(iTunes Search API, close to but not exactly the App Store's order.) Live on 175 storefronts,
**0 ratings**, one localization (en-CA).

What's holding it back:

1. **The App Store indexes only the name, subtitle and keyword field**, not the description.
   The subtitle spends 2 of its words on "Live Countdown", which nobody searches for, and
   "prayer" sits in both the subtitle and the keywords (a word counts once; the repeat is wasted).
2. **"Athan"**, the spelling the top apps for "adhan app" use (Athan, Athan Pro, Muslim Pro:
   Quran & Athan), is nowhere in the listing. Neither are adan, ezan, azaan.
3. **Google Play's title is just "Adhan Times"**. Play does index the title, short description
   and full description, so "prayer times" has to be in them, in plain sentences.
4. **No ratings and no review prompt.** For a head term like "prayer times" against Muslim Pro and
   Pillars, ratings and downloads decide the rank more than any wording. Metadata gets it into the
   results; ratings move it up.
5. The descriptions are out of date: "openly licensed adhan recordings" isn't true any more
   (Madinah/Al-Aqsa, the owner's Fajr recording), "heads-up reminder" is now "ends soon", and
   the Fajr adhan, Sunrise, iCloud backup and Arabic/Urdu aren't mentioned.

## App Store (needs a new version submission to change, except promotional text)

| Field | Before | Now (1.3.1) |
|---|---|---|
| Name (30) | Adhan Times | **Adhan Times: Prayer & Qibla** (27) |
| Subtitle (30) | Prayer Times & Live Countdown | **Salah Times, Athan & Azan** (25) |
| Keywords (100) | salah,namaz,azan,prayer,muslim,islamic,salat,qibla,fajr,maghrib,isha,hijri,ramadan,masjid,mosque | **namaz,muslim,islamic,salat,fajr,isha,maghrib,hijri,ramadan,mosque,masjid,adan,ezan,azaan,kaaba,dhuhr** (100) |

Name + subtitle + keywords then hold: adhan, times, prayer, qibla, salah, athan, azan, plus the
keyword list, so all of these match: adhan times, adhan app, prayer times, athan, azan times,
salah times, namaz times, qibla, prayer time widget-free variants, fajr/isha time, ramadan…
The phone's home-screen name stays "Adhan Times" (that's `CFBundleDisplayName`, separate).

Also worth doing in App Store Connect:

- **Add an Arabic (ar-SA) localization**: the app already speaks Arabic, and Arabic searches
  (أوقات الصلاة، أذان، القبلة) are a separate pool in the Gulf storefronts. Name
  «أوقات الأذان: الصلاة والقبلة», subtitle «مواقيت الصلاة والأذان», keywords
  `صلاة,اذان,قبلة,مسلم,اسلامي,فجر,عصر,مغرب,عشاء,رمضان,هجري,مسجد,اوقات`. Urdu too, if App Store
  Connect offers it.
- **Add en-US and en-GB** with the same English text: the US and UK storefronts then get
  English text of their own instead of falling back to en-CA.

Promotional text (can change any time, not indexed):

> Accurate prayer times for where you are, with the adhan at every salah, a Qibla compass and a
> live countdown. On iPhone, iPad and Apple Watch.

## Google Play (changes any time, reviewed by Google)

- **Title (30):** Adhan Times: Prayer & Qibla
- **Short description (80):** Prayer times, adhan & azan alerts, Qibla compass and a live salah countdown

**Full description** (also the App Store description, with the Android-only bits swapped):

```
Adhan Times gives you accurate prayer times for wherever you are, plays the adhan at every salah, and shows how long until the next prayer, in a calm design that follows the sky from Fajr to Isha.

PRAYER TIMES AND A LIVE COUNTDOWN
• Today's Fajr, Sunrise, Dhuhr, Asr, Maghrib and Isha times, with the time left until the next prayer
• Hijri date alongside the Gregorian date, and Jumu'ah on Fridays
• A week of prayer times, and a monthly timetable to share as a PDF

ADHAN AND AZAN NOTIFICATIONS
• The adhan (athan / azan) at each prayer time: Makkah, Madinah or Al-Aqsa, or the phone's own sound
• A Fajr adhan with "as-salatu khayrun min an-nawm"
• A reminder 20 minutes before each prayer's time ends
• Turn the reminder on or off for each prayer, Sunrise included
• Notifications keep coming even if you don't open the app for days

QIBLA COMPASS
• Find the Qibla direction to the Kaaba in Makkah from wherever you are

ACCURATE, WHEREVER YOU ARE
• Salah times calculated for your location, or any city you search
• Calculation methods: Muslim World League, ISNA, Egypt, Umm al-Qura (Makkah), Karachi, Tehran and Jafari
• Hanafi or Standard (Shafi'i) Asr, and rules for high latitudes
• Adjust each prayer time by a few minutes to match your masjid
• Location is only used while you use the app, never in the background. No account, no ads.

WIDGETS
• Home screen widgets with a live countdown to the next namaz
[iOS] • Lock Screen widgets, a Live Activity before each prayer, an Apple Watch app and complications
[iOS] • Your settings are backed up to iCloud and come back after a reinstall

IN YOUR LANGUAGE
• English, Arabic and Urdu
• Light and dark mode, large text and screen reader support
[iOS] • iPhone, iPad and foldables
[Android] • Phones, tablets and foldables
```

## Not metadata, but the biggest lever for "prayer times"

Ask for a rating at a good moment (`expo-store-review`, e.g. after the 3rd adhan notification is
opened, or a week of use). Both stores limit how often the prompt shows, so it can't nag.
