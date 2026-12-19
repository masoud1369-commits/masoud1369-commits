<img src="./header.svg" width="100%" alt="Masoud Moeini · Full-stack developer specializing in PHP, custom CMS, commerce and data" />

[**Engineering portfolio**](https://github.com/masoud1369-commits/project-portfolio) &nbsp; · &nbsp; [**PHP code samples**](https://github.com/masoud1369-commits/php-engineering-lab) &nbsp; · &nbsp; [**نمونه‌کارها به فارسی**](https://github.com/masoud1369-commits/project-portfolio/blob/HEAD/README.fa.md)

I built the entire [Shasta corporate website](https://ssic.ir/), including its product catalog, company directory and interactive map. My current work is on a different kind of search: how much of a company's knowledge should an AI assistant read to answer one question?

**Day to day:** PHP, JavaScript, Python, SQL · WordPress, Django, React  
**Also worked with:** ASP.NET · Some hands-on experience with C

### AI and retrieval

**[Context Meter](https://github.com/masoud1369-commits/context-meter)** · My open-source retrieval playground. Shrink the token window and see why a shorter passage can replace a higher-ranked one. Try English or Persian examples offline, or run the CLI for exact token counts.

**Internal RAG system** · I built the component that indexes company information as vectors and controls token use. I’m working on the retrieval step: selecting passages that answer the question while keeping the model input within budget. The index and company data are private.

**[Datak customer assistant](https://datak.ir/)** · In my WordPress REST implementation, the assistant draws on two sources: current service information and relevant excerpts from a reference file. I kept archived prices separate from current offers. The request takes at most six recent messages, up to 700 characters each, and reserves a separate limit of 700 tokens for the reply.

### Web applications

**[Datak game club](https://datak.ir/game_club/)** · I built a shared registration flow for multiple activities. A phone number entered with Persian digits is normalized before validation. If the form fails, the player can correct the field and retry without starting over.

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
