# Sprint 1
**Clicking on the title of the user story will bring you to the associated issue**
***
## [""Creating an Account"](https://github.com/Johnny-Aldeb/Delivery-System/issues/1)

**As a new user**,  
**I want** to be able to create an account,  
**So that I can** access the application with my own credentials and select between account types.

### Description

Implement a form for creating an account. The form should be accessible via the route `/create-account` and should include the following fields and features:

- **Form Title**: "Create Account"
- **Account Type Toggle**: A toggle button to select between "Driver" and "Customer."
- **Form Fields**:
  - **First Name**: Required field.
  - **Last Name**: Required field.
  - **Enter Email**: Required field, must be a valid email address.
  - **Enter Password**: Required field.
  - **Confirm Password**: Required field, must match the password.

Validation should be applied upon selecting and leaving each text field. If validation fails, appropriate error messages should be displayed. Upon successful form submission, the user should be redirected to the homepage. Additionally, there should be a cancel button that clears the form when pressed.

### Acceptance Criteria

1. The `/create-account` route should render a form with the title "Create Account."
2. The form includes a toggle button for selecting between "Driver" and "Customer."
3. The form fields include First Name, Last Name, Email, Password, and Confirm Password.
4. Validation is applied upon selecting and leaving each text field, with appropriate error messages displayed for validation failures.
5. On successful form submission, the user is redirected to the homepage.
6. There is a cancel button that clears the form when pressed.

### Requirements

- **Route**:
  - The form should be accessible via the `/create-account` route.
- **Form Title**:
  - The form should be titled "Create Account."
- **Account Type Toggle**:
  - Must allow selection between "Driver" and "Customer."
- **Form Fields**:
  - Must include First Name, Last Name, Email, Password, and Confirm Password.
  - Each field must be validated according to the specified schema.
- **Validation**:
  - Must ensure required fields are completed.
  - Must validate email format.
  - Must confirm that the password and confirm password fields match.
  - Validation should occur upon field selection and when leaving the field.
  - **Validation Messages**:
    - Required fields: `'Required'`
    - Invalid email format: `'Invalid email'`
    - Passwords do not match: `'Passwords must match'`
- **Submission**:
  - On successful validation, the user is redirected to the homepage.
- **Cancel Button**:
  - Must clear all form fields when pressed.

### Tasks

1. Create a route for `/create-account`.
2. Develop a form with the title "Create Account."
3. Implement a toggle button for selecting between "Driver" and "Customer."
4. Develop form fields for First Name, Last Name, Email, Password, and Confirm Password.
5. Integrate validation for form fields using the provided validation messages.
6. Implement validation that triggers upon selecting and leaving each text field.
7. Implement error message display for validation failures.
8. Implement form submission logic to redirect to the homepage.
9. Add a cancel button to the form that clears all form fields when pressed.

### Manual Tests

- **Test 1**: Navigate to `/create-account`, ensure the form title is "Create Account" and the toggle button for account type is present.
- **Test 2**: Attempt to submit the form with missing or invalid data and verify appropriate error messages are shown.
- **Test 3**: Fill out the form correctly and submit it, verifying that the user is redirected to the homepage.
- **Test 4**: Press the cancel button and verify that all form fields are cleared.

### Unit Tests
-  N/A

***
## ["Sign in"](https://github.com/Johnny-Aldeb/Delivery-System/issues/2)

**As a new user**,  
**I want** to be able to create an account,  
**So that I can** access the application with my own credentials and select between account types.

### Description

Implement a form for creating an account. The form should be accessible via the route `/create-account` and should include the following fields and features:

- **Form Title**: "Create Account"
- **Account Type Toggle**: A toggle button to select between "Driver" and "Customer."
- **Form Fields**:
  - **First Name**: Required field.
  - **Last Name**: Required field.
  - **Enter Email**: Required field, must be a valid email address.
  - **Enter Password**: Required field.
  - **Confirm Password**: Required field, must match the password.

Validation should be applied upon selecting and leaving each text field. If validation fails, appropriate error messages should be displayed. Upon successful form submission, the user should be redirected to the homepage. Additionally, there should be a cancel button that clears the form when pressed.

### Acceptance Criteria

1. The `/create-account` route should render a form with the title "Create Account."
2. The form includes a toggle button for selecting between "Driver" and "Customer."
3. The form fields include First Name, Last Name, Email, Password, and Confirm Password.
4. Validation is applied upon selecting and leaving each text field, with appropriate error messages displayed for validation failures.
5. On successful form submission, the user is redirected to the homepage.
6. There is a cancel button that clears the form when pressed.

### Requirements

- **Route**:
  - The form should be accessible via the `/create-account` route.
- **Form Title**:
  - The form should be titled "Create Account."
- **Account Type Toggle**:
  - Must allow selection between "Driver" and "Customer."
- **Form Fields**:
  - Must include First Name, Last Name, Email, Password, and Confirm Password.
  - Each field must be validated according to the specified schema.
- **Validation**:
  - Must ensure required fields are completed.
  - Must validate email format.
  - Must confirm that the password and confirm password fields match.
  - Validation should occur upon field selection and when leaving the field.
  - **Validation Messages**:
    - Required fields: `'Required'`
    - Invalid email format: `'Invalid email'`
    - Passwords do not match: `'Passwords must match'`
- **Submission**:
  - On successful validation, the user is redirected to the homepage.
- **Cancel Button**:
  - Must clear all form fields when pressed.

### Tasks

1. Create a route for `/create-account`.
2. Develop a form with the title "Create Account."
3. Implement a toggle button for selecting between "Driver" and "Customer."
4. Develop form fields for First Name, Last Name, Email, Password, and Confirm Password.
5. Integrate validation for form fields using the provided validation messages.
6. Implement validation that triggers upon selecting and leaving each text field.
7. Implement error message display for validation failures.
8. Implement form submission logic to redirect to the homepage.
9. Add a cancel button to the form that clears all form fields when pressed.

### Manual Tests

- **Test 1**: Navigate to `/create-account`, ensure the form title is "Create Account" and the toggle button for account type is present.
- **Test 2**: Attempt to submit the form with missing or invalid data and verify appropriate error messages are shown.
- **Test 3**: Fill out the form correctly and submit it, verifying that the user is redirected to the homepage.
- **Test 4**: Press the cancel button and verify that all form fields are cleared.

### Unit Tests
-  N/A

