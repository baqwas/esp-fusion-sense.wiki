[🏠 Home](Home) > **🔄 CI/CD Pipeline**
---

# 🔄 CI-CD Pipeline (Automated Testing)

> **What is this?** This page explains how our GitHub repository automatically tests our code every time we save changes, ensuring nothing is broken.

---

## 🛠️ How It Works (Simple Terms)

Think of the CI/CD pipeline as an automated assistant that checks your homework every time you turn it in. 

1. **You push code:** When you send your updates to GitHub, it wakes up our testing program.
2. **It sets up a computer:** GitHub spins up a temporary virtual computer running Linux.
3. **It installs tools:** It automatically installs Python and PlatformIO (the tool we use to build our microcontroller code).
4. **It builds the project:** It tries to compile everything to make sure there are no typos or missing references.
5. **Pass or Fail:** If everything compiles successfully, you get a green checkmark. If there is an error, it tells us what went wrong.

---

## 📂 Where is the Script Located?

The instructions that tell GitHub how to do this are stored in your repository at:
`.github/workflows/ci-build.yml`

---

## ❓ Frequently Asked Questions

* **Why do we need a dummy configuration?** 
  Because our real `config.toml` file contains private passwords and is kept hidden (`.gitignore`)[cite: 1], the automated tester creates a temporary copy using `config.toml.example` so the compiler doesn't crash looking for the file.
* **How do I know if my build passed?** 
  You can check the status badge at the very top of the repository or click on the **Actions** tab on GitHub to see the history of all tests.

---
⬅️ [Previous: Configuration Guide](Configuration-Guide) | [Top of Page](#) | [Next: Acknowledgements ➡️](Acknowledgements)