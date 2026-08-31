# Smart-Ecommerce

Welcome to **Smart-Ecommerce**! This is a responsive, feature-rich, and beautifully designed e-commerce template built using HTML, CSS, JavaScript, and Bootstrap 5. It includes both a customer-facing storefront and an admin dashboard.

## Features

### Customer Storefront
*   **Responsive Design:** Fully mobile-friendly layout that adapts to any screen size.
*   **Hero Section & Categories:** Engaging landing page with a hero banner and shop-by-category sections.
*   **Product Listings:** Detailed product pages with grid layouts.
*   **Product Details:** Individual product detail views.
*   **Shopping Cart:** A cart page layout with dynamic item summaries.
*   **User Authentication:** Login and Signup pages for user access.
*   **Company Pages:** About Us and Contact Us pages included.
*   **Sticky Navigation:** Navbar that stays visible during scrolling.

### Admin Dashboard
*   **Dashboard Overview:** Main summary view with quick stats.
*   **Product Management:** Interface to view, add, and manage products.
*   **User Management:** Interface to list and add new users/admins.
*   **Settings:** Admin settings interface.
*   **Admin Authentication:** Secure login page for the admin panel.

## Technologies Used

*   **HTML5**
*   **CSS3** (Custom styling and FontAwesome for icons)
*   **JavaScript** (Vanilla JS for interactive components)
*   **Bootstrap 5** (For responsive grid system and pre-built UI components)

## Folder Structure

```text
├── admin/                  # Admin Dashboard files
│   ├── css/                # Admin-specific CSS styles
│   ├── js/                 # Admin-specific JavaScript
│   ├── add-user.html       # Add user form
│   ├── dashboard.html      # Main admin dashboard
│   ├── login.html          # Admin login page
│   ├── products.html       # Product management
│   ├── settings.html       # Admin settings
│   └── users.html          # User management
├── css/                    # Main application CSS
├── images/                 # Image assets (hero, products, categories)
├── js/                     # Main application JavaScript
├── pages/                  # Customer-facing storefront pages
│   ├── about.html          # About Us
│   ├── auth.html           # Login/Signup
│   ├── cart.html           # Shopping Cart
│   ├── contact-us.html     # Contact Us
│   ├── product-detail.html # Single product details
│   └── products.html       # Product listing
└── index.html              # Main landing page
```

## Note on Architecture & Dependencies

*   **Backend:** This project is a **static frontend-only template**. It does not have a backend, server-side language, or database included.
*   **Dependencies:** No package manager (like npm, pip, or composer) is used. There is no need to install dependencies.
*   **Environment Variables:** Since there is no backend or build process, this project does not use `.env` files.
*   **Payments / Stripe:** There are no actual payment gateway integrations. Any mention of "stripe" in the source code refers strictly to Bootstrap's styling class for tables (`table-striped`), not the Stripe payment processor.

## Getting Started

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/raufkali/Smart-Ecommerce.git
    ```
2.  **Navigate to the project directory:**
    ```bash
    cd Smart-Ecommerce
    ```
3.  **Run the application:**
    Simply open the `index.html` file in your preferred web browser. No local server or build tools are required as it's a static site.
4.  **Access Admin Dashboard:**
    Open `admin/login.html` (or `admin/dashboard.html` for direct access to the dashboard template) in your browser.

## Customization

*   **Styling:** You can modify the main styles by editing `css/style.css` and the admin styles in `admin/css/style.css` or `admin/settings.css`.
*   **Images:** Replace the placeholder images in the `images/` folder with your own product and branding assets.
*   **Content:** Edit the HTML files directly to update product details, company information, and other static content.

## Contributing

Contributions are welcome! If you find a bug or have a feature request, please open an issue. If you'd like to contribute code:

1.  Fork the repository.
2.  Create a new branch (`git checkout -b feature/AmazingFeature`).
3.  Commit your changes (`git commit -m 'Add some AmazingFeature'`).
4.  Push to the branch (`git push origin feature/AmazingFeature`).
5.  Open a Pull Request.

## License

This project is open-source and available under the MIT License.
