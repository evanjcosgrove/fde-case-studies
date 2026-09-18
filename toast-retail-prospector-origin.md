# Retail Prospector

I built Retail Prospector while working as a Retail Account Executive at Toast. I wanted to spend less time prospecting and manually entering data into Salesforce, and more time consulting local businesses about how we could help them grow. In my Brooklyn territory, that meant understanding how each business operated and where Toast could help with the challenges its owner was facing.

My experience in the territory shaped the application. I built a Gemini-based workflow that discovers businesses, applies our qualification rules, researches their operations, and prepares an initial pitch. The results come together in a prospect list and map, with a CSV export for Salesforce. My Brooklyn retail team adopted it for their own neighborhood research and outreach preparation.

![Retail Prospector showing a Brooklyn map with three prospect pins beside the matching business research](./assets/retail-prospector/map-and-prospects.png)

<p align="center"><sub>A preview of the generalized application, with fictional sample businesses shown in the prospect list and on the map.</sub></p>

## Research shaped by the territory

A deli could have both restaurant and retail characteristics. Finding it on a map was straightforward; deciding whether it belonged in our prospecting list required the territory knowledge I used in my own work. I translated those distinctions into a tag registry and validation logic, so the agents could apply our category rules as they researched each business.

The cloud pipeline divides discovery among three category-specific agents, using Google Search and Maps grounding to find candidates. Qualified businesses receive further research into contact information, customer reviews, and possible point-of-sale competitors, alongside a draft pitch. I wanted to open a record and have enough context to begin thinking about the business itself, rather than start another round of searching.

The outreach material follows from that research. A retailer's category, existing systems, and customer reviews can give me different ways into a conversation. Keeping those details beside the proposed pitch lets me consider what I would actually want to ask the owner. For a store with a rotating product range, that might mean a question about stock counts or reordering. The pitch is a starting point for the conversation I would have with the owner.

## Making it useful to the team

Salesforce API access wasn't available, so I built around the CSV import we already used. We could review a neighborhood's results, choose the businesses we wanted to pursue, and import their records instead of entering the same details by hand. I wanted the research and data entry to take up less of the time we could spend working with business owners.

Saved research runs let us return to a neighborhood later. The prospect list keeps qualification, contact details, and outreach material together, while the map connects those records to storefronts. In a walking territory, I wanted to see which businesses were near one another and decide where to spend my time. The same research could support planning a route, preparing a conversation, or assembling the next Salesforce import.

## How the research runs

The three cloud agents run in parallel. Each discovers candidates, removes duplicates within its results, checks the category rules, and enriches the qualified records. After the agents finish, a second deduplication pass handles overlap between their results. The combined output feeds the prospect list, map, and CSV export.

```mermaid
flowchart LR
    area[ZIP code] --> agents[Three category agents]
    agents --> research[Discover, validate and enrich]
    research --> merge[Combine and deduplicate]
    merge --> results[Prospect list, map and CSV]
```

I added progress reporting so we could follow the research as it ran, and retry handling for Gemini rate limits. Individual enrichment failures could be handled without discarding an entire neighborhood's results. Those details mattered when using the application for my own research: I needed to understand what was happening during a longer run and retain useful work when one part of the process failed.

## Team use

My team adopted Retail Prospector for neighborhood research, qualification, outreach preparation, and bringing records into Salesforce. Building something I also used gave me a direct connection to the decisions behind it. I was working with the same territory rules as my colleagues and using the research to prepare for conversations about where Toast could help a local business grow.

The original repository is private. I'm happy to walk through the application and the decisions behind it.

[Get in touch](mailto:evanjcosgrove@gmail.com) · [More case studies](./README.md)
