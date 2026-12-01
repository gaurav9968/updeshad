<div align="center">

<img src="screenshots/banner.jpg" alt="Updeshad: That 2 AM question? Ask your birth chart." width="100%">

# Updeshad

**A Vedic astrology app, website and Alexa skill that answer questions from a person's own birth chart**

[![App](https://img.shields.io/badge/app-Flutter-02569B?logo=flutter&logoColor=white)](#tech-stack)
[![Web](https://img.shields.io/badge/web-Next.js%2016-000000?logo=nextdotjs&logoColor=white)](#tech-stack)
[![Database](https://img.shields.io/badge/database-MySQL-4479A1?logo=mysql&logoColor=white)](#tech-stack)
[![Payments](https://img.shields.io/badge/payments-Razorpay-0C2451?logo=razorpay&logoColor=white)](#tech-stack)
[![License](https://img.shields.io/badge/license-proprietary-lightgrey)](LICENSE)

[Website](https://updeshad.com) · [Google Play](https://play.google.com/store/apps/details?id=com.slackroid.updeshad) · [Alexa skill](https://www.amazon.in/dp/B0HR5T5D4N) · [Architecture](ARCHITECTURE.md)

</div>

> **About this repository:** Updeshad is a private, commercial project and its source code is proprietary.
> This is a portfolio showcase with a product overview, architecture notes and screenshots.
> **It contains no source code and is not open source.**

---

## The problem

Many horoscopes give the same reading to everyone with the same zodiac sign. A full birth chart is more personal, but its planets, houses and time periods are hard to understand without help.

## The solution

Updeshad calculates a person's birth chart and explains it in everyday language. People can ask their own questions, check the day or year ahead, and compare two charts. Answers are available in English, Hindi and Hinglish.

## Features

| Area | Features |
|---|---|
| Ask Guru Ji | AI chat based on the person's birth chart, with follow-up questions and saved history |
| Voice calls (beta) | Spoken conversations that use the same birth chart |
| Today | Scores for the day and for areas such as health, love, money and career |
| Timeline | Month, year, life and 100-year views |
| Birth chart | Planets, houses, divisional charts and life periods, in North and South Indian styles |
| Your World | An interactive planet made from the person's chart |
| Compatibility | 36-point matching between two charts, with each part explained |
| Timing | Good and difficult times of day, based on location |
| Festivals | A calendar covering many faiths, with reminders |
| Read and Listen | The Bhagavad Gita, Quran, Bible, Nitnem and Dhammapada, plus devotional recordings |
| Android widgets | Five home-screen widgets for the day, week, timing, luck and festivals |
| Alexa | Questions, festival dates, the daily almanac and reminders by voice |
| Admin panel | Users, plans, payments, support, campaigns, notifications and blog posts |

Some features need a paid plan. Palm reading is also being tested with a small group of approved users. It analyses the hand in the browser, without uploading the photo.

## Screenshots

### Ask, today and timeline

<table>
<tr>
<td><img src="screenshots/chat.jpg" alt="Chat answering a career question from a birth chart" width="270"></td>
<td><img src="screenshots/today.jpg" alt="Today screen with a daily score and four life areas" width="270"></td>
<td><img src="screenshots/timeline.jpg" alt="Timeline screen with the year ahead" width="270"></td>
</tr>
</table>

### Your World, birth chart and reading

<table>
<tr>
<td><img src="screenshots/your-world.jpg" alt="A ringed planet made from the birth chart" width="270"></td>
<td><img src="screenshots/birth-chart.jpg" alt="Birth chart details" width="270"></td>
<td><img src="screenshots/read.jpg" alt="Library of holy books from different faiths" width="270"></td>
</tr>
</table>

These are Google Play promotional images made with Android app screens from November 2026. **The name, birth details and readings belong to a demo profile.** No customer data was used.

## Architecture

```mermaid
flowchart LR
  A[Flutter app] --> API
  W[Website<br/>Next.js] --> API
  AL[Alexa skill] --> API
  AD[Admin panel<br/>Next.js] --> API
  API[Updeshad API<br/>Next.js] --> CE[Astrology engine]
  API --> DB[(MySQL)]
  API --> AI[AI providers<br/>with backups]
  API <--> RZ[Razorpay]
  API --> FCM[Firebase<br/>notifications]
```

Read more in **[ARCHITECTURE.md](ARCHITECTURE.md)**.

## Engineering highlights

- **Code calculates the chart, not AI.** The astrology engine combines astronomical positions with traditional Vedic rules. It doesn't need a paid astrology API.
- **Daily scores are repeatable.** They come from fixed rules, so the same inputs give the same scores.
- **AI answers use the chart.** The server adds the calculated chart and current timing before it asks the AI to reply.
- **Chat has backup providers.** If an AI provider is unavailable, the server can try another one.
- **Duplicate payment updates are handled.** Checkout and Razorpay can both confirm the same one-time payment. A database check makes sure it is applied only once.
- **Alexa requests are verified.** The server checks Amazon's certificate and request signature.
- **One app can support different brands.** Brand names, colours and app IDs are kept in separate settings.

## Tech stack

| Layer | Technologies |
|---|---|
| Mobile app | Flutter, Dart |
| Android widgets | Kotlin |
| Website and API | Next.js 16, React 19, TypeScript, Tailwind CSS |
| 3D and motion | Three.js, React Three Fiber, Motion |
| Admin panel | Next.js 15, React 19, TypeScript |
| Database | MySQL |
| Astronomy | astronomy-engine, with custom Vedic astrology calculations |
| AI and voice | Multiple AI providers, OpenAI Realtime, WebRTC |
| Palm reading preview | MediaPipe, with custom line detection |
| Payments | Razorpay |
| Notifications | Firebase Cloud Messaging |
| Voice assistant | Alexa Skills Kit |

## About

Built by **Gaurav Bansal**, founder of [Slackroid](https://slackroid.com), Delhi, India.

[Portfolio](https://gauravbansal.slackroid.com/) · [GitHub](https://github.com/gaurav9968)

Related projects: [Slackway](https://github.com/gaurav9968/slackway) · [Slackroid Web](https://github.com/gaurav9968/slackroid-web) · [Slackroid Tools](https://github.com/gaurav9968/slackroid-tools) · [NumStock](https://github.com/gaurav9968/numstock) · [SlackPass](https://github.com/gaurav9968/slackpass) · [Slackroid Marketplace](https://github.com/gaurav9968/slackroid-marketplace)

## License

© 2026 Gaurav Bansal / Slackroid. **All rights reserved.** Published for portfolio and evaluation purposes only. See [LICENSE](LICENSE).

Updeshad offers guidance for reflection. AI answers can be wrong, and astrology is not a substitute for medical, legal or financial advice.

Updeshad is an independent product. It is not affiliated with or endorsed by the third-party services named here. Third-party names and logos belong to their owners.
