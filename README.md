# SEC Common Stock Shares Outstanding Viewer

This is a single-file responsive HTML application built with Tailwind CSS that displays the maximum and minimum common stock shares outstanding for a given SEC CIK (Central Index Key) since the fiscal year 2020.

## Features

*   **Dynamic Data Fetching**: Retrieves financial data directly from the SEC EDGAR API.
*   **Responsive Design**: Utilizes Tailwind CSS for a mobile-first, responsive user interface.
*   **Configurable CIK**: Easily switch between different companies by modifying the URL.
*   **Clear Data Presentation**: Highlights maximum and minimum share values and their corresponding fiscal years.

## Getting Started

### Prerequisites

To run this application, you only need a modern web browser.

### Installation

1.  Save the `index.html` file to your local machine.
2.  Open the `index.html` file in your web browser.

## Usage

By default, the application loads data for **Alexandria Real Estate Equities (CIK: 0001035443)**.

To view data for a different company, append `?CIK=` followed by the 10-digit CIK to the URL in your browser's address bar.

**Example:**

To view data for Apple Inc. (CIK: 0000320193):

`file:///path/to/your/index.html?CIK=0000320193`

(Replace `file:///path/to/your/index.html` with the actual path to your saved `index.html` file.)

### Important Notes on Data Fetching:

*   **User-Agent**: The SEC requests that programs accessing their API use a descriptive `User-Agent` header. While this is primarily for server-side requests, and client-side JavaScript `fetch` generally cannot override the browser's `User-Agent`, this application adheres to the spirit of the guidance by explicitly setting `Accept: application/json`.
*   **CORS**: When running `index.html` directly from your local file system (`file://` protocol) or from a different domain, your browser's Cross-Origin Resource Sharing (CORS) policy might prevent direct `fetch` requests to `https://data.sec.gov`. If you encounter CORS errors, you may need to:
    *   Serve the `index.html` file from a web server (e.g., using `python -m http.server` or a simple Node.js server).
    *   Use a browser extension that disables CORS for local development (not recommended for general browsing).
    *   Utilize a proxy server (as mentioned in the original prompt, e.g., AIPipe or a custom one) to forward requests to the SEC API.

## Project Structure

*   `index.html`: The main single-file HTML application.
*   `README.md`: This file.
*   `LICENSE`: The MIT License for this project.
*   `uid.txt`: An attachment provided as-is, not explicitly rendered in `index.html` as its purpose for rendering was not specified for a `.txt` file.

## Technologies Used

*   **HTML5**
*   **Tailwind CSS** (via CDN)
*   **JavaScript (ES6+)**

## License

This project is licensed under the MIT License - see the `LICENSE` file for details.
