# CMP 262 Text Mining Mini Project

**50 points**

Chapter 9 covers files and exceptions. Chapter 13 uses Twitter to introduce collecting and analyzing text. In this project, you will apply that analysis workflow to a local book excerpt.

## Project requirements

1. Download a **Plain Text UTF-8** edition from [Project Gutenberg](https://www.gutenberg.org/ebooks/). Save 500–1,000 words from one chapter or story as `excerpt.txt` alongside your notebook. Omit the contents page and Project Gutenberg notices. Record the book title, author, section, and source URL. You may use [The Adventures of Sherlock Holmes](https://www.gutenberg.org/ebooks/1661).
2. Read the excerpt using `with open(..., encoding="utf-8")`. Catch `FileNotFoundError` and display a useful message naming the missing file. Skip analysis and report writing for any run where reading fails.
3. Convert the text to lowercase and tokenize it into words. Exclude punctuation and numbers. You may keep apostrophes within words if your tokenization supports them. Calculate the total and unique word counts **before** removing stop words. Use a short stop-word list and report the five most frequent remaining words with their counts, or all remaining words if there are fewer than five.
4. Write `analysis_report.json` using `json.dump()`. Reopen it using `json.load()` and display the top words from the reloaded report.
5. In a Markdown cell, write 3–5 sentences describing one pattern, explaining how your stop words affected the results, and identifying a limit of drawing conclusions from one excerpt.

## JSON fields

| Field | Contents |
| --- | --- |
| `title`, `author`, `section`, `source_url` | Text identifying the source |
| `total_words`, `unique_words` | Integer counts before stop-word filtering |
| `top_words` | Up to five objects, each with a `word` and an integer `count` |

## Testing

- Try the input “Data, data! Python and files.” It has 5 total words and 4 unique words. With only “and” removed, the counts are data (2), python (1), and files (1). Ties may appear in either order.
- With `excerpt.txt` present, restart the kernel and run all cells. Check that the displayed results match the reloaded JSON.
- Temporarily use `missing.txt` as the input. Verify that the notebook displays the missing-file message and skips analysis and report writing for that run. Record what happened, then restore `excerpt.txt`, restart the kernel, run all cells, and save the successful output.

## Rubric

| Criterion | Points |
| --- | ---: |
| Source selection and citation | 10 |
| File reading and missing-file handling | 10 |
| Cleaning and accurate word counts | 15 |
| JSON export and reload | 10 |
| Testing and interpretation | 5 |
| **Total** | **50** |
