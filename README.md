# Password Generator

A simple and user-friendly password generator built using HTML, CSS, and JavaScript. This project helps users create random passwords with customizable length and character options.

## Features

- Generate passwords from 4 to 30 characters
- Choose uppercase letters
- Choose lowercase letters
- Include numbers
- Include special symbols
- Check password strength
- Copy generated password to clipboard
- Simple and interactive user interface

## Technologies Used

- HTML
- CSS
- JavaScript

## How to Run

1. Download or clone this repository.
2. Open the project folder.
3. Open `passgenerator.html` in your web browser.
4. Select your password options.
5. Click the Generate Password button.

## Project Structure

```text
password-generator/
│
├── passgenerator.html
└── README.md
```

## ER Diagram

This project currently works entirely in the browser and does not use a database. Therefore, it does not require a traditional ER diagram.

The following is a **proposed conceptual ER diagram** if password settings and generation history are added in a future version.

```mermaid
erDiagram
    PASSWORD_SETTINGS ||--o{ GENERATION_HISTORY : uses

    PASSWORD_SETTINGS {
        int settings_id PK
        int password_length
        boolean uppercase
        boolean lowercase
        boolean numbers
        boolean symbols
    }

    GENERATION_HISTORY {
        int generation_id PK
        int settings_id FK
        datetime generated_at
        string strength
    }
```

## Security Note

Generated passwords should not be shared or stored in public repositories. For real security-sensitive use, password generation should use a cryptographically secure random number generator.
