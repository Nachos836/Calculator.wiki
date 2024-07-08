## Technical Specification for the “Calculator”

We need to create a calculator that supports only one mathematical operation: addition.
The calculation results and application state should persist between sessions (sessions) of the application.
This means we need to store and display the calculation history and input state.

## Supported Arithmetic Operation: Addition

If the user enters anything other than numbers and the “+” sign, display the message “Error.” Examples of valid expressions: 54+21, 45+00. Examples of invalid expressions: 45±88, 98.12+48.1.

The goal is to obtain the result of the user-entered data addition or display the “Error” message if obtaining a result is impossible. In case of an error, prompt the user to check the entered information. When the user closes the error dialogue, the input field should display the last expression they entered.

## Saving Application State Between Sessions

When the user closes the application, we need to save its state. In this case, we want to save the user-entered expression and the calculation history. Upon reopening the application, we should restore the saved state. For example: if the user enters “34+47,” closes the application, and then reopens it, the screen should display “34+47.”