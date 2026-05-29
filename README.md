# Rule-Based AI Chatbot 🤖

## Project Description

This is a simple Rule-Based AI Chatbot developed using Python.
The chatbot responds to predefined user inputs using if-else conditions.

---

## Features

* Greeting responses
* Exit command handling
* Simple conversation flow
* Continuous looping chatbot
* Beginner-friendly AI project

---

## Technologies Used

* Python
* VS Code

---

## How It Works

The chatbot takes user input and checks conditions using if-else statements.
Based on the matched condition, the chatbot returns a predefined response.

---

## Sample Inputs

* hello
* how are you
* what is your name
* bye

---

## Sample Output

You: hello
Bot: Hi! Nice to meet you.

You: bye
Bot: Goodbye!

---

## Project Structure

Rule-Based-AI-Chatbot/
│
├── chatbot.py
├── README.md
└── screenshots/

---

## Future Improvements

* GUI chatbot
* Voice assistant
* AI-based responses
* Web application deployment

from datetime import datetime

print("🤖 Welcome to AI Chatbot")
print("Type 'bye' to exit\n")

while True:

```
user = input("You: ").lower()

if user == "hello":
    print("Bot: Hi! Nice to meet you.")

elif user == "how are you":
    print("Bot: I am doing great!")

elif user == "what is your name":
    print("Bot: I am a Rule-Based Chatbot.")

elif user == "who created you":
    print("Bot: I was created using Python.")

elif user == "time":
    now = datetime.now()
    print("Bot:", now.strftime("%H:%M:%S"))

elif user == "tell me a joke":
    print("Bot: Why do Python developers wear glasses? Because they can't C.")

elif user == "bye":
    print("Bot: Goodbye!")
    break

else:
    print("Bot: Sorry, I don't understand.")
```


## Author

SHEK AHMADRAZA
