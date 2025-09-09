# Hadoop MapReduce Word Count Project

## 📖 Project Overview
This project implements a classic **Word Count** program using the **Hadoop MapReduce** framework.  

The program processes a given text file, counts the occurrences of each word (with a length of three or more characters), and outputs the words with their corresponding frequencies in **descending order**.  

This serves as a practical exercise in creating, building, and deploying Java-based Hadoop MapReduce jobs.

---

## ⚙️ Approach and Implementation

The problem is solved by breaking it into three main components of a MapReduce job:

### 1. Mapper (`WordCountMapper.java`)
- **Input**: One line of the text file at a time (`LongWritable` key → line offset, `Text` value → line content).  
- **Processing**:
  - Convert line to `String` and tokenize using regex `[\\s\\p{Punct}]+`.  
  - Convert words to lowercase (case-insensitive).  
  - Filter out words shorter than 3 characters.  
- **Output**: Emits `(word, 1)` pairs (`Text`, `IntWritable`).  

---

### 2. Reducer (`WordCountReducer.java`)
- **Input**: A word (`Text`) and its list of counts (`Iterable<IntWritable>`).  
- **Processing**: Sum all the `1`s for a word.  
- **Output**: Emits `(word, total_count)`.  

---

### 3. Driver (`WordCountDriver.java`)
- **Configuration**:
  - Sets up the job configuration.
  - Specifies Mapper, Reducer, and Driver classes.
  - Defines input/output paths and key-value types.  
- **Execution**: Submits the job and waits for completion.  
- **Exit Code**: `0` (success), `1` (failure).  

---

### 🔄 Sorting by Frequency
To sort results in **descending order**:
1. **Job 1**: Performs word count (as above).  
2. **Job 2**:
   - **Mapper**: Swaps `(word, count)` → `(count, word)`.  
   - **Sort**: Hadoop’s default sort (ascending). Override with custom **descending comparator**.  
   - **Reducer**: Swaps back `(count, word)` → `(word, count)` for final output.  

---

## 🚀 Execution Steps

### 1. Build the Project
```bash
# Clone the repository
git clone <your-repository-url>
cd <your-repository-directory>

# Build the project with Maven
mvn clean package
````

➡️ This generates a JAR in `target/` (e.g., `wordcount-1.0-SNAPSHOT.jar`).

---

### 2. Run the MapReduce Job

Ensure Hadoop (cluster or Docker) is running, and copy your input file into **HDFS**:

```bash
# Create input directory in HDFS
hdfs dfs -mkdir -p /user/root/input

# Copy local file into HDFS
hdfs dfs -put input/your_input_file.txt /user/root/input

# Run the Hadoop job
hadoop jar target/wordcount-1.0-SNAPSHOT.jar com.yourpackage.WordCountDriver /user/root/input /user/root/output

# View results
hdfs dfs -cat /user/root/output/part-r-00000
```

📌 Replace `your_input_file.txt`, `wordcount-1.0-SNAPSHOT.jar`, and `com.yourpackage.WordCountDriver` with actual names.

---

## 🛠️ Challenges Faced & Solutions

* **Hadoop Setup in Docker**: Faced networking issues between containers, solved by fixing `docker-compose.yml` service names.
* **Sorting by Frequency**: Initially tried sorting in reducer (inefficient). Learned to chain a **second MapReduce job** with a custom comparator for descending order.

---

## 📂 Example Input & Output

### Input (`input.txt`)

```
Hello world of big data
Hello to the world of Hadoop
Hadoop is a powerful tool for big data processing
Hadoop is open source
```

### Output (`part-r-00000`)

```
hadoop      4
data        2
big         2
world       2
hello       2
powerful    1
processing  1
tool        1
for         1
open        1
source      1
```

---

## ✅ Summary

* Implemented **Hadoop MapReduce Word Count**.
* Applied **filtering, case normalization, and descending frequency sorting**.
* Built with **Java + Maven**, tested on **HDFS**.

---

