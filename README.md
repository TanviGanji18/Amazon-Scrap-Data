# Amazon Laptop Web Scraping & Analysis

## 📌 Project Description

This project scrapes **laptop product information from Amazon search results** and performs basic data analysis using Python and Pandas.

The notebook extracts product data such as title, price, rating, brand and specifications (RAM/Storage) and converts it into a structured dataset for analysis.

The purpose of this project is to practice:

* Web Scraping
* Data Cleaning
* Pandas Data Analysis
* Real‑world dataset creation

---

## 🧰 Technologies Used

* Python
* requests
* BeautifulSoup (bs4)
* pandas
* re (regular expressions)
* Jupyter Notebook

---

## 📂 Files in Repository

```
Amazon-Laptop-Analysis/
│
├── Web_Scaping_Amazon.ipynb   # Main notebook (scraping + analysis)
├── README.md                  # Documentation
```

---

## 🔎 What the Script Does

1. Sends request to Amazon search page (Laptop category)
2. Extracts product blocks from HTML
3. Collects data fields:

   * Product Title
   * Price
   * Rating
   * Brand
   * RAM
   * Storage
4. Stores data into Pandas DataFrame
5. Exports dataset to CSV
6. Performs basic analysis

---

## ▶️ How to Run

### Step 1 — Install libraries

```bash
pip install requests beautifulsoup4 pandas
```

### Step 2 — Run Notebook

```bash
jupyter notebook
```

Open:

```
Web_Scaping_Amazon.ipynb
```

Run all cells sequentially.

After execution, **laptops.csv** will be created automatically.

---

## 📊 Analysis Performed

* Cleaning missing values
* Converting price column to numeric
* Identifying brand distribution
* Checking rating patterns

---

## ⚠️ Disclaimer

This project is created only for educational learning purposes. The website structure may change and scraping should respect Amazon terms of service.

---

## 👩‍💻 Author

Tanvi Ganji
