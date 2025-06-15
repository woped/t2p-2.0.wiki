
**Description**: This page explains how to set up the application for Developement purposes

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
     or alternatively, while in the backend folder:

     ```bash
     flask run
     ```

- **Docker Setup (OPTIONAL)**:
  - Build and run the Docker container:
    ```bash
    docker build -t my_flask_app .
    docker run -p 4000:5000 my_flask_app
    ```
