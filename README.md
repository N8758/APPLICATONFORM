
# 🚀 Job Application Form – Nilesh Inc.

A fully responsive and elegant job application form built using **HTML**, **CSS**, and **FormSubmit** to collect applicant data and automatically send it to your email.

---

## 📌 Project Overview

This is series to enhance HTML & CSS skills.  
The form allows candidates to apply for jobs and upload their resume through a shareable Google Drive link or file input (based on setup).  
Once submitted, the application is sent to the specified email (configured using [FormSubmit](https://formsubmit.co)).

---

## 📁 Folder Structure

```

job-application-form/
│
├── index.html               # Main HTML file (core of the form)
├── thankyou.html            # Confirmation page after submission
│
├── css/
│   └── style.css            # All custom styles for layout and responsiveness
│
├── js/
│   └── script.js            # (Optional) JavaScript file for validations or animations
│
├── images/
│   └── Nileshlogo.png       # Logo image used in the form header
│
├── fonts/
│   └── Roboto-Regular.woff  # (Optional) Custom fonts (if any used)
│
├── README.md                # You're reading it!
└── .gitignore               # Git ignored files (e.g., node\_modules if extended)

````

---

## 🌐 Live Preview

You can use **Live Server in VS Code** to preview the form locally.

```bash
Right-click index.html → Open with Live Server
````

---

## ✅ Features

* Fully responsive layout (CSS Grid + Flexbox)
* Clean and modern design with Google Fonts
* Simple file structure for easy understanding
* Works with FormSubmit for free email integration
* Supports PDF / DOCX / CV uploads (via Drive link or file input)
* Confirmation page (`thankyou.html`) on successful submission

---

## 📩 How It Works

This project uses [FormSubmit](https://formsubmit.co) for sending form data directly to your email address.

1. Add your email in `index.html` form action:

   ```html
   action="https://formsubmit.co/your-email@example.com"
   ```
2. Ensure your form has:

   ```html
   method="POST"
   ```
3. After submitting, the user is redirected to `thankyou.html`.

---

## 🛠 Tech Stack

* HTML5
* CSS3
* [Google Fonts – Poppins](https://fonts.google.com/specimen/Poppins)
* [FormSubmit](https://formsubmit.co) (Free form backend)

---

## 📎 Future Enhancements

* Add real-time validation with JavaScript
* Backend storage with Google Apps Script or Firebase
* Admin dashboard to view applicants (optional)

---

## 👨‍💻 Author

**Nilesh Kondiram Pulate**
🚀  Full Stack Developer
📧 [nileshpulate435@gmail.com](mailto:nileshpulate435@gmail.com)
📍 India



