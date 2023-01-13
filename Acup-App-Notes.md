Notes, questions, track and references to help me.

# Overview

Multi platform application (iOS, Android, Web) to facilitate the interaction between the acupuncturists and patients containing as main functionality the necessary interaction **forms**.  

**Examples:** 
- Registration
- Reason for consultation
- Medical background
- Data collection
- Physical examination
- Treatment


# Technology

- Cross-platform application (Android, iOS, Web)
- Python 3, Kivy, KivyMD, SqlLite, <security?>

# Architecture and Design

- Witch design pattern? MVC, MVVC or MVP ?
- How to isolate the layers in this architecture ?
  - 1 package/module per layer (folder) + interfaces (?)
- Learn how to program in TDD !!!
- ~~What database ? (offline/async) (SqlLite, MongoDB, MySQL)~~
  - ~~Verify : Offline First software engineering principle~~
  - ~~Decision: SqlLite~~
- How to implement security (user data)
  - Encrypt some data in the database and use TLS/SSL to the comunications client/server;
- How to implement translation (English, French, Portuguese)



**Layers**

```mermaid
  graph LR;
      a[Presentation];
      b[Business Logic];
      c[Data];

      a-->b-->c;
```

# Functionalities

## Feature: "Login"
<details><summary><b>:trophy: FEATURE : "Login" :point_down: :point_down: :point_down: <b></summary>
<p>

- [ ] Design : General design of the App;
  - Dimensions to fit the devices (:iphone: , :computer:, iPad, celphone and browser);
  - It needs to work off-line and sync when on WiFi, for exemple;
  - Architecture diagram and App Mock;
- [ ] View - Login screen; :key:
- [ ] View - User form : registration (basic);
- [ ] View - Admin screen : Configure user access;
- [ ] Model - Security : Secure user data; :lock:
- [ ] Model - Database : Create database;
- [ ] Tests - Validate login/registration/admin;
- [ ] MEP/GoLive - Build and Deploy to Android, Web and iOS (if possible);

> **Note:** v0 with all the base code, architecture and structure.

**:tada: :confetti_ball: Feature "Login" finished :tada: :confetti_ball:**

</p>
</details>

## Feature: "User Registration"
<details><summary><b>:trophy: FEATURE : "User Registration" :point_down: :point_down: :point_down: <b></summary>
<p>

- [ ] :recycle: Refactoring : Login;
- [ ] Continue...

</p>
</details>

## Feature: "Generate Report"
<details><summary><b>:trophy: FEATURE : "Generate Report" :point_down: :point_down: :point_down: <b></summary>
<p>

- [ ] :recycle: Refactoring : User Registration;
- [ ] Continue...

</p>
</details>


# Issues :warning:

- 

# Links to HELP

## Articles to reed :bulb:
- [ ] [Kivy Best Practices](https://climbtheladder.com/10-kivy-best-practices/)
- [ ] [Login Form using Python and Kivy GUI and MySQL Connector (Tutorial)](https://achrafothman.net/site/login-form-using-python-and-kivy-gui-and-mysql-connector-tutorial/)
- [ ] [5 Best Database Encryption Tools for 2023](https://www.comparitech.com/net-admin/database-encryption-tools/)

- [ ] [KivyMD Login example](https://www.youtube.com/watch?v=ixQA1j8IXn4)
- [ ] [Ecrypted Chat in Python](https://www.youtube.com/watch?v=U_Q1vqaJi34)

## Reference :books:
- [WSL](https://learn.microsoft.com/en-us/windows/wsl/install)
- [Kivy](https://kivy.org/doc/stable/)
- [KivyMD](https://kivymd.readthedocs.io/en/1.1.1/)
- [GitHub Markdown](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)
- [GitHub Markdown emoji](https://github.com/ikatyang/emoji-cheat-sheet/blob/master/README.md)


E la vamos nos... :broom:

:question: ... :bangbang: ... :white_check_mark: ... :heavy_check_mark: ... 
