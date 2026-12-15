# Books to Scrape → Supabase

A Python web scraper and Streamlit dashboard for collecting and exploring the educational catalog at [books.toscrape.com](https://books.toscrape.com/). Scraped records are saved to a Supabase `public.books` table.

## Purpose

This project collects a configurable number of books from Books to Scrape, stores their catalog details in Supabase, and provides a local web interface for browsing the saved records. It also includes a command-line workflow for running the scraper and checking the database connection.

## Data collection

The scraper sends HTTP GET requests to the Books to Scrape catalog. It parses the listing-page HTML with Beautiful Soup, follows pagination when needed, and extracts each book's title, price, availability, rating, product URL, and image URL. The default limit is 10 books per run; set a different limit with `--limit`.

## Data persistence

Book records are stored in the Supabase table `public.books`. The table also records the source URL and scrape timestamp. `source_url` is unique, and the scraper upserts by that field so repeated runs update existing records instead of making duplicates.

The supplied schema enables row-level security and gives the anonymous role read-only access. The Python scraper and Streamlit server use a separate service-role/secret key for writes. That key bypasses row-level security: keep it in the server's environment, never expose it to browser code, and never commit or share it.

## User interaction

The Streamlit dashboard lets someone:

- Set a scrape limit and scrape/save books.
- Browse saved books with their image, price, rating, and availability.
- Search by title, filter by minimum rating, and sort by title, price, or rating.
- Open a book's source page.

The command-line workflow can also check Supabase access, scrape the default 10 books, or scrape a chosen number.

## Dashboard preview

The screenshot below shows the dashboard populated with sample catalog records:

![Books to Scrape dashboard](./dashboard-preview-20261215.png)

## Setup

Requirements: Python 3.9 or later and a Supabase project.

1. From this directory, create and activate a virtual environment and install dependencies:

   ```sh
   python -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt
   ```

2. Copy the example configuration:

   ```sh
   cp .env.example .env
   ```

3. Edit `.env` with your Supabase URL, publishable key (or legacy anon key), and server-side write key:

   ```dotenv
   SUPABASE_URL=https://your-project-id.supabase.co
   SUPABASE_KEY=your-publishable-key
   SUPABASE_WRITE_KEY=your-server-side-secret-key
   ```

   Use a publishable/anon key for `SUPABASE_KEY` and a service-role/secret key for `SUPABASE_WRITE_KEY`. Keep `.env` private. The write key is only for the Python server and must never be exposed in a browser or committed to Git.
4. In your Supabase project's **SQL Editor**, run [`schema.sql`](./schema.sql). For an existing table, this replaces the previous anonymous write policy with read-only access; it does not change book rows. Confirm that `public.books` appears in **Table Editor**.
5. Verify anonymous read access:

   ```sh
   python scraper.py --check-connection
   ```

Scraping and saving books uses `SUPABASE_WRITE_KEY`; add it before using the CLI or dashboard's **Scrape and save** button.

### Run the scraper

Scrape and save up to 10 books:

```sh
python scraper.py
```

Choose another limit:

```sh
python scraper.py --limit 8
```

### Run the interface

```sh
streamlit run app.py
```

Open the local URL printed by Streamlit, usually `http://localhost:8501`. Leave the terminal running while you use the dashboard.

### Run tests

The unit tests use generated HTML and mocked Supabase calls; they do not scrape the website or require Supabase credentials:

```sh
python -m unittest discover -s tests -v
```

## Learning and approach

I worked on this project in VS Code, editing the Python scraper and dashboard, the SQL schema, and the setup instructions. I used the integrated terminal to install the packages, run the tests, and check the connection to Supabase. Having the code and terminal together made it easier to follow how a book goes from a page on the website, through the scraper, and into the dashboard.

I learned how to set up a Supabase project, find its URL and API keys, create the books table in the SQL Editor, and connect the Python app using a local `.env` file. I also learned that the key used for public reads is not the same as the more powerful key needed for writes, and that the write key should stay private and out of Git.

The website only gives me HTML to work with, so I had to figure out how to pick out each book's details, tidy up values like ratings and links, and follow the next-page link. I also learned to save each book using its source URL so that running the scraper again updates the same record instead of adding a duplicate.

## Limitations and external code

- The scraper depends on the current page structure of Books to Scrape; a site redesign could require selector changes.
- Each run collects only the requested number of books. The dashboard allows up to 100 per run and displays up to 1,000 records from Supabase.
- The dashboard is local and has no user accounts or per-user data separation. The database policy is intentionally permissive for this educational dataset.
- Supabase may pause a project after a period of inactivity. The dashboard cannot access its data while the project is paused; resume it in Supabase to restore access. A project left inactive may eventually be closed or removed under Supabase's policies.
- Supabase or the source website may be temporarily unavailable.
- No external code snippets are copied into the project. It uses the third-party Python packages listed in [`requirements.txt`](./requirements.txt); Books to Scrape is the source of the collected data.

## Publication audit

The project has been reviewed for public publication. The sanitized evidence is recorded in:

- [`AUDIT.md`](./AUDIT.md) for the initial findings, fixes, repeated review, validation evidence, and remaining live-system work

The audit checked tracked files, Git ignore rules, secrets and configuration examples, dependencies, documentation, database privileges, and unit tests. Confirmed repository issues were remediated where possible. Live Supabase migration and write verification remain separately disclosed because repository configuration cannot change or prove the hosted environment.
