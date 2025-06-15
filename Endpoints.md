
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
