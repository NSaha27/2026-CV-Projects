# Tip Calculator v1

This project is related to a tip calculator for a hotel service, where the hotel authority can calculate the total bill amount including the tip amount (based on the tip percentage selected by the custom),

## Feature of this app

- This app has 3 main inputs, one for the bill amount, different buttons on clicking of any of them a tip percentage will be set, a customer can set custom tip percentage as well, and one input for the number of customers, between of whom, the amount of the total bill and also the amount of tip will be divided.
- After inserting the details, a user will click the "Calculate Tip" button to calculate the tip, its distribution, the total bill amount, and also its distribution.
- After all of the above calculations, a user can press the "Reset" button to reset the tip calculator again.

## Important points

- The "Calculations.jsx" file has a form like content, where all the calculations will be performed, and
- In the "Results.jsx" file, all those calculation results will be displayed,
- The topic "Lifting State Up" has been followed here, to lift all the calculation results to the "App.jsx" file which is the parent component of all components, and then passes to the sibling component i.e. the "Results.jsx" file. 
