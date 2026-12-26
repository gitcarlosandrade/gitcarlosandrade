# Biblioteca Infantil

An online library of activities for adults to do with children aged 3 to 14, away from screens. It is live, in Portuguese, at [sitelessa.vercel.app](https://sitelessa.vercel.app). I built it with Next.js, TypeScript and PostgreSQL.

<p>
<img src="images/biblioteca-home.jpg" width="270" alt="Home page of the site on a phone, in Portuguese">
<img src="images/biblioteca-summary.jpg" width="270" alt="The summary that opens each activity: what the child will do, what it develops, the materials and the adult's part">
<img src="images/biblioteca-list.jpg" width="270" alt="The list of activities, with the age group and the time each one takes">
</p>

- **My role:** all the engineering, from the data model to deployment
- **Curator:** Alessandra Marcicano, a teacher, who decides what gets published
- **First version:** two weeks, in November 2026
- **Hosting:** Vercel, Neon and Cloudflare R2

## The problem

Parents want something good to do with their children, but at the end of the day they have little energy left to plan it. So each activity opens with a summary meant to be read in ten seconds.

There were two of us, and no budget for fixed costs.

## What I built

- **A public library.** Visitors search and filter by age, school subject and type of content. No account is needed.
- **A page for each activity,** with the steps, a checklist of materials, questions to talk about afterwards and an A4 PDF to print.
- **An admin panel.** The curator writes, publishes and archives content without touching code. Only an administrator can delete content for good or manage users.

## Three decisions

### One table for every type of content

An activity, a book and a film share a title, an age group and a status, but each also has fields of its own. I compared three designs: one table per type, one wide table with many empty columns, and one table that keeps the shared fields as columns and the rest as JSON.

I chose the third. One query loads the whole library, and a new type of content needs no migration. The cost is that the database does not check what is inside the JSON, so that work moves to the API.

### Cached pages, updated when content changes

At first, the home page ran six database queries for every visitor. A busy day could have exhausted the database.

Now the public pages come from a cache that is renewed every hour. When the curator publishes something, the API also refreshes the affected pages right away. The home page needs one query each time it is rebuilt, however many people visit. If someone turns the cache off on a public page, a test fails.

### Search in the browser, for now

I had planned full-text search in PostgreSQL. With 25 items, the browser already has the whole list and can filter it without another request, so I have not built the database search. It becomes the next step when the catalog is too large to send to the browser.

## The bug that changed the design

The first versions kept a copy of the film list in the code, as a safety net for when the database failed. Then all the films were turned off in the admin panel, and they stayed on the site.

The database had answered correctly, with zero films. The code took "zero" to mean "failed" and showed the old copy.

Fixing that condition was easy. The bigger change was to remove the safety net from production. The public pages now read only from the database, and an empty list means an empty list. Saving follows the same rule: if the database does not confirm a change, the panel says it was not saved.

## How I check it

- 441 automated tests run before each deployment, and a failure stops it.
- After each deployment, a script requests the main pages and fails if one returns an error or has lost its cache.
- I worked with AI coding agents, and I reviewed and tested what they produced.

## Where it stands

The library has 20 family activities and 5 school exercises. The sections for books and films exist, but they are empty for now. It is too early for audience numbers.

[Back to my profile](https://github.com/gitcarlosandrade)
