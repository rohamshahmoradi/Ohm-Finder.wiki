# Running the Project Locally

This guide provides detailed instructions for setting up and running the **Ohm Finder** project on your local machine. This is intended for users who wish to test, modify, or contribute to the application.

---

## 1. Prerequisites

Before you begin, ensure you have the following software installed on your system:

#### 1.1. Python
-   **Requirement:** Python 3.7 or newer.
-   **Check Installation:** Open your terminal or command prompt and run `python --version` or `python3 --version`.
-   **Download:** If you don't have Python, download it from [python.org](https://www.python.org/downloads/).

#### 1.2. Git
-   **Requirement:** Git is needed to clone the repository from GitHub.
-   **Check Installation:** Run `git --version` in your terminal.
-   **Download:** If you don't have Git, download it from [git-scm.com](https://git-scm.com/downloads).

#### 1.3. Graphviz
-   **Requirement:** This is a crucial system-level dependency required to render the circuit diagrams. It is **not** a Python package.
-   **Installation Instructions:**
    -   **Windows:**
        1.  Download the installer from the [official Graphviz download page](https://graphviz.org/download/).
        2.  Run the installer.
        3.  **Important:** Add the Graphviz `bin` folder to your system's `PATH` environment variable (e.g., `C:\Program Files\Graphviz\bin`).
    -   **macOS (using Homebrew):**
        ```bash
        brew install graphviz
        ```
    -   **Linux (Debian/Ubuntu):**
        ```bash
        sudo apt-get update
        sudo apt-get install graphviz -y
        ```

---

## 2. Installation and Setup

Follow these steps to get the project up and running.

#### Step 1: Clone the Repository
Open your terminal, navigate to the directory where you want to store the project, and run the following command:
```bash
git clone [https://github.com/rohamshahmoradi/Ohm-Finder.git](https://github.com/rohamshahmoradi/Ohm-Finder.git)
cd Ohm-Finder
```

#### Step 2: Create and Activate a Virtual Environment
It is highly recommended to use a virtual environment to manage project dependencies and avoid conflicts with other Python projects.

-   **Create the environment:**
    ```bash
    python -m venv venv
    ```
-   **Activate the environment:**
    -   On **Windows** (Command Prompt):
        ```cmd
        venv\Scripts\activate
        ```
    -   On **macOS and Linux** (Bash/Zsh):
        ```bash
        source venv/bin/activate
        ```
    _After activation, you should see `(venv)` at the beginning of your terminal prompt._

#### Step 3: Install Dependencies
With your virtual environment activated, install the required Python packages using the `requirements.txt` file:
```bash
pip install -r requirements.txt
```
The main dependency is `streamlit`.

---

## 3. Running the Application

Once the installation is complete, you can run the Streamlit application with a single command:

```bash
streamlit run app.py
```

This command will start a local web server, and the Ohm Finder application should automatically open in a new tab in your default web browser. The local URL is typically `http://localhost:8501`.

---

## 4. Troubleshooting

-   **Error: `Graphviz executable not found`**
    -   This means that Graphviz is either not installed or its `bin` directory is not in your system's `PATH`. Please double-check the installation steps in the **Prerequisites** section.

-   **Error: `command not found: streamlit`**
    -   This error usually means that your virtual environment is not activated. Please run the activation command from Step 2 again.
