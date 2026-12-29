<p align="center">
  <img src="images/feature-graphic-1024x500.jpg" alt="Poche Parole — free Italian reader for Android" width="100%">
</p>

<h1 align="center">Poche Parole</h1>

<p align="center">
  <strong>Read real Italian. Understand every line.</strong><br>
  A free Italian reader for Android with ad-free reading: English under every word,
  tap any word for meaning and grammar, your own PDF/EPUB books,
  Italian news by category, spaced repetition and a word-of-the-day widget.
</p>

<p align="center">
  <a href="https://serdalkkablan.github.io/poche-parole-landing/?utm_campaign=github&utm_source=showcase"><strong>Visit the landing page</strong></a>
  ·
  <a href="https://serdalkkablan.github.io/portfolio/?utm_campaign=github&utm_source=showcase">Portfolio</a>
  ·
  <a href="https://www.linkedin.com/in/serdal-kablan-68b463183">LinkedIn</a>
</p>

<p align="center">
  <img alt="Platform: Android" src="https://img.shields.io/badge/platform-Android-3faf4e">
  <img alt="Price: free to read" src="https://img.shields.io/badge/price-free%20to%20read-ffc93c">
  <img alt="No account, light ads" src="https://img.shields.io/badge/no%20account-light%20ads-24106b">
  <img alt="Status: closed testing" src="https://img.shields.io/badge/status-closed%20testing-ff5fa2">
</p>

> **This is a showcase repository.** It shows what Poche Parole is and how
> it is built at a high level. The application source code lives in a
> private repository and is not published here.

## Why I built it

I am learning Italian to live and work in Italy. Textbook dialogues were
not enough, and real texts stopped me every third word. Poche Parole
removes the stopping: the help is already on the page, exactly where you
need it. *Poche parole* means "a few words", and that is how it teaches:
a few words at a time, every day, in real texts.

## Screenshots

| English under every word | Tap a word: meaning + grammar | Today's Italian news |
|---|---|---|
| <img src="images/screenshot-1-reader.jpg" alt="Reading Italian with English under every word" width="260"> | <img src="images/screenshot-2-tap-grammar.jpg" alt="Tap any word for meaning and grammar" width="260"> | <img src="images/screenshot-3-news.jpg" alt="Italian news by category with English under the words" width="260"> |

| Your own PDF & EPUB books | Review before you forget | Word of the day widget |
|---|---|---|
| <img src="images/screenshot-4-library.jpg" alt="Import your own PDF and EPUB books" width="260"> | <img src="images/screenshot-5-review.jpg" alt="Spaced repetition review cards" width="260"> | <img src="images/screenshot-6-widget.jpg" alt="Word of the day home screen widget with Parro" width="260"> |

| Read the full news text | Translate from home |
|---|---|
| <img src="images/screenshot-7-read-now.jpg" alt="Read the full news text" width="260"> | <img src="images/screenshot-8-home.jpg" alt="Translate from home" width="260"> |

## Features

- **Interlinear reading** — English under every Italian word, word by word
  or sentence by sentence.
- **Tap any word** — meaning and grammar in the sentence you are reading:
  what form it is, why it ends that way, how the verb is built.
- **Your own library** — import PDF and EPUB books and read them with the
  same help on every line.
- **Italian news by category** — Italia, Europa, Mondo, Finanza, Scienza, Salute, Ambiente, Cultura and Sport. English under the headline
  words, a short explanation, and Read now opens the full text in the
  same reader as your books. The source is shown in the reader.
- **Stories, grammar and verbs** — graded stories, grammar in context
  and verb forms explained while you read.
- **Words that stick** — save words and sentences while you read;
  spaced-repetition review brings them back before you forget them.
- **A streak that forgives** — daily streak with freeze and repair.
  A day counts as studied only after real activity: translations, a
  finished story or news item, or the daily goal. Opening the app is
  not studying.
- **Widgets** — a square Parro widget and a long word-of-the-day widget
  for the home screen.
- **Listen** — your phone's Italian text-to-speech voice reads
  sentences aloud, with speed control.
- **Parro** — a personalised parrot mascot with costume stickers and
  a different line for every moment, motivational, never judging.

## Free to read, private by design

- No subscription or Pro plan. First 7 days ad-free, reading always ad-free, then at most one interstitial ad a day or up to two banners a day at a natural end point, never both formats on the same day. Optional one-time Remove ads purchase.
- No account. Your books, saved words and progress stay on your device.
- Lookups are honest about what leaves the phone: a tapped word or a
  translated sentence is sent to dictionary/translation services, news
  is fetched from the app's news server. Listening uses your phone's
  Italian text-to-speech voice. Details in the
  [privacy policy](https://serdalkkablan.github.io/poche-parole-landing/privacy.html).

## How it is built

```mermaid
flowchart LR
    subgraph Phone["Android phone — local-first"]
        UI["Reader UI<br/>interlinear text, tap sheets"]
        Store["On-device storage<br/>books, saved words, progress, streak"]
        SRS["Spaced repetition<br/>+ daily goal rules"]
        Widgets["Home screen widgets<br/>Parro + word of the day"]
        Voice["Phone Italian TTS"]
    end
    subgraph Services["Lookups only, no account"]
        Dict["Dictionary / translation<br/>tapped word or sentence"]
        News["News server<br/>Italian news by category"]
    end
    UI --> Store
    UI --> SRS
    SRS --> Widgets
    UI --> Voice
    UI -. "tapped word" .-> Dict
    UI -. "fetch news" .-> News
```

| Area | Choice |
|---|---|
| App | Capacitor + TypeScript + React, one codebase for Android |
| Reading | Custom interlinear renderer, PDF/EPUB import |
| Learning | Spaced repetition, streak freeze/repair, activity-based check-in |
| Widgets | Native Android RemoteViews widgets, dark theme |
| Animation | Lottie micro-animations around the mascot |
| Release | Signed builds via GitHub Actions, Google Play closed testing |
| Web | GitHub Pages landing with keyword pages and SEO |

## Status

Poche Parole is in closed testing on the way to Google Play. Testers get
builds first and help shape the app.

<!-- Launch day: replace the tester call to action below with the Google Play link, and update the status badge above from closed testing to the Play release. -->

**Want to test it?** Visit the
[landing page](https://serdalkkablan.github.io/poche-parole-landing/?utm_campaign=github&utm_source=showcase)
and tap "Become a tester", or write to
[pocheparole.communication@gmail.com](mailto:pocheparole.communication@gmail.com?subject=Poche%20Parole%20tester).

## About the builder

Built by **Serdal Kablan**, Digital Marketing & Guest Experience
Professional based in Capri, Italy, learning Italian toward CELI B1
while building the tool he wished existed.

- Portfolio: https://serdalkkablan.github.io/portfolio/?utm_campaign=github&utm_source=showcase
- Landing page: https://serdalkkablan.github.io/poche-parole-landing/?utm_campaign=github&utm_source=showcase
- LinkedIn: https://www.linkedin.com/in/serdal-kablan-68b463183

## Rights

© 2026 Serdal Kablan. All rights reserved.

This repository is a public showcase only. The Poche Parole application,
its source code, mascot artwork, name and screenshots are not licensed
for reuse, copying or redistribution. No part of this repository may be
used to build a derivative product without written permission.
