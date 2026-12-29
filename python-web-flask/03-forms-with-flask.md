[🌐 Traducir al español](https://translate.google.com/translate?sl=en&tl=es&u=https://github.com/WilmerPrada/cursos-programacion/blob/main/python-web-flask/03-forms-with-flask.md)

# Lesson 03 · Forms with Flask: Receiving and Validating User Input

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-web%20framework-000000?logo=flask&logoColor=white)
![Level](https://img.shields.io/badge/level-beginner-green)

**Course:** [Python Web with Flask](README.md) · **Previous lesson:** [Routes and templates](02-rutas-y-plantillas.md)

## 🎯 Objective

By the end of this lesson you will be able to:

- Build an HTML form and send its data to Flask.
- Read submitted values safely with `request.form`.
- Validate input on the server and show friendly error messages.
- Redirect after a successful submission so refreshing the page does not send the form twice.

## 🧭 How a form travels through your app

```text
Browser shows the form (GET /contact)
        ↓  user fills it in and clicks "Send"
Browser sends the data (POST /contact)
        ↓
Flask reads request.form, validates it
        ↓
✅ Valid  → redirect to /thanks
❌ Invalid → show the form again with an error message
```

Two ideas make everything else click:

1. **`GET`** asks for a page. **`POST`** sends data to the server. Forms that change something (send a message, save a record) should use `POST`.
2. **Never trust the browser.** Anyone can send anything to your server, so always validate on the server, even if the HTML form also checks the fields.

## Step 1 · Create the project

```bash
mkdir contact-form
cd contact-form
python -m venv .venv
source .venv/bin/activate      # On Windows: .venv\Scripts\activate
pip install flask
```

## Step 2 · Write the application

Create a file called `app.py`. This example keeps the HTML inside the Python file with `render_template_string` so you can run it as a single file; in a bigger project you would move the HTML into a `templates/` folder, as in the previous lesson.

```python
from flask import Flask, redirect, render_template_string, request, url_for

app = Flask(__name__)

# One simple page template reused for the form and the thank-you page.
PAGE = """
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Contact form with Flask</title>
</head>
<body>
  <main>
    <h1>Contact us</h1>

    {% if error %}
      <p role="alert"><strong>{{ error }}</strong></p>
    {% endif %}

    {% if sent %}
      <p>✅ Thanks, {{ name }}! Your message was received.</p>
      <p><a href="{{ url_for('contact') }}">Send another message</a></p>
    {% else %}
      <form method="post" action="{{ url_for('contact') }}">
        <label>
          Your name
          <input name="name" value="{{ name }}" maxlength="60" required>
        </label>
        <label>
          Your email
          <input name="email" type="email" value="{{ email }}" maxlength="120" required>
        </label>
        <label>
          Message
          <textarea name="message" rows="5" maxlength="1000" required>{{ message }}</textarea>
        </label>
        <button type="submit">Send message</button>
      </form>
    {% endif %}
  </main>
</body>
</html>
"""


def validate(name, email, message):
    """Return an error message, or an empty string when everything is fine."""
    if not name:
        return "Please write your name."
    if "@" not in email or "." not in email.split("@")[-1]:
        return "Please write a valid email address."
    if len(message) < 10:
        return "Your message is too short: write at least 10 characters."
    return ""


@app.route("/contact", methods=["GET", "POST"])
def contact():
    # Start with empty values so the first visit shows a clean form.
    name = email = message = ""
    error = ""

    if request.method == "POST":
        # .get() with a default avoids errors if a field is missing.
        # .strip() removes spaces the user may have typed by accident.
        name = request.form.get("name", "").strip()
        email = request.form.get("email", "").strip()
        message = request.form.get("message", "").strip()

        error = validate(name, email, message)
        if not error:
            # In a real project you would save or email the message here.
            print(f"New message from {name} <{email}>: {message}")
            # Redirect after POST: refreshing /thanks will not resend the form.
            return redirect(url_for("thanks", name=name))

    # GET request, or POST with errors: show the form again,
    # keeping what the user typed so they do not lose their work.
    return render_template_string(
        PAGE, error=error, sent=False, name=name, email=email, message=message
    )


@app.route("/thanks")
def thanks():
    # The name arrives in the URL query string: /thanks?name=Ana
    name = request.args.get("name", "friend").strip() or "friend"
    return render_template_string(
        PAGE, error="", sent=True, name=name, email="", message=""
    )


if __name__ == "__main__":
    app.run(debug=True)
```

Run it and open <http://127.0.0.1:5000/contact> in your browser:

```bash
python app.py
```

## Step 3 · Understand the key lines

- `methods=["GET", "POST"]` tells Flask this route accepts both showing the form and receiving it. Without `POST`, Flask answers `405 Method Not Allowed`.
- `request.form` holds the fields sent by a `POST` form. The keys are the `name` attributes of your inputs: `name="email"` becomes `request.form["email"]`.
- `request.args` holds the query string of the URL, for example `?name=Ana`. Use `form` for submitted data and `args` for URL parameters.
- `{{ name }}` in the template is escaped automatically by Jinja, so a user cannot inject HTML or JavaScript through the form. Never disable that escaping for user input.
- `redirect(url_for("thanks", ...))` follows the **Post/Redirect/Get** pattern: after a successful `POST`, send the browser to a `GET` page. This prevents duplicate submissions when the user refreshes.
- Validation happens **on the server**. The `required` and `maxlength` attributes in HTML only help honest users; they are not security.

## Step 4 · Try it like a tester

1. Submit the empty form after removing `required` in your browser tools, or send a short message: you should see the error and keep your typed values.
2. Submit a valid message: you should land on `/thanks` and see your name.
3. Refresh `/thanks`: nothing is sent again. That is the redirect doing its job.
4. Type `<b>Ana</b>` as your name: it should appear as plain text, not bold. That is Jinja escaping protecting your page.

## 🔐 Security notes for real projects

- Add **CSRF protection** before publishing a form that changes data. The usual choice with Flask is the `Flask-WTF` extension.
- Limit sizes (`maxlength` on the client, length checks on the server) so nobody can flood your app with huge payloads.
- Never build SQL queries or shell commands by gluing user input into strings. When you connect a database (a later lesson), use parameterized queries.
- Keep `debug=True` only while developing on your own computer; never in production.

## ✏️ Exercises

### Exercise 1 · Add a subject field

Add a `subject` input to the form, require at least 3 characters, and include it in the printed message.

<details>
<summary>Solution</summary>

Add the field to the template:

```html
<label>
  Subject
  <input name="subject" value="{{ subject }}" maxlength="80" required>
</label>
```

Read and validate it in the view, and pass `subject=subject` to every `render_template_string` call:

```python
subject = request.form.get("subject", "").strip()
if len(subject) < 3:
    error = "Please write a subject of at least 3 characters."
```

Then include it when handling a valid submission:

```python
print(f"[{subject}] New message from {name} <{email}>: {message}")
```

</details>

### Exercise 2 · Count the characters left

Show a live counter under the message box, for example `0 / 1000`, that updates as the user types. Hint: a little JavaScript with an `input` event listener.

<details>
<summary>Solution</summary>

Give the textarea an `id` and add a counter element plus a small script:

```html
<textarea id="message" name="message" rows="5" maxlength="1000" required>{{ message }}</textarea>
<p><span id="counter">0</span> / 1000</p>
<script>
  const box = document.getElementById("message");
  const counter = document.getElementById("counter");
  const update = () => { counter.textContent = box.value.length; };
  box.addEventListener("input", update);
  update(); // show the right number when the form is re-displayed with errors
</script>
```

The server-side length check stays in place: JavaScript only improves the experience.

</details>

### Exercise 3 · Reject disposable-looking emails

Extend `validate()` so addresses ending in `@example.com` are rejected with a friendly message, and test it by submitting the form.

<details>
<summary>Solution</summary>

```python
def validate(name, email, message):
    if not name:
        return "Please write your name."
    if "@" not in email or "." not in email.split("@")[-1]:
        return "Please write a valid email address."
    if email.lower().endswith("@example.com"):
        return "Please use your real email address so we can reply."
    if len(message) < 10:
        return "Your message is too short: write at least 10 characters."
    return ""
```

</details>

## 📌 Summary

- Forms send data with `POST`; Flask reads it from `request.form`, and URL parameters from `request.args`.
- Always validate on the server, show clear errors, and keep the user's typed values when something is wrong.
- Redirect after a successful `POST` (Post/Redirect/Get) to avoid duplicate submissions.
- Jinja escapes user input automatically; keep that protection and add CSRF protection in real projects.

## ➡️ Next lesson

**Sessions and flash messages:** remember who is visiting your app and show one-time confirmation messages after each action.

---

**Keywords:** Python, Flask, HTML forms, POST, request.form, validation, Post/Redirect/Get, web development for beginners.

© 2026 Wilmer Prada. All rights reserved.
