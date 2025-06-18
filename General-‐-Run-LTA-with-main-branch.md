# IMS-Bio2Core-Facility

This project performs lipidomics data analysis using Principal Component Analysis (PCA) and Hierarchical Clustering.

## Setup

### Prerequisites

- Python 3.10 or higher
- `pip` (Python package installer)

### Installation

1. **Clone the repository:**

   If you do **NOT** have git installed or you don't know what is it, please download the lta from [source](https://github.com/Selok/lta.git).
   ```markdown
   1. Click on the green button "Code"
   2. Download zip
   3. After download, unzip it to the separate folder. Let's call it "lta" from now on.
   4. Inside the "lta" folder you should able to see several sub-folder and files. (README.md, poetry.lock, docs, etc.)
   5. open shell / command prompt go to the "lta" folder.
   ```

   otherwise use following command:
    ```sh
    git clone https://github.com/Selok/lta.git
    cd lta
    ```
   
2. **Create a virtual environment:**

    ```sh
    python[version] -m venv venv
    ```

3. **Activate the virtual environment:**

    - On Windows:

        ```sh
        .\venv\Scripts\activate
        ```

    - On macOS and Linux:

        ```sh
        source venv/bin/activate
        ```

4. **Install the required packages:**

    ```sh
    pip[version] install chardet
    pip[version] install poetry
    # if poetry install fail, run following command
    poetry install
    ```

### Running the Analysis

1. **Download run.py:**

    Download run.py from [here](https://github.com/Selok/lta/wiki/run.py-%E2%80%90-for-master) and put it under your current directory.

2. **Run the analysis:**

    ```sh
    python run.py
    ```