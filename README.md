# Password Generator GUI

A simple, secure password generator with a graphical user interface built in Rust using the `iced` framework.

![Version](https://img.shields.io/badge/version-0.1.0-blue.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)
![Rust](https://img.shields.io/badge/rust-1.70+-orange.svg)

## 🎯 Features

### Password Generation

- **Configurable Length**: Generate passwords from 8 to 128 characters using an intuitive slider
- **Character Classes**: Choose from multiple character types:
  - 🔤 Lowercase letters (a-z)
  - 🔠 Uppercase letters (A-Z)
  - 🔢 Numbers (0-9)
  - 🔣 Special characters (widely compatible set)
- **Guaranteed Inclusion**: At least one character from each selected class is guaranteed in the generated password
- **Cryptographically Random**: Uses the `rand` crate with secure random number generation

### Conservative Special Character Set

The application uses a carefully curated set of special characters that are widely compatible with most websites and systems:
