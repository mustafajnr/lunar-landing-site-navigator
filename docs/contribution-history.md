# Contribution history of the project owner

This document records what the owner (team lunarspot, solo) did to build lunarsite.select for the NASA Space Apps Challenge 2026, challenge "Lunar Landing Site Navigator".

## Sources and method

- **The Claude Code session transcript, 14–15 November 2026.** It holds 147 messages from the owner. Each item below comes from one or more of these messages.
- **The git history of this repository.** It has 186 commits under the owner's name, from 14 Nov 09:36 to 15 Nov 23:12 (London time, which is UTC in November).
- **The AI part.** Claude Code (Anthropic) and its background agents wrote the code, tests and most documents. They worked under the owner's direction, and the owner reviewed, tested and approved the results. The README and the web app also say this.

All times are London time (UTC).

## Summary of roles

| Role | What the owner did |
|---|---|
| Product owner | Chose the challenge, set the scope, made the design decisions and set the priorities with the deadline in view. |
| Designer | Defined the algorithm inputs, the time box and mission model, the comparison mode, the split Sun/Earth view, Back/Forward, the place search and the logo concept. |
| Engineering lead | Chose the way of working: parallel agents in separate workstreams, small visible increments, and blockers found per increment. Asked for research before decisions. |
| Tester and reviewer | Used the live tool, found bugs and wrong texts, ran an own test of the landing dates, and rejected inaccurate or unclear output. |
| Operator | Did all account, cloud, domain, DNS, compliance and submission steps. |
| Author and presenter | Wrote the final submitted summary and project details texts, directed every slide of the demo deck, and made the Google Slides version. |

## Key numbers

- **Time:** about 32 hours from first design talk to the last change (14 Nov 15:40 to 15 Nov 23:28, including one night), with a start about 7 hours after the event began.
- **Commits:** 186, of which 73 on 14 Nov and 113 on 15 Nov.
- **Result:** a live web tool (https://lunarsite.select) and API (https://api.lunarsite.select) on Google Cloud Run, a public repository, a 7-slide demo deck (PDF), and a full submission sent before the deadline (15 Nov 23:59).

## Detailed timeline

### Day 1, Friday 14 November

#### 09:15–09:41: start and set-up
- Picked the challenge and asked Claude to study the challenge page.
- Installed and authenticated the GitHub CLI. Asked for the git repository and a private GitHub repository ("Initial commit", 09:36).
- Collected the Space Apps Global Offers (cloud credits, domain, hosting) as project resources.
- Asked for the problem to be discussed before any code, and set the writing rule: Simplified Technical English (ASD-STE100) for all explanations and documents.

#### 15:40–16:03: core design
- Stated the constraints: one person, about 7 hours late, deadline the next day at 23:59, equal effort on expert use and education use.
- Questioned the inputs of the core algorithm:
  - What does "site" mean?
  - Why is observer height an input, if the goal is to find landing sites?
  - Does the challenge say that solar arrays are on the lander, and not on separate ground solar farms?
- **Decision:** the inputs are (1) a site as latitude, longitude and radius, (2) a datetime, and (3) an observer height.
- **Decision:** the core algorithm takes one datetime. The application applies it over a time span when the user gives one.
- Agreed the output list (Sun and Earth azimuth, elevation, horizon elevation, visibility, margin).

#### 15:56–16:20: way of working
- **Proposed the parallel workflow:** separate agents for (1) a "Google Moon"-like UI, (2) infrastructure, (3) data, and (4) the algorithm.
- **Set the rules for it** (16:03):
  - do not spend much time on the interface contract (CONTRACTS.md)
  - build visible UI assets first, with no API, so there is something to look at
  - work in small increments and find the blockers for each workstream after each increment
  - let the number of workstreams change as needed
- **Defined the globe concept:** the globe shows where Earth and the Sun are, relative to the Moon's orientation and the time. This became the first UI spike.
- Installed `uv` (the Python tool) and approved the API agent.
- Asked for a README for the core package, for own use and for other users.
- **Decision:** screen "up" on the globe is the Moon's north pole.
- Result: core, API, ephemeris and globe commits from 16:04 to 16:45.

#### 16:32–17:20: first review of the globe
- Approved the globe and asked for:
  1. a latitude/longitude grid
  2. an explanation of the selected-point diagram
  3. more detail on the Moon
  4. real Earth and Sun textures, for presentation
  5. high-resolution imagery when the user zooms in, "so that whoever is using this tool would be able to see what the site looks like"
  6. manual latitude and longitude entry, in addition to site presets
- Result: grid, point input, 8k Moon map, LOLA normal map, Blue Marble Earth, SDO Sun, and the Moon Trek site-map spike (16:42–16:59).
- **Domain:** proposed moonspot.space, then found and chose **lunarsite.select**.
- Approved the longitude change (0–360) for the next API task.
- **Found:** the 2D map loaded very slowly. Asked for a fix with no loss of usability, and approved speed fixes 1 to 3.
- **Questioned:** Are Earth and the Sun to scale with the Moon? Why is the details view only for curated sites? Result: details for any point, and a scale note with a true-scale Earth (17:34–17:36).
- **Found:** a click on the globe moved the camera. Decision: the camera must not move on a click.

#### 18:15–20:12: deployment (operator work)
- Approved the recommendations: a terrain-status flag in the API, and no snap to a curated site on a map click.
- **Found:** "The map cannot load" for known sites.
- Claimed the Google Cloud credit and the domain. Installed `gcloud` and created the project `lunar-site-select`.
- **Found:** the ERR_REQUIRE_ESM error during the set-up.
- Verified the domain (19:57) and added the DNS records (20:02).
- Result: UI and API live on Cloud Run (19:15), with api.lunarsite.select and a public tile cache (20:15–20:38).

#### 23:08–23:54: comparison, licence, standards, architecture
- **Designed the comparison mode:** the user saves searches, then compares them in a comparison mode.
- Raised the site radius question: is it needed, and how? **Decision:** a stretch goal.
- **Decision:** Apache 2.0 licence (23:19).
- Asked if space standards (ECSS, CCSDS, NASA-STD) apply, and if a standard JSON export format exists. **Decision:** no export increment yet.
- Asked for:
  1. an architecture description, with focus on the data sources
  2. a flow chart from input to final result
  3. a way for a user to check the results
- Result: docs/architecture.md (23:39), and later the "Check this result" panel.
- Asked about longitude conventions (is +175 the same in −180..180 and 0..360?) and about horizon masks.

### Day 2, Saturday 15 November

#### 09:52–10:27: result checks and globe fixes
- Approved the "Check this result" panel (09:57).
- **Raised the main question of the day:** how to rate a site for a mission duration, such as 1 week, 1 month or 1 year, within the limits of time and resources.
- Specified three UI fixes:
  1. the default view hid the Earth behind the Moon. It must show all three bodies and the lines to the Sun and Earth.
  2. the point marker became too large when zoomed out
  3. latitude labels crowded the grid when zoomed out
- Asked for the site image of each search in the comparison, with the point marked.
- Result: commits 10:18–10:27.

#### 10:13–11:30: presentation and camera view
- Started the presentation planning, then moved it to its own agent and worked with that agent directly.
- Found that the new default view looked unusual. Asked for a spike, compared three view URLs, and chose **"over the shoulder"**, with the south-pole view unchanged (11:30).

#### 11:18–12:06: challenge review, logo, guide
- Asked for a review of the Space Apps GitHub discussion #2129 and similar discussions, for missed items.
  - This found the eligibility rule for a solo team (approved in a Local Event, not waitlisted). The owner checked the status: registered in London.
  - It also led to the AI acknowledgement and the NASA resource names (11:25).
- Approved the LROC QuickMap link and a spike on slope. The slope layer became its own stretch agent.
- **Logo concept:** the Moon over Earth over the Sun, each with a border and landmarks. Chose the recommended version.
- Asked for a spike on how to make the tool easy for the public, and for a user guide inside the tool (guide.html, 12:01).
- **Found:** at load, the globe first showed a tilted view, then jumped. Result: a fade-in with no camera jump (11:59).
- Mission feature: chose option A (landing date and duration) and kept option B as a stretch goal.

#### 13:24–14:46: the mission model and two bugs
- **Corrected the mission design.** A separate "Mission" section is not necessary. The time box of the main tool gets a duration, and this duration is the mission period. The play button shows this period, and the results panel gives the mission result. Result: the "time box with start and duration replaces the Mission section" (13:36). This became the core model of the final tool.
- Changed the loading text to "Taking you to the Moon…" (13:25).
- Approved the usability improvements (phone layout, welcome card, guide updates).
- Asked what "Same scale" does. Gave the name, team and project name for the submission, and the Local Event (London).
- **Found a bug:** a saved search for the same site with a different period needed two clicks to load correctly. Result: fixed (14:20, 14:39).
- **Found:** the sky plot was crowded for long periods. **Proposed** the fix: the original time span from the start, with an option to expand to the full period (draggable and zoomable). Result: the brush strip (14:24).
- Asked for the Verdict/Details tabs in the results panel (14:31).

#### 14:46–15:51: NASA standards, best points, story
- Asked for research on how NASA rates sites, and to use NASA's system if it is better. Result: the ratings use NASA floors (5 % Sun, 25 % Earth) and the mission requirements use NASA numbers: 50 h darkness (VIPER), 6.5 days of sunlight (Artemis), 25 % Earth (Artemis HLS) (15:01).
- Asked how to find the next best site with the tool alone, and whether ridges and peaks can be a list or a map layer. Result: NASA PGDA average Sun and Earth visibility layers and 5 best points for each south-pole site (15:10).
- Chose VIPER at Mons Mouton as the first demo story. Asked how important the observer height is (measured on the live API).
- Asked that the demo finds the best point with the tool, not by hand.
- **Reasoned about the result:** VIPER at Mons Mouton for 100 days needs more power, or a different place. Then, because VIPER made the story difficult, asked for other choices.
- **Found:** the two PGDA layers overlapped. **Designed** the fix: a separate tab with one Sun map and one Earth map that move together. Result: the "Sun and Earth" tab (15:50).
- **Found:** the requirement lines repeated the limit and its default source. Result: shorter lines (15:43).

#### 15:56–16:50: Artemis IV story, search, landing window, Back
- Asked that the story finds the new place with the tool's own information (Sun and Earth directions, visibility maps, best points), not by browsing to another site.
- **Designed** a global place-name search (for example "Sea of Tranquility"). Result: the IAU/USGS Gazetteer search with 9,087 names (16:07).
- Asked which mission parameters to use.
- **Own test:** checked by eye when the Sun and Earth face Malapert again. Found about 10 February. Loaded the 5 best points: 4 of 5 passed all 3 requirements. Asked if this was the best method. This led to the **"Next landing window"** feature (16:31).
- **Found:** the events list showed only the next 3 events. Result: a full events list with filters (16:31).
- Asked for a backup slide deck in case the video was late (16:24).
- **Designed Back and Forward** so a random click cannot lose the user's work (16:50).
- Asked if the scenario meets the challenge criteria. Approved the new script ("same point, new date", then "same region, new point") and the planned CLPS sites (17:04).

#### 17:25–19:06: logo, slides, compliance
- **Logo iterations:**
  - a common centre for the three bodies
  - sizes: Moon smaller than Earth, Earth smaller than the Sun
  - "less toony", with no glare
  - then back to the original design
  - the mark changed to "AI-generated image", made smaller and put inside the logo
  - Earth and the Sun more hidden behind the Moon
- **Logo placement:**
  - marked logo in the README
  - unmarked logo on the website, because the mark could not be read at small size
  - then the logo removed from the page header, with the favicon kept
- **Slides:**
  - the logo on slide 1, with no screenshot
  - screenshots of the objects of interest, or a small full screenshot with a zoomed callout
  - the tagline about the problem: power and communication
- Registered the website with FortiGuard and submitted the review.
- Raised a cookie concern. Result: a privacy note (no cookies, no tracking, local storage only) (18:13).
- **Found:** the video script had no overview of the tool. Result: a script with the tool description (18:22).
- **Found:** that script dropped the site comparison. Result: the comparison scene put back (18:25).
- **Found:** the comparison mode had no verdict and no mission requirements. Result: both added (18:26).
- **Found:** the comparison images had no Sun and Earth directions. Result: arrows added (18:46).
- **Restructured the deck** (18:44):
  - the summary already explains the purpose
  - the data sources go into the workflow slides
  - the problem slide gives the scenario
- **Decision:** use the slides as the demo, because time was short and there was a lot of content.
- **Found:** Claude removed the favicon by mistake. Result: favicon restored (19:00).

#### 19:06–21:09: the final deck
- **Defined the story:** an assumed Artemis IV site and date (Malapert, 10 Jan 2028). The launch window slips to 22 Jan, and a new site check is needed, with the risks and effort from the challenge text.
- **Defined the order:**
  1. two slides on how the tool works, with the Verdict, mission requirements and best points
  2. one slide on the slip: 3 of 3 becomes 1 of 3
  3. one slide on the options found by the tool
- Asked to mark the Artemis IV point as an assumption, because NASA has not chosen a site.
- Asked for:
  - screenshots of the Time and period and Point panels, with a smaller site map
  - the non-comparison view for 22 Jan, with the next-landing-window suggestion
  - a note that the steps were repeated, saved and compared
  - two sites only in the comparison (Malapert on 3 Feb and de Gerlache Rim), with the reason for de Gerlache Rim
- **Found two wrong texts in the software** from the slides:
  - "the window closes 1 day after the start" (wrong)
  - "it opens 12 d 20 h after the start" (unclear)
  - Result: clearer landing window text (19:56).
- Rewrote the next steps: whole-region analysis, and rover routes between safe havens (VIPER).
- **Edited the slide text line by line:**
  - slide 1: "…both, for the duration of your mission?"
  - slide 2: the power, relay and "costly new check" wording
  - slide 6: "(a relay may be needed)"
  - slide 7: the next steps
- **Found:** the sentence "A later landing does not get sunlight…" implied that no later window exists. Result: sentence removed from the software (21:00).
- Asked for the final screenshot to show the globe, the Sun and Earth view and the Details tab, zoomed in so the text can be read.
- Approved the deck: "Love the current version" (21:09). PDF in the repository (21:10).

#### 21:12–22:52: submission
- Made a Google Slides version of the deck.
- **Summary field:**
  - asked for a draft of 50–200 words
  - wrote an own version and asked for a review
  - submitted the own text
- **Project details field:**
  - wrote the text, using the draft as input
  - asked for a revision
  - corrected two claims:
    - "more detailed view" means high-resolution imagery
    - the phone parts were removed, because the phone layout was clumsy
  - the result is the wording "a basic phone layout"
- Asked an agent to check the user guide, the help tooltips and the repository documents against the current tool (21:22–21:26).
- **Data fields:**
  - "Wait, we used all of this?"
  - "We don't have to add the programming languages/libraries." Asked for a check of the Space Apps rules.
  - The list can be short: "SPICE toolkit is enough without mentioning the kernels."
  - The NASA resource is the **GSFC Planetary Geodesy Data Archive** (PGDA), not the product titles.
  - Checked the Space Apps GitHub discussions about NASA data.
  - **Moon Trek, not JAXA:** "We did not use JAXA's data source, we used Moon Trek." Result: Kaguya credited inside the Moon Trek entry.
  - **Papers:** the papers were not accessible. Then: "Why did you mention the papers if we didn't use them?"
  - "Please double check every single resource we have and make sure we have used them." Result: unused entries removed (22:34).
  - **Mazarico 2011:** asked what it was used for and for the PGDA link that asks for the citation. Then: "This will be very confusing to anyone who reads Mazarico on the website." Result: the website names the PGDA maps, and the citation is only in the guide credits, with an explanation (22:42).
  - **Dependencies:** asked if transitive dependencies are included, and if @types/three is needed. Result: the direct dependencies, @types/three and the TypeScript compiler listed (22:34, 22:47).
  - Grouped the Google Cloud entries into one "Google Cloud" entry.
- **Submitted the project** (about 22:52).

#### 22:52–23:28: after submission
- Asked for an AI usage note, then stopped that request.
- Asked for a link to the GitHub project on the website. Result: links on the main page and in the guide (22:57).
- Asked to center the logo in the README (23:06).
- Asked for the remaining TODO items, and for the slides to be updated in the Claude deck and in the PDF. Approved a new Point panel screenshot (23:09–23:12).
- Asked which view is better for slide 3 (site map, or the Sun and Earth view). Decision: keep the site map.

## Work done by the owner outside Claude Code

- Registered for NASA Space Apps 2026, Local Event London, and checked the approved status.
- Installed and authenticated the GitHub CLI, `uv` and `gcloud`.
- Claimed the Global Offers: Google Cloud credit and the domain.
- Claimed lunarsite.select (a Global Offer), verified the domain and added the DNS records.
- Registered the website with FortiGuard.
- Made the Google Slides version of the deck.
- Wrote and submitted the summary and project details texts.
- Entered the data lists in the form, with the Google Cloud entries grouped.
- Completed the submission form and submitted the project.

## Errors and weak output that the owner stopped

| What the owner found | What changed |
|---|---|
| A separate "Mission" section | The time box with a duration became the mission period |
| A saved search needed two clicks to load | Fixed, and the camera waits for the new period |
| The sky plot was crowded for long periods | Time window with a brush strip |
| Two PGDA layers overlapped | Separate, synchronised Sun and Earth maps |
| The requirement lines repeated the limit | Shorter lines |
| The events list showed only 3 events | Full events list with filters |
| The comparison had no verdict, requirements, or Sun/Earth directions | All three added |
| The demo script had no overview, then no comparison | Both added |
| Wrong and unclear landing window texts | Texts corrected, misleading sentence removed |
| The favicon was removed by mistake | Favicon restored |
| Data entries that the project did not use | Every entry checked, unused ones removed |
| JAXA listed as a separate resource | Credited inside Moon Trek |
| A paper citation on the website that users cannot follow | Plain source name on the website, citation in the guide |
| Draft texts that overstated the phone layout | "A basic phone layout" |

## Main decisions by the owner

| Area | Decision |
|---|---|
| Inputs | Site (lat/lon + radius), datetime, observer height |
| Time | One datetime in the core, spans in the application, then start + duration as the mission period |
| Globe | North pole up, all three bodies visible, over-the-shoulder view, no camera move on a click |
| Imagery | High-resolution zoom so users see the site |
| Comparison | Saved searches compared side by side, with images, verdicts and requirements |
| Safety of work | Back and Forward |
| Scope | Site radius and region analysis as stretch goals, no export increment |
| Licence | Apache 2.0 |
| Name and domain | lunarsite.select |
| Demo | Artemis IV assumed slip story, 7 slides instead of a video |
| AI transparency | AI-generated logo marked, AI assistance noted in the app, README and deck |
| References | Only resources really used, named as the resources the user can open |

## Short descriptions for later use

**One sentence:**
Solo developer of lunarsite.select (NASA Space Apps 2026). Designed the product, directed AI coding agents (Claude Code), tested and corrected their output, ran the cloud, domain and compliance set-up, and wrote and submitted the final materials.

**One paragraph:**
In about 32 hours (including one night), the owner built lunarsite.select alone, with Claude Code as the coding assistant. The owner set the inputs and the mission model, designed the main features (comparison, Sun and Earth maps, next landing window, place search, Back and Forward), and ran the work as parallel agent workstreams with small visible increments. The owner tested the live tool and found more than ten bugs and wrong texts. The owner did the Google Cloud, domain, DNS and FortiGuard work, wrote the Artemis IV demo story and the slide text, checked that every listed data source was really used, and submitted the project before the deadline.
