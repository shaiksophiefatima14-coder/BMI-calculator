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
# APP.JSX
```
import { useState } from "react";
import "./App.css";

function App() {
  const [height, setHeight] = useState("");
  const [weight, setWeight] = useState("");
  const [bmi, setBmi] = useState(null);
  const [category, setCategory] = useState("");

  const calculateBMI = () => {
    if (!height || !weight) {
      alert("Please enter your height and weight.");
      return;
    }

    const heightInMeters = height / 100;
    const bmiResult = weight / (heightInMeters * heightInMeters);

    setBmi(bmiResult.toFixed(2));

    if (bmiResult < 18.5) {
      setCategory("Underweight");
    } else if (bmiResult < 25) {
      setCategory("Normal Weight");
    } else if (bmiResult < 30) {
      setCategory("Overweight");
    } else {
      setCategory("Obese");
    }
  };

  const resetCalculator = () => {
    setHeight("");
    setWeight("");
    setBmi(null);
    setCategory("");
  };

  return (
    <div className="app">

      {/* Header */}
      <header className="header">
        <h1>BMI Calculator</h1>
        <p>Calculate your Body Mass Index</p>
      </header>

      {/* Main Content */}
      <main className="container">

        {/* Calculator */}
        <section className="calculator-card">

          <h2>Calculate Your BMI</h2>

          <div className="input-group">
            <label>Height (cm)</label>

            <input
              type="number"
              placeholder="Enter your height"
              value={height}
              onChange={(e) => setHeight(e.target.value)}
            />
          </div>

          <div className="input-group">
            <label>Weight (kg)</label>

            <input
              type="number"
              placeholder="Enter your weight"
              value={weight}
              onChange={(e) => setWeight(e.target.value)}
            />
          </div>

          <div className="button-group">

            <button
              className="calculate-btn"
              onClick={calculateBMI}
            >
              Calculate BMI
            </button>

            <button
              className="reset-btn"
              onClick={resetCalculator}
            >
              Reset
            </button>

          </div>

          {/* Result */}
          {bmi && (
            <div className="result">

              <h3>Your BMI</h3>

              <div className="bmi-value">
                {bmi}
              </div>

              <p>{category}</p>

            </div>
          )}

        </section>

        {/* BMI Categories */}
        <section className="info-card">

          <h2>BMI Categories</h2>

          <div className="category-row">
            <span>Below 18.5</span>
            <strong>Underweight</strong>
          </div>

          <div className="category-row">
            <span>18.5 - 24.9</span>
            <strong>Normal Weight</strong>
          </div>

          <div className="category-row">
            <span>25.0 - 29.9</span>
            <strong>Overweight</strong>
          </div>

          <div className="category-row">
            <span>30.0 and above</span>
            <strong>Obese</strong>
          </div>

        </section>

      </main>

      {/* Footer */}
      <footer className="footer">

        <p>
          © 2026 BMI Calculator
        </p>

        <p>
          Name: <strong>SHAIK SOPHIE FATIMA</strong>
          {" | "}
          Register Number: <strong>212224043002</strong>
        </p>

      </footer>

    </div>
  );
}

export default App;
```
# APP.CSS
```
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: Arial, sans-serif;
  background: #f4f7fb;
  color: #1f2937;
}

.app {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

/* Header */

.header {
  background: #2563eb;
  color: white;
  text-align: center;
  padding: 40px 20px;
}

.header h1 {
  font-size: 42px;
  margin-bottom: 10px;
}

.header p {
  font-size: 18px;
}

/* Main */

.container {
  width: 90%;
  max-width: 1000px;
  margin: 50px auto;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 30px;
}

/* Cards */

.calculator-card,
.info-card {
  background: white;
  padding: 35px;
  border-radius: 15px;
  box-shadow: 0 8px 25px rgba(0, 0, 0, 0.08);
}

.calculator-card h2,
.info-card h2 {
  text-align: center;
  margin-bottom: 30px;
  color: #1e3a8a;
}

/* Input */

.input-group {
  margin-bottom: 20px;
}

.input-group label {
  display: block;
  margin-bottom: 8px;
  font-weight: bold;
}

.input-group input {
  width: 100%;
  padding: 14px;
  border: 1px solid #d1d5db;
  border-radius: 8px;
  font-size: 16px;
  outline: none;
}

.input-group input:focus {
  border-color: #2563eb;
}

/* Buttons */

.button-group {
  display: flex;
  gap: 12px;
  margin-top: 25px;
}

.calculate-btn,
.reset-btn {
  flex: 1;
  padding: 14px;
  border: none;
  border-radius: 8px;
  font-size: 16px;
  font-weight: bold;
  cursor: pointer;
}

.calculate-btn {
  background: #2563eb;
  color: white;
}

.calculate-btn:hover {
  background: #1d4ed8;
}

.reset-btn {
  background: #e5e7eb;
  color: #374151;
}

.reset-btn:hover {
  background: #d1d5db;
}

/* Result */

.result {
  margin-top: 30px;
  padding: 25px;
  text-align: center;
  background: #eff6ff;
  border-radius: 12px;
}

.result h3 {
  margin-bottom: 10px;
}

.bmi-value {
  font-size: 42px;
  font-weight: bold;
  color: #2563eb;
}

.result p {
  margin-top: 10px;
  font-size: 20px;
  font-weight: bold;
}

/* Categories */

.category-row {
  display: flex;
  justify-content: space-between;
  padding: 18px 0;
  border-bottom: 1px solid #e5e7eb;
}

.category-row:last-child {
  border-bottom: none;
}

.category-row span {
  color: #6b7280;
}

.category-row strong {
  color: #2563eb;
}

/* Footer */

.footer {
  margin-top: auto;
  background: #111827;
  color: white;
  text-align: center;
  padding: 25px 15px;
  line-height: 1.8;
}

.footer strong {
  color: #60a5fa;
}

/* Responsive */

@media (max-width: 768px) {

  .container {
    grid-template-columns: 1fr;
    width: 92%;
    margin: 30px auto;
  }

  .header h1 {
    font-size: 32px;
  }

  .calculator-card,
  .info-card {
    padding: 25px;
  }
}

@media (max-width: 480px) {

  .button-group {
    flex-direction: column;
  }

  .header {
    padding: 30px 15px;
  }

  .header h1 {
    font-size: 28px;
  }

  .container {
    margin: 20px auto;
  }
}
```
## OUTPUT
<img width="1917" height="1031" alt="image" src="https://github.com/user-attachments/assets/cba8507b-1dc8-4fe3-aa04-1439eb1a0756" />


## RESULT
The BMI Calculator successfully takes user input for height and weight, performs the BMI calculation in real-time using React state and event handling, and displays the BMI value along with the corresponding health category.
