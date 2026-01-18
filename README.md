# Selenium Tutorial

A beginner-friendly Jupyter notebook tutorial for web automation using Selenium WebDriver with Python.

## Overview

This tutorial covers the basics of Selenium WebDriver, including:

- **Installation**: Setting up Selenium and ChromeDriver
- **Navigation**: Opening URLs and navigating between pages
- **Element Location**: Finding elements by name, ID, class, and tag
- **Interaction**: Clicking buttons, typing in forms, and using keyboard keys
- **Pagination**: Navigating through paginated content

## Prerequisites

- Python 3.8+
- Google Chrome browser
- ChromeDriver (matching your Chrome version)

## Installation

1. **Install Python dependencies:**

```bash
pip install -r requirements.txt
```

2. **Install ChromeDriver:**

   - Check your Chrome version: Menu → Help → About Google Chrome
   - Download the matching driver from: https://googlechromelabs.github.io/chrome-for-testing/
   - Add the driver to your PATH or specify its location in the code

   Alternatively, use `webdriver-manager` for automatic driver management:
   ```bash
   pip install webdriver-manager
   ```

## Usage

1. Start Jupyter Notebook:
   ```bash
   jupyter notebook
   ```

2. Open `Selenium Tutorial.ipynb`

3. Run the cells sequentially

## Quick Start Example

```python
from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.common.keys import Keys
from selenium.webdriver.chrome.service import Service

# Initialize driver (with webdriver-manager)
from webdriver_manager.chrome import ChromeDriverManager
driver = webdriver.Chrome(service=Service(ChromeDriverManager().install()))

# Navigate to a URL
driver.get('https://www.google.com')

# Find an element and interact with it
search_box = driver.find_element(By.NAME, "q")
search_box.send_keys("Selenium Python")
search_box.send_keys(Keys.RETURN)

# Don't forget to close the driver when done
driver.quit()
```

## Element Locators

Selenium provides multiple ways to locate elements:

| Locator | Example |
|---------|---------|
| By ID | `driver.find_element(By.ID, "element_id")` |
| By Name | `driver.find_element(By.NAME, "element_name")` |
| By Class | `driver.find_element(By.CLASS_NAME, "class_name")` |
| By Tag | `driver.find_element(By.TAG_NAME, "div")` |
| By CSS Selector | `driver.find_element(By.CSS_SELECTOR, "div.class")` |
| By XPath | `driver.find_element(By.XPATH, "//div[@id='id']")` |

## Resources

- [Selenium Documentation](https://www.selenium.dev/documentation/)
- [Selenium Python Bindings](https://selenium-python.readthedocs.io/)
- [ChromeDriver Downloads](https://googlechromelabs.github.io/chrome-for-testing/)

## Note

> ⚠️ The notebook uses the legacy `find_element_by_*` methods for educational purposes. 
> In Selenium 4.0+, use `find_element(By.*, value)` instead as shown in the Quick Start example above.

## License

This tutorial is provided for educational purposes.
