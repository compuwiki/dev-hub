# Practice Index

Problems to solve and progress tracking.

> **This folder is a template.** Copy [`_template.md`](_template.md) to start a new problem entry.
> Everything you create here is **private by default** (gitignored). To publish a solution, move the file into [`shared/`](shared/).

---

## Tracking

Your own problem log. Add a row when you start something, update it when you finish.

| # | Title             | Topic                       | Difficulty | Platform        | Status  | Date       |
|---|-------------------|-----------------------------|------------|-----------------|---------|------------|
| — | *(example)* Two-sum | Algorithms / Arrays       | Easy       | LeetCode        | Done    | 2026-05-17 |

**Status values:** `Pending` · `In progress` · `Done` · `Revisit`

---

## Problem Bank

Problems to pick from when you don't know what to practice. Cross-domain — pick whatever you haven't touched in a while.

### HTML & CSS
- Build a navigation bar (with hover states)
- Recreate a UI card from a screenshot
- Create a responsive 2-column layout with Grid
- Style a form with validation states

### JavaScript / TypeScript
- FizzBuzz
- Reverse a string without `.reverse()`
- Find duplicates in an array
- Debounce / throttle from scratch
- Fetch data from [JSONPlaceholder](https://jsonplaceholder.typicode.com/) and render a list
- Implement a tiny `EventEmitter`

### Algorithms (any language)
- Two-sum, valid parentheses, longest substring without repeating chars (LeetCode easy)
- Binary search by hand, then test edges (empty, single, duplicates)
- Reverse a linked list iteratively *and* recursively
- BFS / DFS on a small graph you draw on paper first
- Hand-write quicksort or mergesort once — never copy it again

### CLI & scripting
- Bash/PowerShell script: rename every file in a folder by a pattern
- One-liner to find the 10 largest files under a directory
- `jq` pipeline that turns an API response into a CSV
- `grep | awk | sort | uniq -c | sort -rn` to count log occurrences
- Cron/systemd timer that runs a tiny housekeeping job

### Systems / networking
- Use `curl -v` to make an HTTPS request and explain every line of the handshake
- Set up a local nginx reverse-proxying a Node/Python app
- Open `tcpdump` while doing a `git push` and identify the SYN/SYN-ACK/ACK
- Use `dig +trace` to walk a domain from the root nameservers down
- SSH local-forward a remote DB port and connect from your machine

### Data
- Read a CSV with awk and emit a sum/avg per group
- Same task in Python with the standard library only (no pandas)
- Write a SQL query with a window function (`ROW_NUMBER`, `LAG`)
- Round-trip JSON ⇄ YAML ⇄ TOML with a tiny script

### Mini Projects
- Countdown timer
- Simple calculator
- Colour palette generator
- Markdown previewer (textarea → rendered HTML)
- Quiz app with score tracking
- CLI todo app that persists to a JSON file
- HTTP server in your weakest language (no framework)
- Tiny URL shortener (in-memory map is fine)

---

## How to add a completed challenge

1. Copy [`_template.md`](_template.md) → `practice/<short-name>.md` and fill it in.
2. Move it to `Done` in the tracking table and fill in the date.
3. Write one sentence in `notes/` about what changed in your mental model.
4. (Optional) To share publicly: move the file into [`shared/`](shared/) — that subfolder is tracked in git.
