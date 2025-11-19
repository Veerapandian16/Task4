# Task4

📌 Objective

Build a simple REST API using Flask to manage users.
The API should allow adding, viewing, updating, and deleting users.

🛠 Tools & Technologies

Python

Flask

VS Code

JSON

PowerShell / Terminal

📂 Project Structure
task4/
│── app.py
│── README.md

▶️ How to Run the Project
1️⃣ Install Flask
pip install flask

2️⃣ Start the Flask Server

In VS Code Terminal:

python app.py


You should see:

Running on http://127.0.0.1:5000


❗ Do not close this terminal.

🧪 Testing the API (No Postman Needed)

Open another terminal (Split Terminal):

✅ Create a User (POST)
Invoke-RestMethod -Uri "http://127.0.0.1:5000/users" -Method POST -Body '{"name":"Vee","email":"vee@example.com"}' -ContentType "application/json"

✅ Get All Users (GET)
Invoke-RestMethod -Uri "http://127.0.0.1:5000/users" -Method GET

✅ Get User by ID (GET)
Invoke-RestMethod -Uri "http://127.0.0.1:5000/users/1" -Method GET

✅ Update User (PUT)
Invoke-RestMethod -Uri "http://127.0.0.1:5000/users/1" -Method PUT -Body '{"name":"Vee Updated"}' -ContentType "application/json"

✅ Delete User (DELETE)
Invoke-RestMethod -Uri "http://127.0.0.1:5000/users/1" -Method DELETE

📊 Expected Responses
✔ When user is created:
{
  "message": "User created",
  "id": "1"
}

✔ When user is updated:
{
  "message": "User updated"
}

✔ When user is deleted:
{
  "message": "User deleted"
}

🏁 Final Output

A fully functional Flask API capable of:

➕ Adding users

📄 Listing all users

🔍 Fetching individual users

✏️ Updating users

❌ Deleting users

All tested directly from terminal, no Postman required.
