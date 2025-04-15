This document outlines the design and implementation of an API client that retrieves paginated data from a web API. The solution includes error handling, retry mechanisms, and rate-limiting support to ensure reliable and efficient data retrieval. The retrieved data is stored in a structured JSON format.

---

## Problem Statement

1. **Build an API client**:
   - Iterate over a web API and retrieve paginated data.
2. **Error Handling and Retries**:
   - Implement mechanisms to handle API failures and retry requests.
3. **Rate Limiting**:
   - Support rate limiting to prevent overloading the API.
4. **Data Storage**:
   - Store the retrieved data in a structured format (JSON, CSV, or database).

---

## Use Case: Fetching GitHub Issues

### Overview
The selected use case involves fetching issues from a GitHub repository using the GitHub REST API. The API client retrieves all issues, including paginated data, and stores them in a JSON file. This use case demonstrates how to handle API rate limits, retries, and error scenarios effectively.

### Why GitHub Issues?
- GitHub provides a well-documented REST API with support for pagination and rate-limiting headers.
- Fetching issues is a common use case for monitoring project progress, tracking bugs, and generating reports.

---

## Implementation Details

### Key Features
1. **Pagination**:
   - The API client iterates over paginated responses using the `Link` header provided by GitHub.
2. **Error Handling and Retries**:
   - Handles HTTP errors gracefully and retries requests in case of transient failures.
3. **Rate Limiting**:
   - Detects when the API rate limit is reached and waits until the limit resets before continuing.
4. **Data Storage**:
   - Stores the retrieved issues in a structured JSON file (`github_issues.json`).

---

### API Client Code

The API client is implemented in Python. Below is an overview of the key components:

#### 1. **Environment Variables**
- The GitHub Personal Access Token (PAT) is securely loaded from the environment to authenticate API requests.

#### 2. **Pagination**
- The `Link` header in the API response is used to fetch the next page of results until all pages are retrieved.

#### 3. **Rate Limiting**
- The client checks the `X-RateLimit-Remaining` and `X-RateLimit-Reset` headers to detect when the rate limit is reached and waits until the reset time.

#### 4. **Error Handling**
- Implements retries for transient errors (e.g., network issues, HTTP 500 errors).
- Logs errors and retries after a delay.

#### 5. **Data Storage**
- The retrieved issues are saved in a JSON file (`github_issues.json`) for further processing or analysis.

---

### Code Walkthrough

#### Fetching Paginated Data
```python
def fetch_paginated_data(url):
    all_data = []
    while url:
        try:
            response = requests.get(url, headers=HEADERS)
            
            # Handle rate limiting
            if response.status_code == 403 and response.headers.get("X-RateLimit-Remaining") == "0":
                reset_time = int(response.headers["X-RateLimit-Reset"])
                wait_time = max(reset_time - int(time.time()), 0)
                print(f"⏳ Rate limit hit. Sleeping for {wait_time} seconds...")
                time.sleep(wait_time + 1)
                continue

            response.raise_for_status()
            data = response.json()
            all_data.extend(data)

            # GitHub pagination
            links = response.links
            url = links.get("next", {}).get("url")
        except requests.RequestException as e:
            print(f"⚠️ Error: {e}. Retrying in 5 seconds...")
            time.sleep(5)

    return all_data
```

#### Main Script
```python
if __name__ == "__main__":
    print("🔍 Fetching GitHub issues...")
    issues_url = f"{GITHUB_API_URL}/repos/{REPO}/issues?state=all&per_page=100"
    issues = fetch_paginated_data(issues_url)

    # Save to file
    with open(OUTPUT_FILE, "w") as f:
        json.dump(issues, f, indent=2)

    print(f"\n✅ Fetched {len(issues)} issues. Saved to {OUTPUT_FILE}")
```

---

## Workflow Integration

The API client is integrated into a GitHub Actions workflow (`api_client.yml`) to automate the process of fetching GitHub issues. The workflow performs the following steps:

1. **Checkout Repository**:
   - Fetches the latest code from the repository.
2. **Set Up Python**:
   - Installs the required Python version and dependencies.
3. **Run API Client**:
   - Executes the Python script to fetch issues from the GitHub repository.
4. **Store Data**:
   - Saves the retrieved issues as a JSON artifact for further use.

### Workflow File: `api_client.yml`
```yaml
name: API Client - Fetch GitHub Issues

on:
  workflow_dispatch:

env:
  GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}

jobs:
  fetch-issues:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.11'

      - name: Install dependencies
        run: pip install requests python-dotenv

      - name: Run issue fetcher script
        run: python api_client/api_client.py

      - name: Upload issue JSON as artifact
        uses: actions/upload-artifact@v4
        with:
          name: github-issues
          path: github_issues.json
```

---

## Key Features of the Solution

1. **Reliable Data Retrieval**:
   - Handles pagination, rate limits, and transient errors to ensure all data is retrieved.
2. **Secure Authentication**:
   - Uses a GitHub Personal Access Token (PAT) stored securely in environment variables.
3. **Automation**:
   - Integrated with GitHub Actions for automated execution and artifact storage.
4. **Structured Data Storage**:
   - Saves data in a JSON format for easy processing and analysis.
