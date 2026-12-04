# Book Web Scrape

A small Python script that collects book listings from [books.toscrape.com](https://books.toscrape.com/) and saves them as a CSV file. Built by [hmzsrx](https://github.com/hmzsrx).

## About this tool

### What is it?

Book Web Scrape is a command-line scraper. In one run it downloads the first page of books.toscrape.com, reads every book card on that page, and collects the title, star rating, price, stock status, and cover-image path. It prints the results as a table and writes them to `book_data.csv`.

It is a compact example of the requests → BeautifulSoup → pandas pipeline, useful when you need a small book dataset or a working starting point for your own scraper.

### Who it's for

- Beginners learning web scraping with Python, requests, and BeautifulSoup.
- Developers who want a sample book catalogue dataset in CSV form.
- Anyone looking for a minimal scraping script to adapt to another site.

### What it can do today

| Capability | Example |
|---|---|
| Scrape the homepage catalogue | Fetch https://books.toscrape.com/ and parse the 20 books shown there |
| Extract book details | Collect each book's title, star rating, price, stock status, and cover-image path |
| Show the collected data | Print the full table in the terminal |
| Save the data | Write `book_data.csv` to the directory the script is run from |

The scraper reads only the first page (20 books). It does not follow pagination, retry failed requests, or accept a different URL as input.

## How it works

1. The script sends a single GET request to `https://books.toscrape.com/` with a browser-style `User-Agent` header.
2. The response HTML is parsed with BeautifulSoup using the `lxml` parser.
3. Every book card on the page — `li` elements with the site's product-card classes — is selected.
4. For each card, the script reads the title, the star-rating class, the price, the availability text, and the first cover image's `src`.
5. The five lists are combined into a pandas DataFrame, printed to the terminal, and written to `book_data.csv` without a row index.

```mermaid
flowchart TD
    A[Start the script] --> B[Request books.toscrape.com with a User-Agent header]
    B --> C[Parse the HTML with BeautifulSoup and lxml]
    C --> D[Select all 20 book cards]
    D --> E[Extract title, rating, price, stock and image path]
    E --> F[Build a pandas DataFrame]
    F --> G[Print the table in the terminal]
    G --> H[Write book_data.csv to the current directory]
```

## Tools available

| Tool / Component | What it does |
|---|---|
| `requests` | Downloads the catalogue page from books.toscrape.com. |
| `BeautifulSoup` (`bs4`) | Parses the HTML and locates book cards and their fields. |
| `lxml` | HTML parser used by BeautifulSoup. |
| `pandas` | Builds the results table, prints it, and exports the CSV. |
| books.toscrape.com | Public demo book catalogue that supplies the data. |

## Try it

### Prerequisites

- Python 3 (verified with Python 3.12.10 on Windows 10).
- `pip` and an internet connection.
- Git, if you want to clone the repository.

The script needs no API keys, environment variables, database, or other configuration.

### Setup and run

```bash
git clone https://github.com/hmzsrx/book-web-scrape.git
cd book-web-scrape

python -m venv .venv
.venv\Scripts\Activate.ps1        # Windows PowerShell
# source .venv/bin/activate       # macOS / Linux

pip install -r requirment.txt
python src/app/main.py
```

The dependency file is named `requirment.txt` in this repository, so use that exact spelling.

The script prints the table and creates `book_data.csv` **in the directory you run it from**. Running it from the project root as shown places the file at `./book_data.csv`. The copy at `src/book_data.csv` is sample output from an earlier run and is kept in the repository only as an example.

A generated row looks like this:

```csv
name,ratig,price,stock,image
A Light in the ...,Three,51.77,In stock,media/cache/2c/da/2cdad67c44b002e7ead0cc35693c0e8b.jpg
```

- `ratig` is the current spelling of the rating column in the script's output.
- `price` is a number without the currency symbol.
- `image` is a relative path on books.toscrape.com, not a full URL.

There is no server or port to open; output goes to the terminal and the CSV file.

### Docker

`src/app/dockerfile` describes a container that runs `python main.py` after installing from `requirment.txt`. It assumes both files sit at the root of the build context. In the current layout `main.py` is in `src/app/` while `requirment.txt` is at the repository root, so the build does not work as-is. The Docker setup needs the files aligned, or the Dockerfile adjusted, before it can be used; treat this path as unconfirmed.

## Project layout

```text
book-web-scrape/
├── src/
│   ├── app/
│   │   ├── dockerfile
│   │   └── main.py
│   └── book_data.csv
├── requirment.txt
├── .gitignore
└── README.md
```

| Path | Responsibility |
|---|---|
| `src/app/main.py` | The complete scraper: fetch, parse, extract, print, and export. |
| `src/app/dockerfile` | Container definition for running the script (see the Docker note above). |
| `src/book_data.csv` | Sample output from a previous run: 20 books with five columns. |
| `requirment.txt` | Python dependencies, spelled this way in the repository. |
| `.gitignore` | Git ignore rules. |
| `README.md` | This documentation. |

Generated files such as `book_data.csv` (when you run the script) and virtual environments are not part of the source.

## Built with

Python · requests · BeautifulSoup (bs4) · lxml · pandas
