# 🚀 CI/CD Pipeline Configuration Guide

Welcome to the CI/CD pipeline documentation for the **esp-fusion-sense** platform. This guide details our automated continuous integration workflows powered by GitHub Actions, designed to guarantee clean builds, automated pre-commit validation, and seamless firmware compilation.

---

## 🔄 1. Overview of Workflow Triggers

Our continuous integration framework is configured to automatically trigger validation and build sequences under specific conditions:

* **Branch Targeting:** Workflows execute on pushes and pull requests targeted specifically at the `main` branch.


* **Path Filtering:** Advanced matrix builds monitor targeted modifications across source directories (`src/**`, `include/**`), configuration files (`platformio.ini`), and the workflow definitions themselves to avoid redundant builds.


* **Concurrency Control:** Active builds enforce concurrency cancellation rules (`cancel-in-progress: true`), ensuring that newer commits supersede outdated queued pipelines.



---

## 🛠️ 2. Pipeline Execution Steps

The automated build job runs on a standard Linux runner (`ubuntu-latest`) and executes the following sequential pipeline:

1. **📥 Repository Checkout:** Pulls down the latest repository snapshot using `actions/checkout@v4`.


2. **🔍 Pre-commit Validation:** Executes pre-commit hooks to catch formatting and style issues early (included in standard workflows).


3. **🐍 Python Environment Setup:** Configures Python (`3.x` or `3.11`) to provide the runtime foundation required by the PlatformIO ecosystem.


4. **📦 PlatformIO CLI Installation:** Upgrades `pip` and installs the latest PlatformIO core compiler tools.


5. **⚙️ Configuration Scaffolding:** Automatically copies `config.toml.example` to `config.toml` to prevent missing file compilation errors.


6. **🔐 Secret Injection:** Dynamically generates the secure `include/secrets.h` file at runtime using repository secrets for Wi-Fi SSID and password parameters.


7. **🔨 Firmware Compilation:** Executes the core build command (`pio run`) to compile target firmware binaries successfully.



---

## 💡 3. Workflow Reference Configurations

For direct implementation, our primary automation relies on two key workflow profiles:

### 📄 PlatformIO Firmware CI (`main.yml`)

Handles standard pull requests and main branch pushes with runtime secret injection for Wi-Fi credentials.

* **Runner:** `ubuntu-latest`

* **Key Action:** Scaffolds `include/secrets.h` from GitHub Actions repository secrets prior to compilation.



### 🔄 C/C++ Matrix Build (`cxx-matrix-ccache.yml`)

Optimized build matrix leveraging targeted path filters and concurrency management to streamline testing cycles.

* **Runner:** `ubuntu-latest`

* **Key Action:** Utilizes strict path matching (`src/**`, `include/**`, `platformio.ini`) to execute clean PlatformIO builds.