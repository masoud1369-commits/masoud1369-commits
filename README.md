<img src="./header.svg" width="100%" alt="Masoud Moeini · Full-stack developer specializing in PHP, custom CMS, commerce and data" />

[**Engineering portfolio**](https://github.com/masoud1369-commits/project-portfolio) &nbsp; · &nbsp; [**PHP code samples**](https://github.com/masoud1369-commits/php-engineering-lab) &nbsp; · &nbsp; [**نمونه‌کارها به فارسی**](https://github.com/masoud1369-commits/project-portfolio/blob/HEAD/README.fa.md)

I designed and built [Datak](https://datak.ir/) and [Shasta](https://ssic.ir/) end to end. At Datak I built the site and its features, including the customer assistant, campaign reporting and two browser games. At Shasta I built the corporate site, company directory, product catalog and interactive map.

### Two games, two different clocks

I built [Datak Game Club](https://datak.ir/game_club/) with **JavaScript, PHP, WordPress REST API and MySQL**.

- **Persian Word Finder** gives players ten words a day and six attempts per word. A double tap must not cost a guess. The server compares the submitted turn number with the stored guess count before accepting a move.
- **Datak Trivia** is a timed quiz with one entry per month. Editors set the duration and question count. At the finish, players see correct, missed and unanswered questions alongside their rank.

Both games share one player profile. I kept the daily word leaderboard separate from the monthly quiz results.

### Maps and 3D interfaces

**[Fiber field operations](https://fiber.datak.ir/)** · Python, JavaScript, MapLibre. I built the visit workflow around buildings. A second visit changes the pin and the visit history, but adds no new building to coverage. [Try the public demo with fictional records](https://github.com/masoud1369-commits/fiber-field-operations).

**TPICO web design concept** · Three.js, WebGL. I modeled a capsule from cylinders and hemispheres, then tied its position and rotation to page scroll. I used the bounds of text blocks to mask the scene where it would compete with the copy.

### Tools

**Day to day:** PHP, JavaScript, Python, SQL · WordPress, Django, React  
**Also worked with:** ASP.NET · Some hands-on experience with C

### AI and retrieval

**[Context Meter](https://github.com/masoud1369-commits/context-meter)** · My open-source retrieval playground. Shrink the token window and see why a shorter passage can replace a higher-ranked one. Try English or Persian examples offline, or run the CLI for exact token counts.

**Internal RAG system** · I built the component that indexes company information as vectors and controls token use. I’m working on the retrieval step: selecting passages that answer the question while keeping the model input within budget. The index and company data are private.

**[Datak customer assistant](https://datak.ir/)** · In my WordPress REST implementation, the assistant draws on two sources: current service information and relevant excerpts from a reference file. I kept archived prices separate from current offers. The request takes at most six recent messages, up to 700 characters each, and reserves a separate limit of 700 tokens for the reply.

### CMS

**[Shasta catalog](https://github.com/masoud1369-commits/shasta-cms)** · Try renaming a company in [the PHP example](https://github.com/masoud1369-commits/shasta-cms/blob/HEAD/demo.php). Two product cards change because both refer to the company by ID. On the website, the directory, map and catalog are separate views editors can manage in Elementor.

### Interactive project demos

| [Shasta CMS](https://github.com/masoud1369-commits/shasta-cms) · PHP | [Datak analytics](https://github.com/masoud1369-commits/datak-campaign-analytics) · PHP |
| --- | --- |
| [![Shasta CMS](https://raw.githubusercontent.com/masoud1369-commits/shasta-cms/HEAD/screens/desktop.png)](https://github.com/masoud1369-commits/shasta-cms) | [![Datak analytics](https://raw.githubusercontent.com/masoud1369-commits/datak-campaign-analytics/HEAD/screens/desktop.png)](https://github.com/masoud1369-commits/datak-campaign-analytics) |
| Edit one product and preview the company catalog. | Switch landing pages without losing visit history. |
| **[Rasad media monitor](https://github.com/masoud1369-commits/rasad-media-monitor)** | **[Fiber field operations](https://github.com/masoud1369-commits/fiber-field-operations)** |
| [![Rasad media monitor](https://raw.githubusercontent.com/masoud1369-commits/rasad-media-monitor/HEAD/screens/desktop.png)](https://github.com/masoud1369-commits/rasad-media-monitor) | [![Fiber field operations](https://raw.githubusercontent.com/masoud1369-commits/fiber-field-operations/HEAD/screens/desktop.png)](https://github.com/masoud1369-commits/fiber-field-operations) |
| Trace a weekly change back to individual headlines. | Record repeat visits without double-counting buildings. |

Each repository includes a downloadable offline demo, desktop and mobile screenshots, and an architecture diagram. All examples use fictional data.

### Read the PHP

Four independent examples with synthetic data. Try the web catalog or run the three command-line examples with `php demo.php`.

| Example | Engineering problem |
| --- | --- |
| [Product catalog](https://github.com/masoud1369-commits/php-engineering-lab/blob/HEAD/src/Catalog.php) | Share filtering logic between a responsive web interface and a JSON endpoint. |
| [Editorial workflow](https://github.com/masoud1369-commits/php-engineering-lab/blob/HEAD/src/Publishing.php) | Prevent stale approvals and keep drafts out of the public view. |
| [Checkout arithmetic](https://github.com/masoud1369-commits/php-engineering-lab/blob/HEAD/src/Allocation.php) | Split a discount across a basket without losing a cent. |
| [Scheduling](https://github.com/masoud1369-commits/php-engineering-lab/blob/HEAD/src/Availability.php) | Find free time when bookings overlap or cross business hours. |
