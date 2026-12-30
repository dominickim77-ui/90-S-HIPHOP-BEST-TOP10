# 90's HIP HOP — THE GOLDEN ERA

**10 YEARS. 200 YEARLY SELECTIONS. ONE GOLDEN ERA.**

[Visit GitHub Pages](https://dominickim77-ui.github.io/90-S-HIPHOP-BEST-TOP10/) · [Visit Vercel](https://90-s-hiphop-best-top10.vercel.app/) · [Repository](https://github.com/dominickim77-ui/90-S-HIPHOP-BEST-TOP10)

![90s hip-hop desktop background artwork used by the website](images/90s_background_image_16_9.png)

*Desktop background artwork from the project (not a screenshot of the live interface).*

A personal, static music archive exploring 1990–1999, built as my first website while learning vibe coding.

## 01. About this project | 프로젝트 소개

### English

About a week into learning vibe coding, I built my first website. I was new to HTML, CSS, and JavaScript. I wrote the code line by line and kept checking the page to see what each change did.

Choose **East Side** or **West Side**, then pick a year from 1990 to 1999. I used JavaScript to show my ten picks for that coast and year without a separate backend.

The design is inspired by the early days of the internet, when websites were simple, experimental, and full of personality. Revisiting my memories of the 1990s, I selected music from a time when hip-hop was becoming a powerful cultural movement and a soundtrack to my life.

Rather than focusing on Billboard chart-toppers or commercial success, I wanted to celebrate the era's raw emotion, creative experimentation, rebellious spirit, and cultural energy.

These are personal editorial choices, shaped by my own experiences, memories, and musical taste. This is not a definitive ranking, and your selections may naturally differ from mine.

**This is my personal tribute to the golden era of hip-hop.**

### 한국어

바이브 코딩을 배우기 시작한 지 일주일쯤 됐을 때 만든 제 첫 웹사이트입니다. HTML, CSS, JavaScript를 처음 접하고 코드 한 줄을 쓸 때마다 화면이 달라지는 모습이 신기했습니다. 좋아하는 음악을 직접 고르고 한 줄씩 코드를 써서 완성한 첫 작업이라 제게 특별한 의미가 있습니다.

**East Side** 또는 **West Side**에서 1990년부터 1999년 사이의 연도를 골라 보세요. 별도 백엔드 없이 JavaScript로 지역과 연도에 맞는 추천곡 10개를 보여주도록 만들었습니다.

인터넷이 대중화되기 시작하고 웹페이지가 하나둘 등장하던 초기의 모습을 떠올리며 디자인했습니다. 1990년대 힙합이 뜨거운 문화적 흐름으로 성장하던 시절, 제가 직접 즐겨 들었던 음악과 그때의 기억을 떠올리며 곡들을 선별했습니다.

빌보드 순위나 상업적인 성공보다 당시 음악이 담고 있던 감정, 창의적인 실험, 도전 정신과 문화적 에너지에 더 큰 의미를 두었습니다.

이 목록은 제 개인적인 경험과 기억, 음악적 취향을 반영한 선곡입니다. 객관적인 순위를 제시하는 것은 아니며 다른 분들의 취향과 다를 수 있습니다.

**힙합의 황금기에 바치는 저의 개인적인 헌사입니다.**

— Dominic Kim (Domi)

## 02. The archive | 아카이브 구성

| Collection | Years | Selections per year | Yearly entries | Essential selections |
| --- | --- | ---: | ---: | ---: |
| East Side | 1990–1999 | 10 | 100 | 10 |
| West Side | 1990–1999 | 10 | 100 | 10 |
| **Total** | **10 years** | **20 across both collections** | **200** | **20** |

The archive includes **200 yearly list entries and 199 distinct title strings**. Tha Alkaholiks — Daaam! appears in both the 1994 and 1995 West lists; this editorial overlap is documented rather than silently replaced.

The Essential page presents ten selections per collection, including one additional track outside the yearly lists: Public Enemy — Welcome to the Terrordome.

The East collection also includes Southern and Midwestern artists. East and West are browsing categories used by this project, not strict geographic classifications. Cultural impact, production and sound, lyrical significance, influence, and scene importance inform the selections. Release dates, regional categories, and individual recording matches still require a full editorial audit.

## 03. Site map | 사이트 맵

All five pages share the same navigation menu. Home also provides shortcuts to the East, West, and Essential collections.

```mermaid
flowchart TD
    NAV["Shared navigation"]
    NAV --> H["HOME · index.html"]
    NAV --> E["EAST SIDE · east.html"]
    NAV --> W["WEST SIDE · west.html"]
    NAV --> T["TOP 10 · ranking.html"]
    NAV --> A["ABOUT · about.html"]
    H --> E
    H --> W
    H --> T
    E --> R1["Choose year · 10 selections"]
    W --> R2["Choose year · 10 selections"]
    T --> ESS["East 10 + West 10"]
    R1 --> Y["YouTube · external link"]
    R2 --> Y
    ESS --> Y
```

| Page | What a visitor can do |
| --- | --- |
| [Home](index.html) | Discover the project and enter a collection |
| [East Side](east.html) | Choose a year and browse ten curated tracks |
| [West Side](west.html) | Choose a year and browse ten curated tracks |
| [Essential Top 10](ranking.html) | Browse ten essential picks for each collection |
| [About](about.html) | Learn about the archive and its selection method |

## 04. UI/UX and responsive design | 화면 설계

The design preserves the visual character of early websites: large typography, a full-page background, simple navigation, and direct links. The following is a **schematic wireframe derived from the current HTML and CSS**, not a new design proposal or screenshot.

```text
HOME — DESKTOP
┌──────────────────────────────────────────────────┐
│ 90's Hip Hop                                     │
│ HOME   EAST SIDE   WEST SIDE   TOP 10   ABOUT     │
│                                                  │
│ THE GOLDEN ERA OF HIP HOP                        │
│ 10 YEARS. 200 TRACKS. ONE GOLDEN ERA.             │
│                                                  │
│ ┌────────────────────┐  ┌────────────────────┐  │
│ │ EAST COAST         │  │ WEST COAST         │  │
│ │ 1990–1999          │  │ 1990–1999          │  │
│ │ EXPLORE →          │  │ EXPLORE →          │  │
│ └────────────────────┘  └────────────────────┘  │
│                                                  │
│ THE ESSENTIAL 10                                 │
│ VIEW TOP 10 →                                    │
└──────────────────────────────────────────────────┘
```

```text
COLLECTION PAGE — YEAR SELECTION
┌──────────────────────────────────────────────┐
│ 90's Hip Hop  /  Shared navigation            │
│ EAST SIDE HIP HOP or WEST SIDE HIP HOP       │
│                                              │
│ [1990] [1991] [1992] ... [1999]               │
│                                              │
│ 1990 TOP 10  (after selecting a year)         │
│  1. Artist — Track title → YouTube            │
│  2. Artist — Track title → YouTube            │
│  ...                                         │
│ 10. Artist — Track title → YouTube            │
└──────────────────────────────────────────────┘
```

| Desktop | Mobile (700px and below) |
| --- | --- |
| 16:9 background artwork | Dedicated 9:16 background artwork |
| East/West Home cards arranged side by side | Cards stack vertically |
| Essential rankings arranged in two columns | Rankings stack vertically |
| Large heading and horizontal navigation | Reduced heading size and wrapping navigation |
| Year buttons wrap when necessary | Year buttons wrap; focus remains visible |

<details>
<summary>View the mobile background artwork</summary>

<img src="images/90s_background_image_9_16.png" alt="Portrait-format mobile background artwork used by the website" width="300">

</details>

## 05. Technology and architecture | 기술 구조

This is a **static website**. No backend, relational database, API key, or production build is required.

| Layer | Technology | Responsibility |
| --- | --- | --- |
| Presentation | HTML5 | Five pages, navigation, page content |
| Styling | CSS3 | Layout, responsive breakpoints, backgrounds, keyboard focus |
| Interaction and data | Vanilla JavaScript | Track arrays, year selection, DOM rendering, Essential links |
| Testing | Node.js + Playwright | Syntax checks and browser regression tests |
| Deployment | GitHub Pages + Vercel | Static hosting |
| External service | YouTube links | Opens selected recordings in a new tab; no API or embedded player |

### Data relationship diagram (not a database ERD)

The application stores its data in JavaScript arrays, so it does not use a database schema or foreign keys. This diagram describes the actual in-memory relationships and the reuse of track data.

```mermaid
flowchart TD
    S["script.js"]
    S --> C["songCollections"]
    C --> E["east · 10 yearly arrays"]
    C --> W["west · 10 yearly arrays"]
    E --> Y["Year array · 10 song objects"]
    W --> Y
    Y --> O["Song object"]
    O --> TITLE["title: string"]
    O --> URL["youtubeUrl: string"]
    E --> ALL["allSongs · 200 yearly entries"]
    W --> ALL
    ALL --> ES["essentialSongs"]
    EXTRA["1 additional track"] --> ES
    ES --> MATCH["Match titles in ranking.html"]
    MATCH --> R["20 Essential links"]
```

The central song object has two fields:

```js
{
  title: "Artist — Track title",
  youtubeUrl: "https://www.youtube.com/watch?v=VIDEO_ID"
}
```

The example uses a placeholder video ID. The real data stores full YouTube URLs.

### User interaction and data flow

```mermaid
sequenceDiagram
    actor Visitor
    participant Page as East or West page
    participant JS as script.js
    participant Data as songCollections
    participant DOM as Ranking container
    Visitor->>Page: Select a year
    Page->>JS: Year button click
    JS->>Data: Choose collection and year array
    Data-->>JS: Ten song objects
    JS->>Page: Update active and aria-pressed states
    JS->>DOM: Replace heading and ordered list
    DOM-->>Visitor: Display ten clickable tracks
    Visitor->>DOM: Select a track
    DOM-->>Visitor: Open YouTube in a new tab
```

The renderer explicitly queries the ranking container by ID rather than relying on the browser's legacy named globals. Song titles are inserted using `textContent`; generated external links use `target="_blank"` and `rel="noopener noreferrer"`. The current Essential implementation matches visible titles to entries in `essentialSongs`.

## 06. Repository structure | 파일 구조

```text
90-S-HIPHOP-BEST-TOP10/
├── index.html                      # Home
├── east.html                       # East yearly selections
├── west.html                       # West yearly selections
├── ranking.html                    # Essential selections
├── about.html                      # Selection method
├── script.js                       # Track data and rendering
├── style.css                       # Layout and responsive design
├── images/
│   ├── 90s_background_image_16_9.png
│   └── 90s_background_image_9_16.png
├── .github/
│   └── workflows/
│       └── test.yml               # Automated website checks
├── tests/
│   └── browser.test.cjs            # Browser regression tests
├── package.json                    # Test scripts and dev dependency
├── package-lock.json               # Locked dependencies
├── .gitignore
├── DATA_AUDIT.md                   # Music data and YouTube metadata audit
├── docs/audits/
│   └── 2026-12-20-youtube-oembed.json # 201-video evidence snapshot
├── TEST_RESULTS.md                 # Historical validation record
└── README.md                       # Project documentation
```

## 07. Run locally | 로컬 실행

Clone the project and open `index.html`, or use a static server to reproduce the deployed page navigation.

```sh
git clone https://github.com/dominickim77-ui/90-S-HIPHOP-BEST-TOP10.git
cd 90-S-HIPHOP-BEST-TOP10
python3 -m http.server 8000
```

Visit [http://localhost:8000](http://localhost:8000/). Python 3 is only needed for the optional local server. The website uses local assets; internet access is required when following external YouTube links.

### Run the tests

Use Node.js 22 or newer.

```sh
npm ci
npx playwright install chromium
npm run check
npm test
```

To use an installed Google Chrome browser instead of downloading Chromium:

```sh
# macOS / Linux
BROWSER_CHANNEL=chrome npm test
```

```powershell
# Windows PowerShell
$env:BROWSER_CHANNEL = "chrome"
npm test
```

The test runner automatically starts and stops a temporary local HTTP server. Browser checks cover all five pages and local resource requests, every year/collection, repeat selection, the 20 Essential links, the 200-entry dataset and video ID shapes, keyboard selection, literal title rendering, and narrow 320px/375px layouts. They also exercise the previous legacy `window.ranking` failure condition.

## 08. Quality and verification | 검증 기록

**2026-12-30 · GitHub Pages** — East Side와 West Side에서 1990~1999년을 각각 선택했습니다. 20개 목록 모두 선택한 연도와 곡 링크 10개를 표시했습니다. 별도 TOP 10 페이지에는 동부와 서부를 합쳐 20개가 표시됐습니다. 선곡은 목록 간에 겹칠 수 있으며, 이번 점검에서는 외부 영상 재생 여부를 확인하지 않았습니다.

All 20 coast and year combinations displayed the selected year and ten track links each. The separate TOP 10 page displayed 20 links across both coasts. Counts include repeat selections. This check did not test video playback.

| Check | Recorded result |
| --- | --- |
| 2026-10-13 browser regression tests | 12/12 passed in Windows headless Chrome, according to [TEST_RESULTS.md](TEST_RESULTS.md) |
| 2026-12-20 JavaScript syntax check | Passed against commit `f69b997` |
| 2026-12-20 GitHub Pages and Vercel | Both returned HTTP 200; five HTML files, `script.js`, and `style.css` matched commit `f69b997` byte for byte |
| 2026-12-20 browser regression rerun | Inconclusive: Chrome failed to launch in the current execution environment, before the browser assertions |
| GitHub Actions test CI | Passed on the [main workflow run](https://github.com/dominickim77-ui/90-S-HIPHOP-BEST-TOP10/actions/runs/50600571965) for commit `1e70e06`. See [Website checks](https://github.com/dominickim77-ui/90-S-HIPHOP-BEST-TOP10/actions/workflows/test.yml) for current run results. |
| 2026-12-20 YouTube metadata audit | 201/201 unique video ID lookups returned HTTP 200; 15 title/artist text-matching review candidates. See [DATA_AUDIT.md](DATA_AUDIT.md) for evidence and limitations. |

GitHub Actions runs the existing syntax and browser regression checks on pull requests targeting `main`, pushes to `main`, and manual dispatches. The workflow uses Node.js 22, locked npm dependencies, Linux Chromium and read-only repository permissions. Deployment jobs and test CI are separate.

The latest deployment comparison validates the served source files, not the visual appearance, accessibility compliance, all interactive behavior, or YouTube playback. Historical test results do not certify every later environment.

### Previous improvements

- Removed the implicit `ranking` global and repeated year-specific listeners.
- Replaced repeated `innerHTML` writes with explicit ordered-list DOM rendering.
- Fixed the missing Welcome to the Terrordome Essential link.
- Corrected `as Kass` to `Ras Kass` and `When I'm on Damic` to `Whenimondamic`.
- Added year-button pressed state, live ranking announcements, and visible keyboard focus.
- Fixed narrow-screen overflow for long headings and ranking columns; year buttons wrap.
- Removed an unused player container because the site links to videos rather than embedding a player.
- Added reproducible regression tests and a dependency lockfile.

Content corrections reference [Ras Kass's track page](https://raskass.bandcamp.com/track/nature-of-the-threat-4) and [Stones Throw's album listing](https://www.stonesthrow.com/store/soundpieces-da-antidote/). The added Public Enemy link uses the [official artist-channel recording](https://www.youtube.com/watch?v=m5t7n-EeE1o).

The test suite checks link generation and video ID syntax; it does **not** validate continued availability, regional playback restrictions, recording accuracy, release years, or the historical merits of every selection. A full editorial audit remains separate.

## 09. Learning outcomes and future work | 학습과 발전 방향

My first vibe coding project provided hands-on experience with:

- Translating a personal creative idea into a working website.
- HTML page structure, semantic elements, navigation, and CSS responsive layout.
- JavaScript arrays, objects, event listeners, reusable DOM rendering, and accessibility states.
- Version control with Git, repository documentation, deployment, and regression testing.

Potential future improvements (not implemented):

- Monitor GitHub Actions browser regression results and address failures before new releases.
- Continue the [editorial review](DATA_AUDIT.md) of recording versions, release-year assignments, and YouTube availability; 201 metadata lookups passed on 2026-12-20.
- Add search, artist information, album artwork with appropriate permissions, and optional favorites.
- Capture verified desktop and mobile screenshots for the portfolio.
- Consider an initial tagged release after verification.

---

Created by **Dominic Kim (Domi)** · First personal vibe coding website · 2026

*Personal music curation and a tribute to the golden era of hip-hop.*
