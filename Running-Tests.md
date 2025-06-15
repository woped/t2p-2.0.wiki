
```markdown
#### **3. Running Tests**

**Description**: This page explains how to run unit tests and check code coverage.

**Content**:
- **Run All Tests**:
  ```bash
  python -m unittest discover -s app/unittest -p "*.py"
  ```
  - `-s app/unittest`: Specifies the directory containing the test files.
  - `-p "*.py"`: Ensures all Python files in the directory are included.

- **View Coverage Report**:
  ```bash
  coverage run -m unittest discover -s app/unittest -p "*.py"
  coverage report -m
  ```

- **Generate HTML Coverage Report**:
  ```bash
  coverage html
  ```
```
