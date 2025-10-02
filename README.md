# Python Job Market Analysis from python.org

This project is a complete web scraping and data analysis pipeline focused on the Python job market. It extracts job postings from the official `python.org/jobs` page, cleans the collected data, and performs an analysis to identify the most in-demand skills and roles.

Before scraping, the project respects the website's `robots.txt` file, which permits scraping the `/jobs/` directory.

## Key Features

-   **Web Scraping:** Extracts job data (Title, Company, Location, Skills, Post Date) using `requests` and `BeautifulSoup`.
-   **Data Cleaning:** Processes and cleans raw text data using `pandas`, including separating city and country information.
-   **Skill Frequency Analysis:** Identifies the top 15 most frequently mentioned skills and roles across all job listings.
-   **Geographic Skill Analysis:** A bonus analysis that visualizes the top 5 most common skills for each city using `seaborn`.
-   **Data Visualization:** Creates clear and insightful bar charts and categorical plots with `seaborn` and `matplotlib`.

## Technologies Used

-   Python
-   Requests
-   BeautifulSoup4
-   Pandas
-   Seaborn
-   Matplotlib
-   Jupyter Notebook

## Analysis & Visualizations

The project generates several key insights through data visualization:

1.  **Top 15 Most In-Demand Skills:** A horizontal bar chart showing the most frequently required skills/roles across all scraped job postings. This gives a high-level view of what employers are looking for.
2.  **Job Postings by Country:** A count plot illustrating the distribution of job opportunities across different countries.
3.  **Top 5 Skills by City (Bonus):** A series of faceted bar charts, with each chart representing a city and displaying its top 5 most sought-after Python skills. This provides a granular, location-based view of the job market.

## Setup and Usage

To run this project on your local machine, follow these steps:

**1. Clone the repository:**
```bash
git clone [https://github.com/AdamAtito/Python-Job-Scraper-and-Analyzer.git](https://github.com/AdamAtito/Python-Job-Scraper-and-Analyzer.git)
cd Your-Repo-Name
```

**2. Create and activate a virtual environment (recommended):**
```bash
python -m venv venv
source venv/bin/activate  # On Windows, use `venv\Scripts\activate`
```

**3. Install the required libraries:**
Create a file named `requirements.txt` and add the following lines to it:
```
pandas
requests
beautifulsoup4
seaborn
matplotlib
jupyter
```
Then, run the following command to install them:
```bash
pip install -r requirements.txt
```

**4. Run the Jupyter Notebook:**
Launch the notebook to see the full scraping and analysis process.
```bash
jupyter notebook test.ipynb
```

## Project Structure
```
├── test.ipynb                # The main Jupyter Notebook containing all the code.
├── Python_Jobs.csv           # The output CSV file with the scraped job data.
└── README.md                 # This README file.
```
