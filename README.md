# oddball-code-challenge-repo-1756383912030-bergman-full-stack-engineer

```markdown
# Coding Challenge

## Problem Description
Hello Josh! In this coding challenge, you will be tasked with developing a simple form that captures user data and validates the input before submission. As a Full Stack Engineer, you will be required to demonstrate your knowledge of front-end technologies (React) and back-end technologies (Ruby on Rails). Your implementation should follow the design principles and best practices outlined in the job description, including accessibility standards and performance considerations.

You will create a form that collects the following user information:
- Name
- Email
- Age
- Address

The form should display validation messages for the following cases:
- The Name field should not be empty.
- The Email field should contain a valid email format.
- The Age field should be a number between 1 and 120.
- The Address field should not be empty.

Once the form is submitted successfully, the data should be sent to a Rails backend API, which you will also implement. The API should handle the incoming data and respond with a success message. 

## Requirements
- Create a front-end application using React.
- Implement a form with the fields mentioned above.
- Validate the input on the front-end before submission.
- Create a Ruby on Rails API to receive the form data.
- Ensure that the API responds with appropriate success or error messages.
- Follow accessibility best practices (WCAG, Section 508).
- Use Git for version control.

## Technical Specifications
- Use React for the front-end.
- Use Ruby on Rails for the back-end API.
- Use JSON for data exchange between the front-end and back-end.
- You may utilize any CSS framework for styling the form (e.g., Bootstrap, Material-UI).
- Ensure that the code is clean, well-structured, and tested.

## Evaluation Criteria
- Correctness of the implemented form validation.
- Proper communication between the front-end and back-end.
- Code quality and adherence to best practices.
- Accessibility considerations in the form design.
- Efficient use of React and Rails features.

## Submission Instructions
1. Fork this repository (provide a link to the repo).
2. Create your implementation in a new branch.
3. Ensure your project is runnable with a README file that includes instructions on how to set up and run both the front-end and back-end.
4. Submit a pull request when you are ready for review.

## Starter Code
Here are some starter files with intentional bugs for you to work with. Please find and fix the bugs as you implement your solution.

### `Form.js` (React Component)
```javascript
import React, { useState } from 'react';

const Form = () => {
    const [name, setName] = useState('');
    const [email, setEmail] = useState('');
    const [age, setAge] = useState('');
    const [address, setAddress] = useState('');
    const [errorMessage, setErrorMessage] = useState('');

    const validateForm = () => {
        if (name === '') {
            setErrorMessage('Name cannot be empty.');
            return false;
        }
        if (!email.includes('@')) {
            setErrorMessage('Email is not valid.');
            return false;
        }
        if (age < 1 || age > 120) {
            setErrorMessage('Age must be between 1 and 120.');
            return false;
        }
        if (address === '') {
            setErrorMessage('Address cannot be empty.');
            return false;
        }
        return true;
    };

    const handleSubmit = async (e) => {
        e.preventDefault();
        if (!validateForm()) return;

        // Send data to the backend
        const response = await fetch('/api/submit', {
            method: 'POST',
            body: JSON.stringify({ name, email, age, address }),
            headers: { 'Content-Type': 'application/json' }
        });

        const data = await response.json();
        if (data.success) {
            alert('Form submitted successfully!');
        } else {
            setErrorMessage(data.message);
        }
    };

    return (
        <form onSubmit={handleSubmit}>
            <input type="text" value={name} onChange={(e) => setName(e.target.value)} placeholder="Name" />
            <input type="text" value={email} onChange={(e) => setEmail(e.target.value)} placeholder="Email" />
            <input type="number" value={age} onChange={(e) => setAge(e.target.value)} placeholder="Age" />
            <input type="text" value={address} onChange={(e) => setAddress(e.target.value)} placeholder="Address" />
            <button type="submit">Submit</button>
            {errorMessage && <div className="error">{errorMessage}</div>}
        </form>
    );
};

export default Form;
```

### `routes.rb` (Rails API Routes)
```ruby
Rails.application.routes.draw do
    post '/api/submit', to: 'forms#submit'
end
```

### `forms_controller.rb` (Rails Controller)
```ruby
class FormsController < ApplicationController
    def submit
        # Simulate form processing
        if params[:name].blank? || params[:email].blank? || params[:age].blank? || params[:address].blank?
            render json: { success: false, message: 'All fields are required.' }, status: :unprocessable_entity
        else
            render json: { success: true, message: 'Form submitted successfully.' }
        end
    end
end
```

Good luck, Josh! We look forward to seeing your solution.
```