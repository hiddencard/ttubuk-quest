TTUBUK QUEST v2.6
신규 30개 거점, 90개 자가 확인형 퀘스트. 기존 저장 키와 ID 유지. 위치는 근사치이며 방문 전 영업/개방 확인. 신규 시설은 실제 제휴가 아님.

TTUBUK QUEST v2.6
16 new locations, 48 self-check quests, 6 new categories. 111 total locations, 552 quests. Approximate pins and suggested transport; confirm before visiting. Existing IDs and save key retained. Sources in each entry. Seoul Book Bogo and GRAPHIC are book culture spaces; not all are retail stores. No partnership or booking.

TTUBUK QUEST v2.4
Added 35 public store listings: 21 department stores and 14 bookstores. 3 self-check missions each. Approximate map pins; station recommendations not field verified. No affiliation. Existing localStorage key preserved.
TTUBUK QUEST v2.0 — 서울 문화 탐험 RPG

실행: ZIP을 풀고 8개 웹앱 파일을 GitHub Pages 저장소 루트에 업로드합니다. Settings > Pages > main / root. HTTPS 주소에서 모바일/PC로 접속합니다. 간편 HTML 파일은 별도 제공됩니다.

콘텐츠: 30 거점 × 10 단계 = 300 퀘스트. 100 핵심 지식 × 10 문항 변형 = 1,000 문항(독립 지식 1,000개가 아님). 30 상품 기획안(예상 가격 및 시간). 10 권역 × 10 업종 = 100 제휴 모집 프로필(실제 업체명·연락처·계약 없음). 4개 언어. 찜질방·온돌은 장소 미정으로 가상 모드만 제공. GPS는 근사 좌표 기준 250m/정확도 100m 이하이며 HTTPS 및 권한이 필요합니다. 지도는 개념도, 길찾기용 아님. 게임 기록은 브라우저 내 저장 및 JSON 내보내기. v1 기록은 별도 유지되며 v2로 자동 이전되지 않습니다. 예약, 결제, 쿠폰, 서버 인증 없음.

자료 참고: https://korean.visitseoul.net/attractions ; https://www.heritage.go.kr/ ; 핵심 지식과 번역의 개별 전문가 검수 및 실기기 테스트 필요.

검증: JS 구문 검사 및 데이터 수량/정답 인덱스 확인. 브라우저 자동 실행은 환경 정책으로 차단되어 실동작 검증 미완료.

V2.1: 28 located attractions have suggested subway access; two unassigned experience venues do not. Bus transfers for Changuimun and Namsan. Schematic links, not actual track or walking routes. External map links require internet. Existing v2 save key retained.
Sources: https://english.visitseoul.net/attractions/Changuimun-Gate/ENP003266 ; https://english.visitseoul.net/area/Namsan-Seoul-Tower/ENP000036 ; https://www.museum.go.kr/ENG/contents/E0105010000.do


v2.2: Medical stays tab: 19 Seoul city-selected accommodations (2026-11-06), 57 self-check preparation quests, 50 XP each. No actual TTUBUK partnerships, booking, or GPS certification. Pins are approximate. Official source: https://world.seoul.go.kr/seoul-selects-19-medical-friendly-accommodations-for-foreign-medical-tourists/


v2.3: 쇼핑 탭 14개 위치, 기존 3개 연결, 신규 11개, 자가 확인 미션 42개. 위치 근사, 제휴 아님. 기존 저장 키 유지.


v2.7: 14 historical learning profiles (12 physical, 2 virtual), 42 person missions, 8 story routes / 24 steps, 28 new questions. Self-check, no GPS proof. Existing save key retained. Historical and transport details require review before commercial use.


TTUBUK QUEST v2.8: 10 eras, 36 timeline events, 10 date quizzes, 600 XP. Legacy localStorage key retained for migration. Historical scenes are schematic, not reconstructions. Sources: https://db.history.go.kr/diachronic/main.do and https://museum.seoul.go.kr/ .

V2.9: OpenStreetMap interactive current maps on Explore, Medical, Shopping, History. Online tiles only, approximate existing marker coordinates, dashed station links not routes. Drag and +/- zoom, home overview, selected center. Public demo only; production requires suitable tile provider. Existing storage key unchanged. Historical era illustrations unchanged.


v2.9.1: Public OSM tiles removed. Offline coordinate sketch works without network; approximate Han River and district labels, no streets. Optional CARTO API key via map gear button. Obtain a key and follow CARTO terms. Existing localStorage game key unchanged. Reload/close old PWA tabs to activate updated cache.

V3.0: K-Culture World starter edition. 11 themes, 55 learning entries (5 each), 165 culture missions, 55 quizzes, 10 cross-theme stories with 39 sequential stages, and 1 simplified solo Yutnori completion mission. 205 new missions; 923 total, 1093 total quiz items. Theme and story missions are self-reported learning, not GPS validation. No purchase required. First Yutnori finish awards 100 XP only once; restart preserves reward. No capture, stacking, shortcuts, extra throws. 400 entries / 1500 new quiz items are future targets. New content uses four languages, transport station names mostly Korean. Locations are external map links, not added to map pins. Prior storage key retained. Sources for selected filming sites, K-Star Road, craft and robot museum are linked in culture entries.

v3.1 PLAY & DISCOVER
- Five bottom tabs, language/interest onboarding, daily culture challenge, TTUBI emoji mascot, XP-derived coins, three virtual outfits, free daily gift, 55-item collection, virtual treasure clues, journey text copy.
- Three new mini games (bibimbap recipe, Hangul matching, hanok assembly) plus existing solo Yutnori. First-win awards only. Existing content remains accessible via submenus. Same localStorage key; data stays on the same browser/origin. No server, real treasure or purchase verification. Date uses device local date. No real-money items.
- Existing map provider configuration and approximate offline map retained. New treasure clues are not GPS pins. Actual mobile browser and map API tests not performed. Original culture content retained; not expanded to target counts.

v3.2 — Six new cultural mini-games, local photo check-in, asynchronous friend quests.
Play > New Korean games: Dalgona outline, Gonggi memory, Tuho angle/power,
original visual rhythm, Hanbok color matching, Jegichagi timing. Simplified games.
Explore > Photo check-in: choose public site, select a photo, save preview.
Images are resized to max 720px and re-encoded JPEG (no original EXIF retained).
Maximum five photos, one per site; stored separately in browser localStorage.
Photos are self-reported and not proof of location, identity or authenticity.
Avoid faces/private information; do not photograph where prohibited. Delete anytime.
Explore > Friends quest: create team, share 10-character team code, friend joins.
Both finish Bibimbap, Hangeul match and Dalgona; exchange progress codes manually.
Import friend code, then claim once per device profile. No server, live multiplayer,
trusted verification or automatic synchronization. Codes can be modified.
Existing save key unchanged; browser storage is per origin. Photo records are not
included in the old JSON export and may be lost if browser data is cleared.
Tested JS syntax, mocked state transitions (all six games, replay reward, team
import/claim, photo save/delete), ZIP integrity. No actual device/camera test.


v3.3: Memory matching (8/12/16 cards), culture bingo (two lines), photo bingo (one line, local self-reported photos). First win 100 XP each. Photo bingo images are compressed and stored in the existing local save; no server validation.


v3.4: Six brain games, first win rewards, existing storage retained. Wordle uses selectable Korean words, not typed guesses. Hidden objects uses a symbol garden. Palace puzzle uses original SVG illustration.

v3.5 EXPERIENCE KOREA
30 experience cards, 90 missions (20 XP each), 10 thematic journeys (50 XP each), experience passport, budget/time/category filter, mystery experience, local visit photo uploads, map and tourism links. Prior 19 mini games and state key retained. Photos are queried live from Wikimedia Commons, with creator/license/source link; no photo bundled. Search matches and external connectivity must be reviewed before public launch. Offline fallback icons. Estimates are not prices or live availability. No actual partnerships or booking. Photos are self-reported; browser storage quota applies. Browser launch was blocked in build environment; syntax and data checks only.
