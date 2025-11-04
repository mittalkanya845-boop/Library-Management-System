from flask import Flask, render_template_string, request, redirect
import cx_Oracle

app = Flask(__name__)

# --- Oracle Database Connection ---
dsn = cx_Oracle.makedsn("localhost", 1521, service_name="xe")  # Update if needed
conn = cx_Oracle.connect(user="KANYA_MITTAL", password="your_password", dsn=dsn)

# --- HTML Template ---
template = """
<!DOCTYPE html>
<html>
<head>
  <title>Library Management System</title>
  <style>
    body { font-family: Arial; background-color: #f2f2f2; padding: 30px; }
    h1 { color: #333; }
    table { border-collapse: collapse; width: 80%; margin-top: 20px; }
    th, td { border: 1px solid #aaa; padding: 8px; text-align: left; }
    th { background-color: #4CAF50; color: white; }
    form { margin-top: 20px; background: #fff; padding: 15px; border-radius: 8px; width: 60%; }
    input, select { padding: 6px; margin: 5px; }
    button { background-color: #4CAF50; color: white; border: none; padding: 8px 14px; cursor: pointer; }
    button:hover { background-color: #45a049; }
  </style>
</head>
<body>
  <h1>📚 Library Management System</h1>

  <h3>Members List</h3>
  <table>
    <tr><th>ID</th><th>Name</th><th>Email</th><th>Phone</th><th>Type</th></tr>
    {% for row in members %}
      <tr>
        <td>{{ row[0] }}</td>
        <td>{{ row[1] }}</td>
        <td>{{ row[2] }}</td>
        <td>{{ row[3] }}</td>
        <td>{{ row[4] }}</td>
      </tr>
    {% endfor %}
  </table>

  <h3>Add a New Member</h3>
  <form action="/add_member" method="POST">
    <input type="text" name="full_name" placeholder="Full Name" required><br>
    <input type="email" name="email" placeholder="Email"><br>
    <input type="text" name="phone" placeholder="Phone"><br>
    <select name="membership_type">
      <option value="regular">Regular</option>
      <option value="premium">Premium</option>
    </select><br>
    <button type="submit">Add Member</button>
  </form>

  <h3>Books List</h3>
  <table>
    <tr><th>ID</th><th>Title</th><th>Publisher</th><th>Year</th></tr>
    {% for book in books %}
      <tr>
        <td>{{ book[0] }}</td>
        <td>{{ book[1] }}</td>
        <td>{{ book[2] }}</td>
        <td>{{ book[3] }}</td>
      </tr>
    {% endfor %}
  </table>
</body>
</html>
"""

# --- Flask Routes ---

@app.route('/')
def index():
    cursor = conn.cursor()
    cursor.execute("SELECT member_id, full_name, email, phone, membership_type FROM LMS_Members ORDER BY member_id")
    members = cursor.fetchall()

    cursor.execute("SELECT book_id, title, publisher, pub_year FROM Books ORDER BY book_id")
    books = cursor.fetchall()

    cursor.close()
    return render_template_string(template, members=members, books=books)


@app.route('/add_member', methods=['POST'])
def add_member():
    full_name = request.form['full_name']
    email = request.form['email']
    phone = request.form['phone']
    membership_type = request.form['membership_type']

    cursor = conn.cursor()
    cursor.execute("""
        INSERT INTO LMS_Members(member_id, full_name, email, phone, membership_type)
        VALUES (seq_member_id.NEXTVAL, :1, :2, :3, :4)
    """, (full_name, email, phone, membership_type))
    conn.commit()
    cursor.close()

    return redirect('/')


if __name__ == '__main__':
    app.run(debug=True)
