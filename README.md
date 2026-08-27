# BMI-calculator
## Ex06 BMI Calculator
## Date: 27.8.26
## AIM
To develop a responsive and interactive Body Mass Index (BMI) Calculator using React that allows users to input their height and weight, and calculates their BMI to categorize their health status (e.g., Underweight, Normal, Overweight, Obese).

## DESIGN STEPS
STEP 1: Initialize React Project
Create a new React app using create-react-app.
Install React Router using:
npm install react-router-dom
STEP 2: Set Up Routing
Create routing structure with react-router-dom:

Home route (/) – Intro or Navigation
BMI Calculator route (/bmi)
Result route (/result)
STEP 3: Design the BMI Form Page
Create a form to accept Height (in cm or m) and Weight (in kg).
On form submit, navigate to the result page with entered values via URL query params or context/state.
STEP 4: Handle Input Validation
Check if height and weight are valid numbers.
Optionally, show error messages for invalid inputs.
STEP 5: Perform BMI Calculation
In the result component:
Extract height and weight from the route (URL or passed state).
Apply the BMI formula:
<img width="1047" height="355" alt="image" src="https://github.com/user-attachments/assets/bdaaac93-4aaf-40fc-aaaa-978a00f2f15e" />


Convert height from cm to m if needed.
STEP 6: Display Result
Show calculated BMI.
Show category based on BMI range:
Underweight, Normal, Overweight, Obese, etc.
STEP 7: Navigation Options
Provide a button to go back to the BMI form to calculate again.
STEP 8: Enhancements
Add styling using CSS or Tailwind.
## PROGRAM
# MAIN.JSX
```
import React from "react";
import ReactDOM from "react-dom/client";
import App from "./App.jsx";
import "./App.css";

ReactDOM.createRoot(document.getElementById("root")).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);
```
# APP.JSX
```
import { useState } from "react";
import "./App.css";

function App() {
  const [height, setHeight] = useState("");
  const [weight, setWeight] = useState("");
  const [bmi, setBmi] = useState("");
  const [category, setCategory] = useState("");

  function calculateBMI() {
    if (height === "" || weight === "") {
      alert("Please enter height and weight");
      return;
    }

    const heightMeter = Number(height) / 100;
    const weightKg = Number(weight);

    const result = weightKg / (heightMeter * heightMeter);

    setBmi(result.toFixed(2));

    if (result < 18.5) {
      setCategory("Underweight");
    } else if (result < 25) {
      setCategory("Normal Weight");
    } else if (result < 30) {
      setCategory("Overweight");
    } else {
      setCategory("Obese");
    }
  }

  function reset() {
    setHeight("");
    setWeight("");
    setBmi("");
    setCategory("");
  }

  return (
    <div className="page">

      <header>
        <h2>BMI Calculator</h2>
        <p>Health & Wellness</p>
      </header>

      <main>
        <div className="left">
          <p className="small-title">HEALTH • FITNESS • WELLNESS</p>

          <h1>
            Know Your
            <br />
            <span>Body Mass Index</span>
          </h1>

          <p className="description">
            Calculate your Body Mass Index easily by entering
            your height and weight.
          </p>
        </div>

        <div className="calculator">

          <h2>BMI Calculator</h2>
          <p>Enter your details</p>

          <label>Height</label>

          <div className="input-box">
            <input
              type="number"
              placeholder="Enter height"
              value={height}
              onChange={(e) => setHeight(e.target.value)}
            />
            <span>cm</span>
          </div>

          <label>Weight</label>

          <div className="input-box">
            <input
              type="number"
              placeholder="Enter weight"
              value={weight}
              onChange={(e) => setWeight(e.target.value)}
            />
            <span>kg</span>
          </div>

          <div className="buttons">
            <button onClick={calculateBMI}>
              Calculate BMI
            </button>

            <button className="reset" onClick={reset}>
              Reset
            </button>
          </div>

          {bmi && (
            <div className="result">
              <p>Your BMI</p>
              <h1>{bmi}</h1>
              <h3>{category}</h3>
            </div>
          )}

        </div>
      </main>

      <section className="categories">

        <h2>BMI Categories</h2>

        <div className="category-container">

          <div>
            <h3>Underweight</h3>
            <p>Below 18.5</p>
          </div>

          <div>
            <h3>Normal</h3>
            <p>18.5 - 24.9</p>
          </div>

          <div>
            <h3>Overweight</h3>
            <p>25 - 29.9</p>
          </div>

          <div>
            <h3>Obese</h3>
            <p>30 and above</p>
          </div>

        </div>

      </section>

      <footer>
        Name: <b>SHAIK SOPHIE FATIMA</b> |
        Register No: <b>212224043002</b>
      </footer>

    </div>
  );
}

export default App;
```
## OUTPUT
<img width="1920" height="1140" alt="image" src="https://github.com/user-attachments/assets/e92ef7b3-be46-4b2d-9914-0c590eff2fdf" />

## RESULT
The BMI Calculator successfully takes user input for height and weight, performs the BMI calculation in real-time using React state and event handling, and displays the BMI value along with the corresponding health category.
