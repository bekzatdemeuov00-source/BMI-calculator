Assignment 1: BMI Calculator with Node.js
Name: Bekzat Demeuov
Group: SE-2509
1. Objective
The main goal of this assignment was to create a simple BMI calculator using Node.js and Express and understand how the client and server communicate with each other

2. Project Setup
First, I created a project folder, initialized Node.js using npm init -y and installed Express using npm install express. After that, I created the necessary HTML, CSS and JavaScript files.
<img width="463" height="314" alt="image" src="https://github.com/user-attachments/assets/606226a2-4497-4c1e-ba0a-b216f7e24cad" />

 
3. Creating the Server
I created the server.js file, imported Express and configured the server to run on port 3000.
I also used express.urlencoded() to receive data from the HTML form and express.static() to connect the CSS file.
<img width="584" height="426" alt="image" src="https://github.com/user-attachments/assets/f09cf9fc-84c9-4696-a14f-6cd83e7b5aa5" />

4. Creating the HTML Form
I created a simple HTML page with two input fields for weight and height and a button to calculate BMI.
When the user clicks the button, the form sends the entered values to the server using a POST request.
<img width="449" height="367" alt="image" src="https://github.com/user-attachments/assets/e9af65c2-eb68-4764-9eaa-24b25b5dca7c" />
<img width="513" height="365" alt="image" src="https://github.com/user-attachments/assets/0db252ba-58a5-4472-be0b-4b491925cb0d" />

5. Routing
In my project, I used two routes:
•	GET / — opens the main page with the calculator.
•	POST /calculate-bmi — receives the values, calculates BMI and returns the result.
This helped me understand the difference between GET and POST requests.
 <img width="633" height="396" alt="image" src="https://github.com/user-attachments/assets/204fe422-86e8-4d3b-be90-2fde4a1596b5" />

6. Input Validation
Before calculating BMI, I check if the entered values are valid numbers and greater than zero.
If the user enters an invalid value, the calculation is not performed. The server returns an error message with status code 400 if invalid data reaches it.
 <img width="414" height="329" alt="image" src="https://github.com/user-attachments/assets/5c19373d-2c87-4c8a-aba7-3f1a26f00ffb" />

7. BMI Calculation
Since the user enters height in centimeters, I first convert it to meters. Then I calculate BMI using the following formula:
BMI = weight / height²
I used if-else statements to determine the BMI category. The result is rounded to two decimal places for display.
 <img width="666" height="134" alt="image" src="https://github.com/user-attachments/assets/7a51520f-096b-454e-9502-ee7b64b4f29f" />

8. Testing the Calculator
I tested the calculator with different values to check all four BMI categories.
Underweight
Weight: 50 kg
Height: 175 cm
Expected BMI: 16.33
<img width="443" height="394" alt="image" src="https://github.com/user-attachments/assets/abcfccb0-f297-4b1d-8db3-7e37dfa1c8a9" />

Normal Weight
Weight: 70 kg
Height: 175 cm
Expected BMI: 22.86
<img width="449" height="420" alt="image" src="https://github.com/user-attachments/assets/1778c05a-1260-4715-817e-b3e01615ece3" />

Overweight
Weight: 85 kg
Height: 175 cm
Expected BMI: 27.76

<img width="449" height="429" alt="image" src="https://github.com/user-attachments/assets/cb772197-d08a-4674-b177-889eb6a39ab9" />

Obese
Weight: 100 kg
Height: 175 cm
Expected BMI: 32.65

<img width="441" height="393" alt="image" src="https://github.com/user-attachments/assets/724ce62f-4214-4562-ad75-e83ed409cf24" />

9. User Inter	face
I added CSS to make the calculator look cleaner and easier to use. I styled the input fields, buttons and background. I also added different colors for each BMI category:
•	Blue — Underweight
•	Green — Normal weight
•	Yellow — Overweight
•	Red — Obese
The page also adapts to different screen sizes.
  <img width="400" height="328" alt="image" src="https://github.com/user-attachments/assets/0d232734-562f-4482-83af-3376a449defb" />

10. Conclusion
During this assignment, I learned how to create a simple server using Node.js and Express. I understood how GET and POST requests work and how to receive data from an HTML form.
I also practiced input validation, calculations on the server and displaying results on a web page. Now I have a better understanding of how the frontend and backend work together.
