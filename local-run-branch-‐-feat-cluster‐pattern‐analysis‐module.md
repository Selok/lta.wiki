# IMS-Bio2Core-Facility

This project performs lipidomics data analysis using Principal Component Analysis (PCA) and Hierarchical Clustering.

## Setup

### Prerequisites

- Python 3.10 or higher
- `pip` (Python package installer)

### Installation

1. **Clone the repository:**

    ```sh
    git clone https://github.com/Selok/lta.git
    cd lta
    git checkout feat/cluster-pattern-analysis-module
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
    pip install poetry
    # if poetry install fail, run following command
    # pip install chardet
    poetry install
    ```

### Running the Analysis

1. **Prepare your data:**

    Ensure your lipidomics data is in the file `output/switch_lipid_classes.csv`.

2. **Install run script dependency:**

    ```sh
    pip install matplotlib
    pip install adjustText
    ```

3. **Run the analysis:**

    ```sh
    python run.py
    ```