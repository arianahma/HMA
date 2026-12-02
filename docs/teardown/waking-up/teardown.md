# Waking Up App — Competitive Teardown Dossier
*Analyst: Reverse Engineering & Competitive Intelligence Engineer, MetaTec*
*Date: 2026-11-20*
*Source: Waking Up v3.29.0 (versionCode 1421), APKPure XAPK, package org.wakingup.android*
*Method: lawful binary analysis — apktool decode, layout/nav/strings inspection, manifest analysis. No assets copied for use, no DRM bypassed.*

---

## 1. Tech Stack

| Layer | Implementation | Evidence |
|---|---|---|
| Language | Kotlin | META-INF kotlinx_coroutines_*.version; Kotlin builtins in decompiled layout |
| UI framework | **Hybrid: Jetpack Compose + legacy View system** | META-INF androidx.compose.material3_material3.version, androidx.compose.foundation_*.version, ViewBinding present |
| Navigation | **Jetpack Navigation Component** | 72 nav_graph XML files; NavHostFragment in activity_main.xml |
| Architecture | MVVM + Clean (presentation layer package separation visible) | Package split: `org.wakingup.android.main.*` (Android layer) vs `org.wakingup.presentation.features.*` (presentation layer) |
| Concurrency | Kotlin Coroutines + RxJava 2 | kotlinx_coroutines_rx2.version, rxjava2 DataStore |
| Reactive state | LiveData + RxJava2 | androidx.compose.runtime_runtime-rxjava2.version, runtime-livedata.version |
| Local storage | DataStore (Preferences + Proto) | androidx.datastore_datastore-preferences.version, datastore.version |
| Fonts | **Inter** (system font throughout) | res/font/: inter_regular.otf, inter_medium.otf, inter_semi_bold.otf, inter_bold.otf, inter_italic.otf; also Roboto Flex (medium + regular) for some elements |
| Secondary font | Roboto Flex | res/font/roboto_flex_medium.ttf, roboto_flex_regular.ttf |
| Analytics / attribution | **Braze** (push + in-app messaging + content cards) + **AppsFlyer** (install attribution) + **Firebase Analytics** + **Firebase Crashlytics** | braze_key: 99aa53bd-4621-4753-b1b3-db52a802af39; sdk.iad-06.braze.com endpoint; AppsFlyer internal assets in assets/com/appsflyer/; firebase-analytics.properties, crashlytics mapping file |
| In-app onboarding / flows | **Appcues** | appcues custom scheme in manifest; appcues-4bd73543-41ff-44ce-bb87-16448a99e476; extensive Appcues debugger strings |
| Notifications | Firebase Cloud Messaging (via Braze) + exact alarms + WorkManager | SCHEDULE_EXACT_ALARM permission; RECEIVE_BOOT_COMPLETED; FCM sender ID 369064564602; Braze push story layouts |
| Subscriptions | **Google Play Billing** (native — no RevenueCat observed) | com.android.vending.BILLING; play-services billing ktx properties; Play Store subscription URL in strings |
| Health integration | Google Health Connect + Google Fit | android.permission.health.WRITE_EXERCISE, WRITE_MINDFULNESS; health_connect_package: com.google.android.apps.healthdata; Google Fit OAuth string |
| Calendar integration | Native Android Calendar | READ_CALENDAR + WRITE_CALENDAR permissions |
| Biometrics | Fingerprint/Biometric (app lock) | USE_BIOMETRIC, USE_FINGERPRINT permissions |
| Cast | Google Cast (Chromecast playback) | play-services-cast-framework.properties; cast_mini_controller; Cast permission |
| Car | Android Auto | androidx.car.app_app.version |
| Widget | Glance (Jetpack Glance widgets) | Glance imports in styles; agenda/quote widget layouts |
| Deeplinks | Custom scheme `wakingup://` + verified HTTPS App Links | 60+ deeplink routes in auth_nav_graph; domains: app.wakingup.com, dynamic.wakingup.com, player.wakingup.com, share.wakingup.com |
| In-app messaging | Braze HTML in-app messages | braze-html-bridge.js in assets; braze-html-in-app-message-bridge.js |
| Background audio | ForegroundService (MediaPlayback) | FOREGROUND_SERVICE_MEDIA_PLAYBACK; default_notification_channel_name: "Now playing" |
| Obfuscation | R8 full-mode (ProGuard) | Smali classes under single-letter package names (a, b, tc0, uz, yv…) |

---

## 2. Onboarding Flow

**Entry point:** `AuthenticationFragment` → carousel → `CreateAccountFragment`

### Step-by-step (inferred from nav graphs + strings)

**Screen 1: Intro carousel (pre-auth)**
The auth flow begins with `onboardingCarouselContainerFragment` (paging enabled by default: `isPagingEnabled=true`). This is an A/B-tested slide sequence. The variant structure is:

Slides 1–3: experience-level qualification
- "You're just getting started." — We'll walk you step-by-step…
- "You have some experience." — Advanced concepts and practices…
- "You have significant experience." — Even those who've meditated for decades…

Slides 4–7: desire/outcome framing (goal-oriented)
- "Better understand your mind." — profound understanding…
- "Release negative thoughts and emotions." — tools to work with challenging experiences…
- "Discover a deeper sense of freedom." — learn how to gain distance from your habitual tendencies…
- "Live a more fulfilling, meaningful life." — Waking Up doesn't stop at meditation…

The carousel variant code (`_a_1` through `_a_7`) indicates this is a named experiment. The slide headlines match Sam Harris's rhetorical style — philosophical, not coaching-cliché.

**Screen 2: Auth screen**
Email entry + Google Sign-In. Email is the primary path ("Continue with Email"). No Apple Sign-In on Android (expected). Email magic link or confirmation code flow follows (`ConfirmationCodeFragment`).

**Screen 3: Create account**
Minimal (`CreateAccountFragment` is a single-fragment nav graph with no arguments). Name collection and account creation.

**Screen 4: Post-login onboarding**
`HomeOnboardingFragment` (org.wakingup.presentation.features.postLoginOnboarding.homeOnboarding) fires after first login. This is distinct from the pre-auth carousel — it orients new users inside the app.

**What they never ask:**
- No goal-setting questions.
- No daily schedule/availability questions.
- No notification permission asked during onboarding carousel (asked later, lazily).
- No questionnaire. The experience-level framing in the carousel is a one-way message, not a form field.

**Key pattern:** Waking Up front-loads substance (the carousel teaches, not interrogates) and defers friction to after the user is invested. The paywall (`BecomeSubscriberFragment`) is a dialog triggered from within the main experience, not a gate at sign-up.

---

## 3. Today / Home Screen IA

**Root:** `HomeFragment` (org.wakingup.android.main.home.main)

### Primary sections (inferred from strings + nav actions + bento box naming)

The home screen is composed of modular "bento box" sections. String keys reveal the section taxonomy:

| Section name | String key | Purpose |
|---|---|---|
| Intro Course header | `content_description_introductory_course_header` | 28-day course progress bar + current day action |
| Daily Meditation | `bento_box_moment_title` / `home_reflection_daily_meditation` | Today's guided practice |
| Daily Wisdom | `bento_box_reflection_title` | Audio or text reflection from a teacher |
| Moment | `bento_box_moment_title` / `daily_moment` | Short mindfulness nudge |
| Quote | `bento_box_quote_title` | Attributed philosophical quote |
| Sleep | `bento_box_sleep_title` | Sleep talk or sleep timer entry |
| Timer | `bento_box_timer_title` | Direct timer/self-timer entry |
| My List | `pinned_series_title` — "My List" | Up to 3 pinned series (pill count: `%d of 3`) |
| In Progress | `in_progress` | Partially-listened content |
| Up Next | `UpNextLanderFragment` / `nested_navigation_upnext_details_nav_graph` | Continuation surface |
| Recommended Series | `recommended_series_title` / `recommended_series_description` | Curated packs |

**Home customisation:** `TodaysSettingsFragment` (accessible via settings gear on home). Users can configure which bento sections appear. The `today_settings_nav_graph.xml` is reachable from both home and profile tabs.

**Greeting pattern:** No explicit greeting string found in strings.xml (not "Good morning, Architect" style). Home directly presents content. Waking Up prioritises content-first over greeting-first. The app widget does include the label "Daily Agenda" for the homescreen widget but the in-app home screen appears to skip pleasantries.

**Tab bar structure (4 tabs + hamburger):**
1. Home (`ic_house` / `ic_house_filled`)
2. Explore (`ic_explore` / `ic_explore_filled`)
3. My Library (`ic_my_library` / `ic_my_library_filled`)
4. Profile (avatar head icon — `ic_head_white`)
5. Side menu hamburger (`ic_hamburger`) — contains settings, notifications, account, support

**Introductory Course card:** The 28-session course is pinned at the top of Home. The day indicator `Day %1$d of %2$d` is a simple text overlay. No animated ring, no gamified badge — just a progress position statement.

---

## 4. Course / Lesson Player

**Fragment:** `PlayerFragment` (org.wakingup.presentation.features.player.core)
**Entry point:** `PackContainerFragment` → session selection → `PlayerFragment` (slide up animation)

### Player structure

The player rises as a full-screen sheet from the tab bar (`slide_up` / `slide_down` dismiss). Arguments passed to `PackContainerFragment`: `packId`, `masterPackId`, `courseId`, `source` (analytics). The `masterPackId` suggests multi-level pack organisation (a series can contain sub-packs).

### Player controls visible from icon inventory:
- `ic_player_play` / `ic_player_pause`
- `ic_player_forward` / `ic_player_rewind` (skip forward/back in session)
- `ic_player_next` / `ic_player_previous` (between sessions in a series)
- `ic_audio_on` / `ic_audio_off` (probably for background sound or voice toggle)
- `ic_bookmark` / `ic_bookmark_filled` (save session to My Library)
- `ic_share` (share session)
- `ic_skip_session` (skip to next session in series without playing)
- `ic_sliders` (player settings — customise meditation)

### Player settings (bottom sheet)
`MeditationSettingsFragment` is a bottom sheet with:
- **Background sounds** (`BackgroundAudioSettingsFragment`): Brown noise, forest, ocean, rain, music — all as .ogg asset files in assets/. Volume mix slider present ("@%d%% Volume Mix").
- **Starting bell** (`StartingBellSettingsFragment`): optional bell before session
- **Ending bell** (`EndingBellSettingsFragment`): optional concluding bell
- **Interval bell** (`IntervalBellSettingsFragment`): recurring bell every 2/5/10/15 minutes
- **Countdown** (`CountdownSettingsFragment`): pre-session countdown
- **Add time** (`AddTimeSettingsFragment`): add silence to end of session
- **Interlude** (`InterludeSettingsFragment`): auto-play next session, with optional timed countdown between
- **Sleep timer** (`SleepTimerSettingsFragment`): fade out and stop at set time

Sound assets present: `background-sound-brown-noise.ogg`, `background-sound-forest.ogg`, `background-sound-music.ogg`, `background-sound-ocean.ogg`, `background-sound-rain.ogg`, `bell_extended.ogg`, `bell_triplet.ogg`, `bowl_1.m4a`, `bowl_2.m4a`, `bowl_3.m4a`, `interval_chime.mp4`, `room_tone_30s.m4a`, `room_tone_60s.m4a`.

### Discover → Reflect flow
No explicit "Discover / Reflect / Act" labelling in the strings. Waking Up does not use the multi-step daily lesson model that HMA is planning. Each session is a single continuous audio track. The post-session experience is not explicitly surfaced in the layout/nav evidence (no "reflection prompt" fragment visible). Reflections appear to come from the "Daily Wisdom" section — a separate content type, not an attached post-session activity.

**Course content types identified from strings/nav:**
- `Practice` (guided meditation)
- `Theory` (talks, lessons)
- `Life` (content about life topics)
- `Conversations` (dialogues — `ConversationDetailsFragment`)
- `Sleep Talks` (SleepTalksSettingsFragment; teacher selection)
- `Daily Wisdom` (teacher-curated audio reflections)
- `Moment` (short push-delivered audio)
- `Quote` (text philosophical quote)
- `Timer` (silent self-guided timer — `TimerPlayerFragment`)

The Intro Course is a named `Program` entity with `ProgramLanderFragment` as its entry point. Programs have parts (`partId`) and use a day-counter UI (`program_lander_day_indicator: "Day %1$d of %2$d"`). Users can reset/restart programs (`ResetContentConfirmationDialog`).

---

## 5. Tracking Mechanics

**Root:** `ProfileFragment` (org.wakingup.presentation.features.profile)
**Two tabs:** History | Trends

### History tab
Raw listening log. Shows every session played in reverse-chronological order. `PlaybackHistoryFragment` is a dedicated full-screen view. Empty state: "Listen to any session to see it in your history."

### Trends tab
Two sub-sections:

**Weekly calendar view:**
- Shows this week / last week listening activity
- Day-by-day visualization (not a heatmap — insufficient evidence to confirm exact widget, but calendar_week strings confirm week navigation)
- Empty state for data-unavailable periods: "Activity from that period is still included in your totals."

**Totals:**
- Cumulative lifetime activity by content type (Practice / Theory / Life / Conversations)
- `profile_chart_totals_subtitle`: "Your cumulative activity."
- Empty state: "Nothing to count yet. That changes with one session."
- `profile_chart_totals_title`: "Totals"

**Trends customisation:**
Users can customise what appears: Sections (Practice/Theory/Life/Conversations), Teachers, Week view, Totals. All are toggleable.

**Key anti-gamification copy:**
`profile_trends_footer`: "These numbers don't reflect the quality of your practice. Review with curiosity, not judgment."
`profile_trends_empty_title`: "You Can't Measure Mindfulness"

**What they deliberately omit:**
- No streak counter (no string referencing "streak" or "days in a row")
- No completion percentage/percentage rings
- No badges or achievements
- No "you're X% done with the course" framing on the home screen (only the neutral day indicator)
- No daily goal ("meditate for 10 minutes today") gamification

**Member since date:** `profile_member_since: "Member since %1$d/%2$d"` — a simple membership date, not a "day X of your journey" counter.

---

## 6. Notification Strategy

### Channels
1. **Meditation Reminders** — time-based, recurring. Set via `ReminderFragment` and `ReminderDaysFragment`. Single configurable time + repeat days. String: "Make your practice a habit. It helps to meditate at the same time each day."
2. **Moment** — push-delivered short audio reflections. `MomentSettingsFragment`: user sets a time window ("Set a time window for when you'd like to receive your notification."). Also available as email ("Moment via Email").
3. **Daily Wisdom** — could arrive via push or is surfaced on home screen; downloadable offline.
4. **Email notifications** — separate `EmailPreferencesFragment` with granular toggles: Introductory Course Summaries, My List Reminders, Collaborations, Community, Shop.
5. **Do Not Disturb** — `DoNotDisturbFragment` — DND while practicing (stops incoming notifications during active session).

### Reminder opt-in timing
`MeditationReminderSheetDialog` — an experiment (noted by the `experiment` package path) — surfaces as a bottom sheet proactively after some trigger (not at first launch). The string says "Make your practice a habit. It helps to meditate at the same time each day." with a frequency and time picker. A skip option is available (`isSkipReminderButtonVisible` argument).

### Push notification copy tone
From the email notification description strings:
- "Recaps of all 28 guided meditations." (Introductory Course Summaries)
- "Completion and reminder emails related to content in My List on Home." (My List Reminders)
- "Explorations with notable members of the Waking Up community." (Collaborations)
- "Short audio reflections to help you stay present in your daily life." (Moments description)

Tone: informational, calm, benefit-led. No urgency language, no streak-threat, no FOMO.

### Deep link targets from push notifications
Push notifications use the `wakingup://dynamic.wakingup.com/openview/playNextMeditation` and similar deeplinks — they land users directly on the next session, not on a generic home screen. This is high-precision engagement.

---

## 7. Typography System

**Primary font family: Inter** (all weights loaded)
- Regular (`inter_regular.otf`)
- Medium (`inter_medium.otf`)
- Semi-Bold (`inter_semi_bold.otf`)
- Bold (`inter_bold.otf`)
- Italic (`inter_italic.otf`)

**Secondary font family: Roboto Flex** (variable font)
- Medium weight (`roboto_flex_medium.ttf`)
- Regular weight (`roboto_flex_regular.ttf`)

**Type scale (from dimens.xml):**

| Token | Size | Role |
|---|---|---|
| `font_body_small_xx` | 10dp | Tab bar labels |
| `font_body_small_x` | 12dp | Widget category labels (blue brand text) |
| `font_body_medium` | 14dp | Body copy |
| `font_body_large` | 16dp | Body large / list items |
| `font_heading` | 16dp | Section headings |
| `font_heading_x` | 17dp | Prominent headings |
| `font_display_small` | 20dp | Display/titles |

**Font styles in use:**
- Widget text: Inter Semi-Bold at body_large, letterSpacing 0.02
- Widget category labels: Inter Regular at body_small_x, blue brand color
- Tab bar: Inter at body_small_xx
- Navigation: Inter throughout

**No serif or display type.** Inter is used exclusively. This is a deliberate minimalist, editorial choice — legibility over character. The app's visual gravity comes from content (teacher photography, session artwork) not typography.

---

## 8. Colour / Environment System

**Light mode (primary):**

| Token | Value | Role |
|---|---|---|
| `color_core_aurora` | `#F4F4F4` | Background (light grey, not pure white) |
| `color_core_neutral_abyss` | `#0E1529` | Dark text / icon default |
| `color_core_blue_500` | `#2565F5` | Primary accent (interactive, links, brand) |
| `color_text_default_default` | `#0E1529` | Main text |
| `color_text_default_subtle` | `#536278` | Secondary/muted text |
| `color_text_default_brand` | `#175CD3` | Brand text links |
| `color_border_card` | `#0D0E1529` (5% opacity) | Card borders |
| `color_border_divider` | `#260E1529` (15% opacity) | Dividers |
| `color_badge_dot` | `#2565F5` | Badge/unread indicators |

**Dark mode / night theme:**
The app uses `MaterialComponents.DayNight.NoActionBar` — Android system-level dark mode toggle. Night-specific drawables exist (`drawable-night/`) for color state lists. The app supports dark mode natively.

**No time-of-day environment switching.** Unlike HMA's planned dawn/day/dusk/night visual shifts, Waking Up does not change its visual environment based on time. The player goes dark (the `isDarkTheme: boolean` argument on many settings fragments) during active playback, but this is a single binary mode, not a spectrum.

**Player dark theme:** When the player is active, `isDarkTheme=true` is passed to all bottom-sheet settings. This suggests the player overlays a dark scrim or switches to a dark variant — matching the typical dark-screen-during-meditation pattern.

**Background gradients:**
- `background_gradient.xml` — general app gradient
- `become_subscriber_background_gradient.xml` — paywall-specific gradient
- `gradient_slate.xml` / `gradient_slate_rectangle.xml` — a slate-toned gradient used in certain surfaces

---

## 9. Paywall Architecture

**Fragment:** `BecomeSubscriberFragment` (org.waking.presentation.features.becomeSubscriber)
**Presentation:** Dialog (not a full-screen gate)
**Trigger argument:** `source: CheckoutSource` — analytics-tracked entry point

### Subscription model (from strings)
- **7-day free trial**: "Start your 7-day free trial." / "7 days free, then {annual price} ({monthly equiv}/month)"
- **Annual plan only** shown by default (`isYearlySubscription=true` default argument)
- **Trial timeline shown upfront**: Day 1 "Enjoy unlimited access", Day 5 "You'll get a reminder", Day 7 "You'll be charged on {date} unless you cancel"
- **Money-back guarantee** (restart path): "Your subscription is protected by our risk-free money-back guarantee."
- **Financial hardship policy**: "Waking Up is free for anyone who can't afford it. Just email support to receive access."
- CTA: "Try it free" (top) + "and subscribe" (bottom) — a stacked two-part button

**Paywall icons** (`ic_paywall_today.xml`, `ic_paywall_7days.xml`, `ic_paywall_14days.xml`) — visual timeline markers for the trial period.

**Guest Pass flow:** `GuestPassWelcomeFragment` — referral-based free trial. "Completely free for X days. No need to cancel. You will not be charged unless you complete subscription checkout." This is a friend-gifting trial mechanism.

**Open Access Trial:** `OpenAccessTrialDialog` — a second paywall path, source-tracked separately.

**No hard gate on onboarding.** The paywall is a dialog triggered contextually (locked content, subscribe button) rather than a mandatory step before accessing any content. First-time users can browse the app before hitting the paywall.

---

## 10. Key UX Patterns to Steal for HMA

**A. The bento box home screen model**
Waking Up's home is a modular feed of content blocks, each tappable into a different depth. The blocks are user-configurable (`TodaysSettingsFragment`). For HMA: a Today page that surfaces Today's Architecture (primary), plus Daily Wisdom card, plus Moment card, plus Journal prompt would mirror this exact pattern and be familiar to Waking Up users.

**B. Programme-within-library architecture**
The Intro Course is a named `Program` entity with its own lander (`ProgramLanderFragment`), day indicator, and reset capability — but it lives inside the same content ecosystem as standalone sessions. Users can step off the linear programme and return. For HMA: the 28-day ARCH™ curriculum should behave like a programme entity — trackable but not mandatory-linear, with the ability to replay or reset.

**C. Player-rises-as-sheet pattern**
The player (`PlayerFragment`) slides up from the tab bar and dismisses with slide-down. This keeps navigation context (what tab you were on) while giving the player full-screen focus. For HMA: a Discover lesson player should rise as a sheet over the Today screen, return to it on dismiss. No need for a separate tab.

**D. Anti-streak progress framing**
Waking Up's tracking is explicitly anti-gamification: "These numbers don't reflect the quality of your practice. Review with curiosity, not judgment." / "You Can't Measure Mindfulness." For HMA: the same philosophy applies to the Architect's journey. Progress should be visible (days completed, consistency over weeks) but framed as pattern-recognition, not achievement-chasing.

**E. Rich player customisation as retention tool**
The 9 bottom-sheet settings (background sounds, bells, countdown, interlude, sleep timer…) are not complexity — they are personalisation signals. Each setting a user touches deepens their investment in the app. For HMA: Discover lesson sound environment (nature sounds, music off/on, voice volume), plus the ability to set a reflection reminder, creates the same retention hook.

**F. Moment as a channel**
The "Moment" feature — a brief push-delivered audio reflection delivered at a user-chosen time window — is a distinct notification type with its own content. It is not a reminder to open the app; it delivers value directly in the notification. For HMA: the Afternoon Reset and Evening Return rituals could operate as audio "Moments" — delivered via push, playable without opening the main experience.

**G. Financial hardship access policy**
Waking Up explicitly states in the paywall: "Waking Up is free for anyone who can't afford it. Just email support to receive access." This is not charity — it is a trust signal to premium buyers that they are funding something with integrity. For HMA: even at high price points, an equivalent statement ("If your circumstances have changed, write to us") elevates Ariana's positioning.

**H. Guest Pass referral mechanic**
The gift-trial mechanism (`GuestPassWelcomeFragment`, `ShareGuestPassFragment`) drives word-of-mouth without discounting. Each subscriber can gift a full multi-day trial to a friend. For HMA: Ariana can gift programme access to a referral's colleague — no code needed, delivered as a personalised welcome.

---

## 11. Key UX Patterns to Deliberately Avoid

**A. The paged onboarding carousel interrogating goals**
Waking Up's carousel teaches and positions (slides 4–7 frame desired outcomes) rather than asking what the user wants. But the experience-level framing (slides 1–3) still risks feeling like a questionnaire to some users. For HMA: skip the goal-selection entirely in onboarding. An Architect already knows what they want. Lead with presence, not qualification.

**B. The tab bar navigation model**
Waking Up has 4 tabs (Home / Explore / My Library / Profile) plus a hamburger side menu. This is extensive content architecture — appropriate for a media library with hundreds of pieces. HMA has 28 days of structured curriculum plus a small wisdom/meditation library. A tab bar would create false equivalence with the volume of a streaming library. Use a simpler model: Today → Lesson → Reflect, with everything else reachable but secondary.

**C. The generic content card UI**
The `PackContainerFragment` / `PackDetails` UI (session duration, session count pill, teacher thumbnail, play button) is a streaming library card. It treats content as browsable inventory. For HMA, each day's content is a unique moment in the Architect's journey — not a browsable item in a grid. Avoid card-grid UI for the main 28-day flow.

**D. Customisation-first home screen**
The ability to rearrange the home screen bento boxes (`TodaysSettingsFragment`) adds complexity for a general-purpose app. For HMA's focused 28-day advisory, there is one right thing to do each day. No customisation needed on the primary surface.

**E. High-volume push notification surface area**
Waking Up has: meditation reminder, Moment, Daily Wisdom, email newsletters × 5 categories, DND mode, plus Braze in-app messaging. For a premium advisory serving focused professionals, this many notification channels would feel like overhead. HMA should offer 3 ritual-based notifications (Morning Arrival / Afternoon Reset / Evening Return), all opt-in, all configurable. No marketing push channel.

**F. Community features**
Waking Up has a `CommunityUserNameFragment`, group links (`groups.wakingup.com`), conversations feature (`ConversationDetailsFragment`), and "Collaborations" notification type. For HMA: no community. The advisory is 1:1 between Ariana and the Architect. Any community would dilute the premium positioning.

---

## 12. Asset Inventory

All extracted assets are in `/Users/MetaTec/arianahma/docs/teardown/waking-up/screens/`.

| Subfolder | File count | Contents |
|---|---|---|
| `screens/onboarding/` | 8 | auth_nav_graph.xml, create_account_nested_nav_graph.xml, confirmation_code_nav_graph.xml, onboarding_home_nav_graph.xml, guest_pass_welcome_nav_graph.xml, open_access_trial_nav_graph.xml (if present), app icon (icon.png) |
| `screens/today/` | 9 | home_nav_graph.xml, explore_nav_graph.xml, todays_settings_nav_graph.xml, agenda widget layouts (3), quote widget layouts (3) |
| `screens/player/` | 13 | tab_bar_nav_graph.xml, pack_details_nav_graph.xml, program_lander nav, timer_player nav, meditation settings, bell settings × 3, background sounds, countdown, add_time, interlude, player settings |
| `screens/tracking/` | 5 | profile_nav_graph.xml, history_nav_graph.xml, program_completion_nav_graph.xml, my_library_nav_graph.xml |
| `screens/notifications/` | 6 | nested_notification_settings, nested_reminders, nested_email_notification_settings, meditation_reminder_sheet, nested_moment_settings, daily_wisdom_settings |
| `screens/profile/` | 2 | edit_profile_nav_graph.xml, account_settings_nav_graph.xml |
| `screens/paywall/` | 9 | become_subscriber_nav_graph.xml, subscription_info nav, subscription_details nav, paywall icon drawables × 4, background gradient drawables × 2 |
| `screens/settings/` | 6 | display_settings, background_sounds, fitness_settings, download_settings, privacy_and_legal, sleep_timer nav graphs |
| `screens/misc/` | 1149 | All 606 layout XMLs, all 483 drawable XMLs/PNGs, all navigation graphs (duplicated), widget preview images |

**Sound assets in APK (not copied):**
background-sound-brown-noise.ogg, background-sound-forest.ogg, background-sound-music.ogg, background-sound-ocean.ogg, background-sound-rain.ogg, bell_extended.ogg, bell_triplet.ogg, bowl_1.m4a, bowl_2.m4a, bowl_3.m4a, interval_chime.mp4, room_tone_30s.m4a, room_tone_60s.m4a

**Font assets in APK (not copied):**
Inter (5 weights), Roboto Flex (2 weights), FontAwesome (fontawesome-webfont.ttf — used for FAQ/info webview)

---

## 13. Infrastructure & Security Observations

| Observation | Implication |
|---|---|
| Braze API key in strings.xml (`99aa53bd-4621-4753-b1b3-db52a802af39`) | Standard for Android resources; server-side Braze doesn't expose PHI from this key alone, but this is public once APK is unzipped. Same pattern we should avoid for HMA — no SDK keys in string resources |
| Firebase sender ID exposed (`369064564602`) | Low-risk public key; FCM sender IDs are not secret |
| All smali obfuscated by R8 | Full obfuscation applied. Business logic, server endpoints, and API keys in code are protected. Only resources (strings, layouts, nav) are readable |
| 60+ deeplink routes registered in manifest | Very large attack surface for intent injection if any deeplink handler processes user-controlled input without validation. Not our concern but noted |
| `WRITE_CALENDAR` permission | Waking Up writes meditation sessions to the device calendar — a retention/reminder feature not widely advertised |
| `ACTIVITY_RECOGNITION` | Health activity detection, feeding into Health Connect data |

---

*Teardown conducted for interoperability research and competitive product learning. No code or assets copied for use. Findings inform original HMA design — precedent: StoryGame/Romance Club approach.*
