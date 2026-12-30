# Python Interview Questions

Simple answers for a junior data engineer interview, based on practice projects and training in progress. Practice speaking the "Say this" lines out loud, then understand the Hindi meaning.

### Q1. What is the difference between list, tuple, set and dict in Python?
**Say this:** "A list is ordered and we can change it. A tuple is ordered but we cannot change it. A set keeps only unique values and has no order. A dict stores key and value pairs, like name and age."
**Matlab (Hindi):** List badal sakte hain, tuple nahi badal sakte. Set me duplicate nahi rehta. Dict me key-value jodi hoti hai, jaise naam aur umar.
**Example:**
```python
names = ["Asha", "Rahul"]        # list
point = (10, 20)                 # tuple
cities = {"Pune", "Pune", "Delhi"}  # set -> only Pune, Delhi
person = {"name": "Asha", "age": 25}  # dict
```

### Q2. How do you read a file in Python?
**Say this:** "I use the with open statement to read a file. It closes the file automatically after the work is done. For data work, I mostly read CSV files line by line, or with pandas."
**Matlab (Hindi):** File padhne ke liye `with open` use karte hain. Kaam khatam hote hi file khud band ho jati hai, isliye ye safe hai.
**Example:**
```python
with open("data.csv", "r", encoding="utf-8") as f:
    for line in f:
        print(line.strip())
```

### Q3. How do you get data from an API using requests?
**Say this:** "I use the requests library to call an API URL. First I check the status code, 200 means success. Then I convert the response to JSON and take the fields I need. In my practice project, I fetched live data from a public API in this way."
**Matlab (Hindi):** API se data lene ke liye requests library se URL call karte hain. Status 200 matlab success. Phir JSON data se chahiye wale fields nikalte hain.
**Example:**
```python
import requests

response = requests.get("https://api.example.com/data", timeout=10)
if response.status_code == 200:
    data = response.json()
    print(data)
```
**Follow-up trap:** Always use a `timeout`, otherwise your program can wait forever if the API does not reply.

### Q4. How do you handle errors with try and except?
**Say this:** "I put risky code inside try, for example reading a file or calling an API. If an error comes, except handles it and the program does not crash. I also log or print the error so I can understand the problem."
**Matlab (Hindi):** Jo code fail ho sakta hai use try me rakhte hain. Error aaye to except use sambhal leta hai aur program crash nahi hota.
**Example:**
```python
try:
    with open("data.csv", "r", encoding="utf-8") as f:
        content = f.read()
except FileNotFoundError:
    print("File not found. Please check the file path.")
```

### Q5. What is pandas and where do you use it?
**Say this:** "Pandas is a Python library for working with table data, like rows and columns. I use it in practice to read CSV files, clean missing values, filter rows and group data. It is very useful before loading data into a database."
**Matlab (Hindi):** Pandas table wale data ke liye library hai. CSV padhna, safai karna, filter aur group karna — ye sab pandas se asaan hota hai.
**Example:**
```python
import pandas as pd

df = pd.read_csv("sales.csv")
df = df.dropna()
print(df.groupby("city")["amount"].sum())
```
**Follow-up trap:** Be honest about your level — say you are learning pandas through practice projects, not production work.

### Q6. What is a virtual environment? How do you install packages?
**Say this:** "A virtual environment is a separate space for one project's Python packages. It stops package versions of different projects from mixing. I create it with python minus m venv, activate it, and install packages with pip."
**Matlab (Hindi):** Virtual environment har project ke liye alag jagah hai, taaki ek project ke packages dusre ko kharab na karein. Package `pip install` se lagta hai.
**Example:**
```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# Mac/Linux: source .venv/bin/activate
pip install requests pandas
```

### Q7. What is a list comprehension?
**Say this:** "A list comprehension makes a new list in one short line. It can also filter items with if. I use it for small, simple loops because the code is short and easy to read."
**Matlab (Hindi):** List comprehension ek line me nayi list banata hai. Chhote loop ke liye code chhota aur saaf rehta hai.
**Example:**
```python
squares = [x * x for x in range(5) if x % 2 == 0]
# Result: [0, 4, 16]
```

### Q8. Why is Python used in data engineering?
**Say this:** "Python is simple to read and write, so data work becomes faster to build. It has good libraries like pandas and requests for files, APIs and databases. It also connects easily with tools for scheduling and cloud. That is why I am learning Python with SQL for data engineering."
**Matlab (Hindi):** Python asaan hai aur iski libraries data ke kaam ke liye bahut achhi hain. File, API aur database — sab se connect ho jata hai. Isliye data engineering me Python zyada use hota hai.
**Follow-up trap:** If they ask about your experience, be honest: technical support background, data engineering training in progress, and Python practice projects — no production claim.
