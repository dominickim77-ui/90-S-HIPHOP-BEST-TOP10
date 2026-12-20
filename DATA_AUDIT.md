# Music data and YouTube link audit — 2026-12-20

**Status: structural checks and YouTube metadata retrieval passed; editorial review remains open.**

This audit preserves the original curator's selections. No track, rank, year, URL, or source code has been changed.

- Audited source: [`1e70e06`](https://github.com/dominickim77-ui/90-S-HIPHOP-BEST-TOP10/commit/1e70e069fec4c50622bd3542af1aeb93045853a0)
- Evidence: [201-video metadata snapshot](docs/audits/2026-12-20-youtube-oembed.json)
- Scope: the 200 yearly entries and 20 Essential selections, deduplicated by video ID for external requests.

## Results

| Check | Result |
| --- | ---: |
| Annual entries | 200 / 200 |
| Distinct annual title strings | 199 |
| Essential selections resolving to existing song objects | 20 / 20 |
| Distinct YouTube video IDs (annual + Essential) | 201 |
| Valid video-ID shape | 201 / 201 |
| YouTube oEmbed HTTP 200 responses | 201 / 201 |
| Normalized song title found in returned video title | 193 / 201 |
| Normalized primary artist found in video title or channel name | 193 / 201 |
| Passed both text heuristics | 186 / 201 |
| Unique review candidates (one or both heuristics flagged) | 15 |

## Method and interpretation

The audited JavaScript was loaded into an isolated Node.js context with no page elements. The yearly arrays and Essential title references were enumerated. A canonical watch URL for each distinct 11-character video ID was submitted to YouTube's public oEmbed endpoint. All 201 responses returned HTTP 200 with video metadata. The evidence file preserves the title, channel name, response status and matching results.

The text checks remove punctuation and normalize case; the title test asks whether the normalized song title is present in the normalized YouTube title, and the artist test looks for the normalized main artist (excluding a featured-artist suffix) in either the YouTube title or channel. These are screening heuristics, not proof of artist identity or recording accuracy. A flagged entry can be an abbreviation, alias, alternate spelling, remix or edited version.

**HTTP 200 is not a guarantee of playable or region-available video.** This audit did not play the videos, inspect audio, verify explicit/clean editions, confirm rights, test the exact radio/playlist query parameters, or fully research all 200 release years and geographic categories. Video availability and metadata may change after this snapshot.

## Curator review queue — 15 distinct entries

| Collection / year / position | Archive title | Video metadata title | Review note |
| --- | --- | --- | --- |
| east / 1990 / 1 | Public Enemy - Brothers Gonna Work It Out | [Brothers Gonna Work It Out](https://www.youtube.com/watch?v=pL2vVWEgKE0) | Video title contains the song name but neither metadata field identifies the artist. Verify the recording against an artist/label source. |
| east / 1991 / 10 | MC Breed & DFC - Ain't No Future in Yo' Frontin | [MC Breed- Ain't No Future In Yo Frontin](https://www.youtube.com/watch?v=3QdrkqqJ5Sg) | Video names MC Breed but omits DFC; check the credited artist spelling/completeness. |
| east / 1992 / 7 | Black Sheep - The Choice Is Yours (Revisited) | [Black Sheep - The Choice Is Yours (Official Music Video)](https://www.youtube.com/watch?v=K9F5xcpjDMU) | Official music video title omits “Revisited”; confirm intended version. Album catalog lists the Revisited track in 1991. |
| east / 1995 / 9 | Showbiz & A.G. - Next Level (Nyte Time Mix) | [Showbiz & A.G. - Next Level (Nyte Time Remix) [HD]](https://www.youtube.com/watch?v=QB3ZDNOy35o) | “Mix” versus “Remix”; check the release version naming. |
| east / 1997 / 6 | Capone-N-Noreaga - T.O.N.Y. (Top of New York) | [Capone-N-Noreaga - T.O.N.Y. (Official Music Video)](https://www.youtube.com/watch?v=sk-RwpBIlfg) | Video title uses T.O.N.Y. without expanded subtitle; likely shorthand, not a demonstrated recording error. |
| east / 1998 / 6 | Noreaga - Superthug | [N.O.R.E. - Superthug (Official Music Video)](https://www.youtube.com/watch?v=gs9ngd-uq6I) | Noreaga versus N.O.R.E.; artist display-name variation. |
| east / 1999 / 9 | Juvenile feat. Mannie Fresh & Lil Wayne - Back That Azz Up | [Juvenile - Back That Thang Up ft. Mannie Fresh, Lil Wayne](https://www.youtube.com/watch?v=WpQrAbkM3dI) | Video uses “Back That Thang Up”; album catalog identifies “Back That Azz Up” (1998 album). Verify intended edit and year convention; audio not checked. |
| west / 1991 / 7 | Del the Funky Homosapien - Mistadobalina | [Del tha Funky Homosapien - Mistadobalina (original)](https://www.youtube.com/watch?v=9Bku7gXlkoo) | Del the versus Del tha; artist spelling variation to review. |
| west / 1993 / 1 | Snoop Doggy Dogg - Who Am I? (What's My Name?) | [Snoop Dogg - Who Am I (What's My Name)?](https://www.youtube.com/watch?v=2soGJXQAQec) | Snoop Doggy Dogg versus Snoop Dogg; display-name variation. |
| west / 1993 / 10 | Too $hort - I'm a Player | [TOO SHORT - I'M A PLAYER](https://www.youtube.com/watch?v=WfeVI29oHp4) | Too $hort versus Too Short; stylized name variation. |
| west / 1994 / 2 | Snoop Doggy Dogg - Gin and Juice | [Snoop Dogg - Gin And Juice](https://www.youtube.com/watch?v=fWCZse1iwE0) | Snoop Doggy Dogg versus Snoop Dogg; display-name variation. |
| west / 1996 / 7 | Snoop Doggy Dogg - Snoop's Upside Ya Head | [Snoop Dogg - Upside Ya Head](https://www.youtube.com/watch?v=WVHyg8iug5c) | Video title shortened and artist display-name variation; confirm recording/version. |
| west / 1997 / 5 | Ras Kass - Soul on Ice (Remix) | [Ras Kass - Soul On Ice Diamond D Remix (Official Video)](https://www.youtube.com/watch?v=klIN-SQ5eHg) | Video identifies Diamond D Remix; archive uses a generic Remix qualifier. |
| west / 1998 / 2 | DJ Quik - You'z a Gangsta | [DJ Quik - You'z A Ganxta](https://www.youtube.com/watch?v=Fi4S3WXLgso) | Label/catalog spelling is “You’z a Ganxta”; archive uses “Gangsta”. Proposed editorial spelling correction only. |
| west / 1999 / 3 | Kurupt - Callin' Out Names | [Calling Out Names](https://www.youtube.com/watch?v=z2YLzQc165w) | “Callin’ Out Names” versus “Calling Out Names”; spelling variation to review. |

## Documented cross-year selection

Tha Alkaholiks — Daaam! occurs in West 1994 #8 and West 1995 #9. These entries have distinct video IDs, and both metadata lookups succeeded:

- [1994 entry: album-labeled upload](https://www.youtube.com/watch?v=Y6PKz_W5CRc)
- [1995 entry: official music-video-labeled upload](https://www.youtube.com/watch?v=XOB-gzpIDwc)

Apple Music's catalog lists a [Daaam! release dated 1994](https://music.apple.com/us/album/daaam/1517105952) and the [Coast II Coast album dated February 28, 1995](https://music.apple.com/us/album/coast-ii-coast/258608191). The two dates explain a plausible single/album distinction without proving the exact release date or recording of either linked video. Preserve both curated entries until the curator chooses a year rule.

## Catalog spot checks

- **DJ Quik:** [Apple Music catalog track](https://music.apple.com/us/song/1017901271) and [Spotify album track](https://open.spotify.com/track/3nCAQH7UOgK3R5NbS4VlfR) use “You’z a Ganxta”; the West 1998 #2 entry currently uses “You’z a Gangsta”.
- **Black Sheep:** [Apple Music album track](https://music.apple.com/us/song/1440723712) dates “The Choice Is Yours (Revisited)” to the 1991 album. The current archive lists it in 1992. A later single, chart, or personal-listening year may differ.
- **Juvenile:** [Apple Music album track](https://music.apple.com/us/song/1440644166) lists “Back That Azz Up” on the 1998 album. The linked video's title uses “Back That Thang Up”; the archive year is 1999. The actual audio edit and single-versus-album year remain unverified.

## Recommendation for the first release

The website is technically ready for a personal-curation release based on the successful browser tests and this metadata audit. Do not describe it as a fully verified historical discography. Review the 15 candidates with the curator before altering any selections, and define whether year means original release, single release, or personal listening period. Continue a source-backed full editorial audit for future revisions.

## 한국어 요약

연도별 200개 항목, Essential 20개, 고유 영상 ID 201개를 확인했습니다. 201개 모두 YouTube 메타데이터 요청에서 HTTP 200을 반환했습니다. 곡명 및 아티스트명 문자열 비교에서 15개 검토 후보가 발견됐지만, 실제 오류로 확정된 것은 아닙니다. 원곡·리믹스·편집 버전, 발매연도 및 실제 재생 여부는 추가 확인이 필요합니다. 사용자의 선곡과 순위, 음악 데이터 및 웹사이트 코드는 변경하지 않았습니다.
