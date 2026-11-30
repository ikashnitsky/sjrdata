# SCImago Country Rank

SCImago Country Rank for all papers indexed by Scopus in 1996–2025.
Calculations for the whole period.

## Usage

``` r
sjr_countries_total
```

## Format

A tibble with 243 rows and 9 variables:

- rank:

  Rank of the country in a given year.

- country:

  Name of country.

- region:

  Region of the world.

- documents:

  Number of documents published during the selected year. It is usually
  called the country's scientific output.

- citable_documents:

  Selected year citable documents. Exclusively articles, reviews and
  conference papers are considered.

- citations:

  Number of citations by the documents published during the source year,
  –i.e. citations in years X, X+1, X+2, X+3... to documents published
  during year X. When referred to the period 1996-2025, all published
  documents during this period are considered.

- self_citations:

  Country self-citations. Number of self-citations of all dates received
  by the documents published during the source year, –i.e.
  self-citations in years X, X+1, X+2, X+3... to documents published
  during year X. When referred to the period 1996-2025, all published
  documents during this period are considered.

- citations_per_document:

  Average citations per document published during the source year, –i.e.
  citations in years X, X+1, X+2, X+3... to documents published during
  year X. When referred to the period 1996-2025, all published documents
  during this period are considered.

- h_index:

  Hirsch index of the country's scientific output. The h index expresses
  the journal's number of articles (h) that have received at least h
  citations. It quantifies both journal scientific productivity and
  scientific impact and it is also applicable to scientists, countries,
  etc. (\[see H-index Wikipedia
  definition\](http://en.wikipedia.org/wiki/Hirsch_number)).

## Source

SCImago, (n.d.). SJR — SCImago Journal & Country Rank \[Portal\].
Retrieved 2026-06-05, from http://www.scimagojr.com
<https://www.scimagojr.com/countryrank.php>
