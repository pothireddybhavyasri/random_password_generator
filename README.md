<p align="center">
  <img src="./public/readme/animated-hero.svg" alt="Random Password Generator — Java AWT SecureRandom Utility with Character Filters and Clipboard Copy." width="100%">
</p>

<p align="center">
  <img alt="Java" src="https://img.shields.io/badge/Java-AWT%20GUI-007BA7?style=flat-square&labelColor=050505&logo=openjdk&logoColor=F8FAFC">
  <img alt="Security" src="https://img.shields.io/badge/RNG-SecureRandom-00A6D6?style=flat-square&labelColor=050505">
  <img alt="Clipboard" src="https://img.shields.io/badge/System-Clipboard%20Copy-8B5CF6?style=flat-square&labelColor=050505">
  <img alt="Branch" src="https://img.shields.io/badge/Source-javacode%20branch-FF2D75?style=flat-square&labelColor=050505">
</p>

<h3 align="center">A Java AWT desktop utility generating strong passwords via `java.security.SecureRandom` with configurable character sets and one-click clipboard copy.</h3>

<p align="center">
  <a href="#-the-problem">The problem</a> ·
  <a href="#-the-solution">The solution</a> ·
  <a href="#-how-it-works">How it works</a> ·
  <a href="#-secure-generation-clipboard">Secure Generation & Clipboard</a> ·
  <a href="#-workflow">Workflow</a> ·
  <a href="#-architecture">Architecture</a> ·
  <a href="#-local-setup--usage">Setup</a>
</p>

---

## ◆ The problem

Reusing predictable passwords across accounts creates immediate security risk, yet weak `Math.random()` generators are unsuitable for credentials.

Developers and students need an offline generator that combines cryptographic randomness with effortless copying:

**How do AWT controls, `SecureRandom`, and the system clipboard integrate in pure Java?**

---

## ◆ The solution

Random Password Generator (`passwordgenerator.java`) provides a fast Java AWT desktop interface:

- Cryptographically strong character sampling via `java.security.SecureRandom`
- Configurable password length (default `12`) via `TextField`
- 4 character-pool `Checkbox` toggles: `Lowercase (a-z)`, `Uppercase (A-Z)`, `Digits (0-9)`, and `Symbols (!@#$%)`
- Instant one-click `Copy` using `java.awt.datatransfer.*` system `Clipboard`
- Clean window-closing lifecycle via `WindowAdapter`

```text
Read Password Length & Selected Checkboxes
       ↓
Build Allowed Character Pool
       ↓
Sample Characters via SecureRandom
       ↓
Render Password in Output Field
       ↓
Copy to System Clipboard on Click
       ↺
```

Implemented in `passwordgenerator.java` on the `javacode` branch.

---

## ◆ How it works

<p align="center">
  <b>Set Length → Toggle Charsets → Generate → Inspect Output → Copy</b>
</p>

<table>
<tr>
<td width="33%" valign="top">

**Cryptographic RNG**

Uses `java.security.SecureRandom` rather than standard non-cryptographic `Random`.

</td>
<td width="33%" valign="top">

**4 Character Pools**

Independently enables lowercase, uppercase, digits, and symbol characters.

</td>
<td width="33%" valign="top">

**Custom Length**

Parses requested password length with `Invalid Input!` error handling.

</td>
</tr>
<tr>
<td valign="top">

**Clipboard Integration**

Copies generated credentials straight to the OS clipboard via `java.awt.datatransfer`.

</td>
</tr>
</table>

---

## ◆ Secure Generation & Clipboard

Built on classic Java AWT (`Frame`, `Label`, `TextField`, `Checkbox`, `Button`) with zero external libraries:

- `WindowAdapter` closes the AWT `Frame` cleanly on window exit.
- Input parsing errors are caught cleanly without crashing the UI.

<table>
<tr>
<td width="50%" valign="top"><img src="./public/readme/feature-illustrations/securerandom-pool.svg" alt="SecureRandom Character Pool" width="100%"></td>
<td width="50%" valign="top"><img src="./public/readme/feature-illustrations/awt-clipboard.svg" alt="AWT UI & Clipboard Copy" width="100%"></td>
</tr>
</table>

---

## ◆ Workflow

<p align="center">
  <img src="./public/readme/workflow.svg" alt="Random Password Generator Workflow" width="100%">
</p>

Generated passwords stay strictly local in memory and can be copied with one click.

---

## ◆ Why Random Password Generator

Offline password utilities avoid trusting third-party web forms with newly generated credentials.

**One AWT window. Cryptographic randomness. One-click clipboard copy.**

---

## ◆ Product

### AWT Controls (`passwordgenerator`)

Sets up `420x320` AWT `Frame`, length field, 4 checkboxes, and action buttons.

### Generator & Clipboard (`actionPerformed`)

Generates `SecureRandom` passwords and pushes text to system `Clipboard`.

---

## ◆ Technology

| Layer | Technology |
| --- | --- |
| Language | Java (JDK) |
| UI Toolkit | Java AWT (`Frame`, `Checkbox`, `TextField`, `Button`) |
| Security & Clipboard | `java.security.SecureRandom`, `java.awt.datatransfer.*` |
| Source Branch | `javacode` (`passwordgenerator.java`) |

---

## ◆ Architecture

<p align="center">
  <img src="./public/readme/architecture.svg" alt="Random Password Generator System Architecture" width="100%">
</p>

- Source code (`passwordgenerator.java`) is hosted on the `javacode` branch.

---

## ◆ Local Setup & Usage

Checkout the `javacode` branch where `passwordgenerator.java` resides:

```bash
git clone https://github.com/pothireddybhavyasri/random_password_generator.git
cd random_password_generator
git checkout javacode
javac passwordgenerator.java
java passwordgenerator
```

---

## ◆ Source

[**https://github.com/pothireddybhavyasri/random_password_generator**](https://github.com/pothireddybhavyasri/random_password_generator)

---

## ◆ Built with purpose

> **Strong security habits start with local, cryptographically random tools that are effortless to use.**

**SecureRandom generation. Custom pools. Instant clipboard copy.**
