# Car Data Scraper for Cars24


## 📖 Overview

This project is a Python-based web scraper designed to extract used car data from the [Cars24](https://www.cars24.com/) website. It specifically targets listings for used Hyundai cars in Mumbai, collects detailed information for each listing, cleans the data, and saves it into a structured CSV file. Finally, it generates basic data visualizations to provide initial insights.

The script uses **Selenium** to handle dynamic web content, such as infinite scrolling, and **Pandas** for data manipulation and storage.

## ✨ Features

-   **Dynamic Scrolling:** Intelligently scrolls through the listings page to load all available cars.
-   **Data Extraction:** Scrapes key details for each car, including:
    -   Car Name & Year of Manufacture
    -   Kilometers Driven
    -   Number of Previous Owners
    -   Transmission & Fuel Type
    -   Price
    -   Location (hardcoded as Mumbai)
-   **Data Cleaning:** Processes and cleans raw scraped data into a usable format (e.g., converting "₹4.15 lakh" to `415000`).
-   **CSV Export:** Saves the final, cleaned dataset to a `cars_data.csv` file.
-   **Data Visualization:** Creates and displays three plots to analyze the data:
    1.  Average Car Price by Year.
    2.  Mileage vs. Price.
    3.  Number of Cars Listed by Year.

## 🛠️ Libraries & Tools Used

-   **Selenium:** For browser automation and handling JavaScript-rendered content.
-   **BeautifulSoup4:** For parsing HTML (used alongside Selenium).
-   **Pandas:** For data structuring, cleaning, and exporting to CSV.
-   **Matplotlib:** For generating data visualizations.
-   **WebDriver Manager:** To manage the browser driver.
-   **Jupyter Notebook / Google Colab:** As the development environment.

## ⚙️ Setup and Installation

To run this script on your local machine, follow these steps:

1.  **Clone the repository (or download the files):**
    ```bash
    git clone [https://your-repository-url.git](https://your-repository-url.git)
    cd your-repository-directory
    ```

2.  **Create a virtual environment (recommended):**
    ```bash
    python -m venv venv
    source venv/bin/activate  # On Windows, use `venv\Scripts\activate`
    ```

3.  **Install the required libraries:**
    A `requirements.txt` file should be created with the following content:
    ```
    selenium
    beautifulsoup4
    pandas
    webdriver-manager
    lxml
    matplotlib
    ```
    Install them using pip:
    ```bash
    pip install -r requirements.txt
    ```

4.  **Run the Notebook:**
    Launch Jupyter Notebook and open the `.ipynb` file.
    ```bash
    jupyter notebook Team_B__WebScraping (1).ipynb
    ```
    *Note: The notebook was originally run in an environment like Google Colab, which uses `!apt-get` to install Chromium drivers. On a local machine, `webdriver-manager` should handle the driver setup automatically.*

## 🚀 How It Works

The scraping process is divided into several key stages:

1.  **Initialization:** A Selenium WebDriver instance is set up with options to run in headless mode (without a visible browser window).
2.  **Link Collection:** The script navigates to the target URL for Hyundai cars in Mumbai. It then repeatedly scrolls down the page, waiting for new car listings to load dynamically. Once no new listings appear after several attempts, it collects the unique URL for each car card.
3.  **Detailed Data Scraping:** The script iterates through each collected car URL. On each individual car page, it locates and extracts the specific data points (price, km driven, owner, etc.) using their CSS selectors.
4.  **Data Structuring:** The scraped information for each car is stored in a dictionary, which is then appended to a list. This list of dictionaries is used to create a Pandas DataFrame.
5.  **Cleaning and Formatting:** Helper functions are applied to the DataFrame columns to clean the data:
    -   **Price:** Removes currency symbols (₹), text ("lakh"), and converts the value to an integer (e.g., `415000`).
    -   **Km Driven:** Removes " km" and commas, then converts to an integer.
    -   **No: of Owners:** Extracts the numerical digit (e.g., "1st owner" becomes `1`).
6.  **Export & Visualize:** The final cleaned DataFrame is saved as `cars_data.csv`. The script then uses Matplotlib to generate and display the analytical plots.

## 📊 Output

The primary output is the **`cars_data.csv`** file with the following columns:

| location | Year of Manufacture | Car Name                           | Km Driven | No: of Owners | Transmission | Fuel Type | Price  |
| :------- | :------------------ | :--------------------------------- | :-------- | :------------ | :----------- | :-------- | :----- |
| Mumbai   | 2016                | Hyundai Elite i20 SPORTZ 1.2       | 45863     | 1             | Manual       | Petrol    | 415000 |
| Mumbai   | 2012                | Hyundai Verna FLUIDIC 1.4 VTVT     | 64578     | 1             | Manual       | Petrol    | 303000 |
| Mumbai   | 2019                | Hyundai Xcent SX 1.2               | 130689    | 3             | Manual       | CNG       | 399000 |

Additionally, three plots are generated to visualize trends in the scraped data.

---
