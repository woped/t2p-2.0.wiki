
---

### **Main Page: Overview**

#### **Welcome to the t2p-2.0 Wiki**

This wiki provides detailed documentation for the `t2p-2.0` project, including how to set up the application, available endpoints, and usage instructions.

---

### **Subpages**

#### **1. Getting Started**

**Description**: This page explains how to set up the application and get it running.

**Content**:
- **Prerequisites**:
  - Install Python 3.8+.
  - Install WSL (if on Windows) and Docker (optional).
- **Setup Instructions**:
  1. Clone the repository.
  2. Install the requirements:
     ```bash
     pip install -r requirements.txt
     ```
  3. Set the `TRANSFORMER_BASE_URL` in the `config.py` file to point to the transformer service. You can find the transformer service here: [WoPeD Model Transformer](https://github.com/woped/model-transformer).
  4. Run the application:
     ```bash
     python app.py
     ```
- **Docker Setup**:
  - Build and run the Docker container:
    ```bash
    docker build -t my_flask_app .
    docker run -p 4000:5000 my_flask_app
    ```

---

#### **2. Endpoints**

**Description**: This page lists all available endpoints and their functionality.

**Content**:
- **`/test_connection`**:
  - **Method**: `GET`
  - **Description**: Tests if the application is running.
  - **Response**: Returns `"Successful"` if the app is running correctly.

- **`/api_call`**:
  - **Method**: `POST`
  - **Description**: Processes textual information and converts it into BPMN or PNML format.
  - **Request Body**:
    ```json
    {
      "text": "Process description in string format",
      "api_key": "Your OpenAI API key"
    }
    ```
  - **Response**: Returns the processed BPMN/PNML data.

- **`/generate_BPMN`**:
  - **Method**: `POST`
  - **Description**: Converts textual process descriptions into BPMN format.

- **`/generate_PNML`**:
  - **Method**: `POST`
  - **Description**: Converts BPMN data into PNML format.

- **`/_/_/echo`**:
  - **Method**: `GET`
  - **Description**: Returns a simple success response for debugging purposes.

---

#### **3. Running Tests**

**Description**: This page explains how to run unit tests and check code coverage.

**Content**:
- **Run Tests**:
  ```bash
  coverage run -m unittest discover unittest
  ```
- **View Coverage Report**:
  ```bash
  coverage report -m
  ```
- **Generate HTML Coverage Report**:
  ```bash
  coverage html
  ```

---