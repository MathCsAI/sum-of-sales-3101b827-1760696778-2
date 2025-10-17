# Product Sales Dashboard

This is a simple, single-page web application built with vanilla HTML, CSS, and JavaScript, demonstrating a product sales dashboard. It uses Bootstrap for responsive design and styling, displaying a list of products with their individual sales amounts and a grand total of all sales.

## Features

*   **Product Sales Table:** Displays a clear, responsive table listing each product and its corresponding sales amount.
*   **Dynamic Total Sales:** Automatically calculates and displays the accurate grand total of all product sales.
*   **Vanilla Stack:** Built purely with HTML, CSS, and JavaScript, without any build tools or complex frameworks.
*   **Responsive Design:** Utilizes Bootstrap 5 for a mobile-first, responsive layout that looks good on various screen sizes.
*   **Loading & Error States:** Includes basic loading and error handling messages for a better user experience.
*   **Client-Side Functionality:** All data processing and rendering happens directly in the browser.

## Technologies Used

*   **HTML5:** For structuring the content.
*   **CSS3:** For basic styling, enhanced by Bootstrap.
*   **JavaScript (ES6+):** For all dynamic functionality, data handling, and DOM manipulation.
*   **Bootstrap 5:** Used via CDN for responsive layout, components (table, alerts), and professional styling.

## Installation

Since this is a client-side only application, there's no complex installation required.

1.  **Clone the repository (if applicable) or save the files:**
    If you received these files, ensure `index.html`, `README.md`, and `LICENSE` are in the same directory.
2.  **Open `index.html`:**
    Simply open the `index.html` file in your preferred web browser.

That's it! The application will load and run directly in your browser.

## Usage

Upon opening `index.html`, you will see:

1.  A "Product Sales Dashboard" title.
2.  A brief "Loading product sales data..." message (simulated for demonstration).
3.  A responsive table (`#product-sales`) populated with sample product sales data.
4.  A "Total Sales" section (`#total-sales-section`) displaying the sum of all sales, which is dynamically calculated and updated by JavaScript.

The application is static in terms of data input; the product sales data is hardcoded within the JavaScript for demonstration purposes.

## Code Structure

The entire application is contained within `index.html`:

*   **`<head>`:** Contains metadata, the page title, and the CDN link for Bootstrap CSS.
*   **`<style>`:** Embedded CSS for minor custom styling beyond Bootstrap defaults.
*   **`<body>`:**
    *   The main content structure, including the table with `id="product-sales"` and the total sales display with `id="total-sales"`.
    *   CDN link for Bootstrap JavaScript (placed at the end of the `<body>` for performance).
    *   Embedded JavaScript logic for data handling, table rendering, and total sales calculation (also placed at the end of the `<body>` to ensure the DOM is fully loaded before script execution).

The JavaScript code is commented to explain its functionality, including DOM manipulation, data processing, and error handling.

## License

This project is open-sourced under the MIT License. See the `LICENSE` file for more details.