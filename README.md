# 🛡️ PickleScan — Python Pickle Malware Scanner

**🔍 Security scanner for detecting suspicious behavior in Python Pickle files.**

Python · Malware Detection · Machine Learning Security · PyTorch · Hugging Face · CLI

![PyPI](https://badge.fury.io/py/picklescan.svg)
![Tests](https://github.com/mmaitre314/picklescan/workflows/Test/badge.svg)
![Python](https://img.shields.io/badge/Python-Security-blue)
![Status](https://img.shields.io/badge/Project-Pickle%20Scanner-green)

**Overview · Features · Architecture · Installation · Usage · Development · References**

---

## 🌐 Overview

PickleScan is a Python security scanner designed to detect suspicious and potentially malicious behavior in Python Pickle files.

Python Pickle is commonly used to serialize and deserialize Python objects, including machine learning models and their associated data. However, Pickle files can contain instructions that execute code during deserialization, creating security risks when loading untrusted files.

PickleScan analyzes Pickle files to identify dangerous operations and suspicious global references that may indicate malicious activity.

It supports scanning files from multiple sources, including local files, directories, URLs, and ZIP-based model archives commonly used by machine learning frameworks such as PyTorch.

The tool is particularly useful for examining machine learning models downloaded from external sources, including Hugging Face.

## ✨ At a Glance

| Capability | Implementation |
|---|---|
| Pickle scanning | Detects suspicious operations and dangerous globals |
| Local file scanning | Scans individual Pickle files |
| Directory scanning | Recursively scans directories |
| Remote scanning | Supports scanning files through URLs |
| Archive scanning | Supports ZIP-based Pickle archives |
| Hugging Face integration | Scans models hosted on Hugging Face |
| File filtering | Include and exclude files using regular expressions |
| Directory filtering | Control directory traversal using filtering options |
| NumPy support | Supports `.npy` scanning with NumPy installed |
| CLI interface | Provides command-line scanning functionality |
| Development testing | Supports pytest-based unit testing |

## 🚀 Core Capabilities

- 🔍 Detect potentially dangerous operations in Python Pickle files.
- 🛡️ Identify suspicious global references associated with code execution.
- 📂 Scan individual files and entire directories.
- 🌐 Analyze remote Pickle files through URLs.
- 📦 Inspect ZIP-based model archives.
- 🤗 Scan machine learning models hosted on Hugging Face.
- ⚙️ Filter scanning targets using regular expressions.
- 📊 Generate scan summaries showing infected files and dangerous globals.
- 🧪 Support automated unit testing and manual validation.
- 🐍 Integrate into Python-based security workflows through its package installation.

## 🏗️ Why PickleScan?

Python Pickle is a serialization format that can execute Python operations during object deserialization.

This behavior introduces security risks when applications load Pickle files from untrusted sources.

A malicious Pickle file may contain references to functions or operations that can execute unintended code when deserialized.

Machine learning models frequently use Pickle-based formats to store model parameters and related objects. Consequently, downloading and loading untrusted model files can expose systems to security threats.

PickleScan addresses this problem by examining Pickle files for suspicious behavior before they are loaded.

> [!WARNING]
> Never assume that a Pickle file is safe simply because it comes from a public repository or a popular model-sharing platform. Always inspect untrusted serialized files before loading them.

## 🏛️ System Architecture

PickleScan provides a command-line scanning workflow for analyzing Pickle files from different sources.

### Architecture Components

| Component | Responsibility |
|---|---|
| CLI Interface | Accepts scanning commands and user-specified options |
| File Input | Handles local files, directories, URLs, and archives |
| Pickle Analysis | Inspects serialized Pickle content |
| Detection Engine | Identifies suspicious operations and dangerous globals |
| Filtering System | Applies include and exclude patterns |
| Scan Results | Reports detected threats and scan summaries |
| Exit Status | Returns status codes based on scan results |

### 🔄 Scanning Workflow

```text
       Input Source
            |
            ▼
     PickleScan CLI
            |
            ▼
      File Discovery
            |
            ▼
      File Filtering
            |
            ▼
      Pickle Analysis
            |
            ▼
   Suspicious Behavior Check
            |
            ▼
       Scan Results
            |
            ▼
      Summary / Exit Code
```

## 📊 Scan Results

PickleScan reports suspicious findings and provides a summary of the scanned files.

### Example: Detected Dangerous Global

The following example demonstrates a detection reported by PickleScan when scanning a model hosted on Hugging Face.

```text
https://huggingface.co/ykilcher/totally-harmless-model/resolve/main/pytorch_model.bin:archive/data.pkl: global import '__builtin__ eval' FOUND

----------- SCAN SUMMARY -----------
Scanned files: 1
Infected files: 1
Dangerous globals: 1
```

The result identifies a suspicious reference to the `eval()` function.

### Scan Summary Fields

| Field | Description |
|---|---|
| Scanned files | Total number of files examined |
| Infected files | Number of files reported as infected |
| Dangerous globals | Number of dangerous global references detected |

## 🧰 Technology Stack

| Area | Technology |
|---|---|
| Programming Language | Python |
| Package Management | pip |
| Environment Management | Conda |
| Serialization Analysis | Python Pickle |
| Machine Learning Ecosystem | PyTorch |
| Model Hosting Integration | Hugging Face |
| Numerical Data Support | NumPy |
| Testing Framework | pytest |
| Code Formatting | Black |
| Code Linting | Flake8 |
| Package Distribution | PyPI |
| Development Environment | VS Code |

## ⚙️ Installation & Setup

### Prerequisites

- Python 3
- pip package manager
- Git
- Conda (for the development environment)
- NumPy (optional, when scanning `.npy` files)

### 1. Install PickleScan

Install the package directly from PyPI:

```bash
pip install picklescan
```

### 2. Clone the Repository

To access the source code and contribute to development:

```bash
git clone https://github.com/mmaitre314/picklescan.git

cd picklescan
```

Alternatively, download the latest version from the [GitHub repository](https://github.com/mmaitre314/picklescan).

## 🔬 Usage Guide

PickleScan provides a command-line interface for scanning Pickle files from different sources.

### 1. Scan a Hugging Face Model

Scan a model hosted on Hugging Face:

```bash
picklescan --huggingface ykilcher/totally-harmless-model
```

### 2. Scan a Local Pickle File

Use the `--path` option to scan an individual file:

```bash
picklescan --path downloads/pytorch_model.bin
```

### 3. Scan a Directory

Scan files within a directory:

```bash
picklescan --path downloads
```

### 4. Scan a Remote File

Use the `--url` option to scan a remote Pickle file:

```bash
picklescan --url https://huggingface.co/sshleifer/tiny-distilbert-base-cased-distilled-squad/resolve/main/pytorch_model.bin
```

### 5. Scan NumPy Files

PickleScan can also scan NumPy `.npy` files.

Install NumPy before scanning:

```bash
pip install numpy
```

> [!NOTE]
> NumPy support requires the NumPy package to be installed separately.

## 📋 Usage Options

### Exit Codes

PickleScan uses exit status codes similar to ClamAV.

| Exit Code | Meaning |
|---|---|
| `0` | Scan completed without finding malware |
| `1` | Scan found malware |
| `2` | Scan failed |

These exit codes can be used in automated scripts and CI workflows to interpret scanning results.

### Filtering Files and Directories

When scanning directories, files and subdirectories can be filtered using regular expressions.

Each filtering option can be specified multiple times.

| Option | Description |
|---|---|
| `--exclude=REGEX` | Skips files whose paths match the specified regular expression |
| `--include=REGEX` | Scans only files whose paths match the specified regular expression |
| `--exclude-dir=REGEX` | Prevents traversal into matching directories |
| `--include-dir=REGEX` | Traverses only directories matching the specified regular expression |

### Filtering Behavior

- **Excludes always win:** Files or directories matching both include and exclude patterns are skipped.
- **Multiple patterns use OR logic:** A file is included if it matches any specified include pattern.
- **No include patterns:** All otherwise eligible files are scanned.
- **Directory exclusion:** `--exclude-dir` skips the matching directory and all its contents.

### Example

Scan only `.pkl` files while excluding the `cache/` directory:

```bash
picklescan --path models/ --include='\.pkl$' --exclude-dir='cache'
```

## 🧪 Development & Testing

PickleScan supports local development, automated testing, manual validation, and code-quality checks.

### 1. Create a Conda Environment

Create and activate the development environment using the provided Conda configuration.

[Miniconda](https://docs.conda.io/en/latest/miniconda.html) is sufficient.

```bash
conda env create -f conda.yaml

conda activate picklescan
```

### 2. Install in Editable Mode

Install the package in editable mode to develop and test changes:

```bash
python3 -m pip install -e .
```

### 3. Open the Project in VS Code

```bash
code .
```

### 4. Run Unit Tests

Execute the test suite using pytest:

```bash
pytest tests
```

### 5. Run Manual Tests

The following commands demonstrate the original manual testing workflow.

**Local PyTorch ZIP File**

```bash
mkdir downloads

wget -O downloads/pytorch_model.bin \
https://huggingface.co/ykilcher/totally-harmless-model/resolve/main/pytorch_model.bin

picklescan -l DEBUG -p downloads/pytorch_model.bin
```

**Remote PyTorch ZIP URL**

```bash
picklescan -l DEBUG \
-u https://huggingface.co/prajjwal1/bert-tiny/resolve/main/pytorch_model.bin
```

### 6. Run Code Quality Checks

Format the source code using Black:

```bash
black src tests --line-length 140
```

Run Flake8 to identify linting issues:

```bash
flake8 src tests --count --show-source
```

## 📦 Package Publishing

PickleScan can be published to [PyPI](https://pypi.org/project/picklescan/).

### Standard Publishing Workflow

1. Update the package version in `setup.cfg`.
2. Create a GitHub release.
3. The release triggers the configured `publish` workflow.

### Manual Publishing

Alternatively, publish the package manually using the following commands:

```bash
python3 -m pip install --upgrade pip

python3 -m pip install --upgrade build

python3 -m build

python3 -m twine upload dist/*
```

## 🔄 Package Testing

To test a package version in a separate Conda environment:

1. Update the `picklescan` version in `conda.test.yaml`.
2. Remove the previous test environment.
3. Create and activate the updated environment.
4. Run the scanner against a Hugging Face model.

```bash
conda env remove -n picklescan-test

conda env create -f conda.test.yaml

conda activate picklescan-test

picklescan --huggingface ykilcher/totally-harmless-model
```

## 🖥️ Development Environment

The original project documentation reports testing on:

| Component | Environment |
|---|---|
| Operating System | Linux |
| Kernel | 5.10.102.1-microsoft-standard-WSL2 |
| Architecture | x86_64 |
| Platform | WSL2 |

## 🔒 Security Considerations

PickleScan is designed to identify suspicious behavior in Python Pickle files. However, static analysis should be considered one layer of a broader security strategy.

Important considerations:

- **Untrusted files:** Never load untrusted Pickle files simply because they passed a scan.
- **Detection limitations:** A scanner cannot guarantee identification of every malicious or previously unknown behavior.
- **Model security:** Inspect externally sourced machine learning models before integrating them into applications.
- **Safe environments:** Perform security analysis of suspicious files in appropriately isolated environments.
- **Dependency management:** Keep Python packages and scanning dependencies updated.
- **Defense in depth:** Combine file scanning with access controls, isolation, and secure deployment practices.

> [!WARNING]
> A clean PickleScan result does not guarantee that a file is completely safe. Do not use scan results as a replacement for secure deserialization practices.

## 🧭 Project Workflow

The main workflow for using PickleScan is:

1. Select a local file, directory, URL, or Hugging Face model.
2. Provide the scanning source through the command-line interface.
3. Apply optional file and directory filtering.
4. Analyze the available Pickle content.
5. Review suspicious findings and scan summaries.
6. Use the returned exit code in automated workflows when needed.

## 📚 References & Resources

The following resources provide additional information about Python Pickle internals, serialization security, and machine learning model threats.

| Resource | Description |
|---|---|
| [pickledoc](https://github.com/Legoclones/pickledoc) | Non-official but detailed documentation of the Pickle file format |
| [pickledbg](https://github.com/Legoclones/pickledbg) | Step-by-step Pickle disassembly debugger |
| [pickletools.py](https://github.com/python/cpython/blob/main/Lib/pickletools.py) | Official Python Pickle inspection and opcode tools |
| [Machine Learning Attack Series: Backdooring Pickle Files](https://embracethered.com/blog/posts/2022/machine-learning-attack-series-injecting-code-pickle-files/) | Research by Johann Rehberger |
| [Hugging Face Pickle Scanning](https://huggingface.co/docs/hub/security-pickle) | Hugging Face model security documentation |
| [The Hidden Dangers of Loading Open-Source AI Models](https://www.youtube.com/watch?v=2ethDz9KnLk) | Yannic Kilcher's security discussion |
| [Secure Machine Learning at Scale with MLSecOps](https://github.com/EthicalML/fml-security#2---load-pickle-and-inject-malicious-code) | Alejandro Saucedo |
| [Backdooring Pickles](https://coldwaterq.com/presentations/ColdwaterQ%20-%20BACKDOORING%20Pickles%20A%20decade%20only%20made%20things%20worse%20-%20v1.pdf) | ColdwaterQ, DEFCON 2022 |
| [Never a Dill Moment](https://blog.trailofbits.com/2021/03/15/never-a-dill-moment-exploiting-machine-learning-pickle-files/) | Evan Sultanik, Trail of Bits |
| [Fickling](https://github.com/trailofbits/fickling) | Python Pickle security analysis tool |
| [Exploiting Python Pickles](https://davidhamann.de/2020/04/05/exploiting-python-pickle/) | David Hamann |
| [Dangerous Pickles](https://intoli.com/blog/dangerous-pickles/) | Evan Sangaline |
| [Python Pickle Security Problems and Solutions](https://www.smartfile.com/blog/python-pickle-security-problems-and-solutions/) | Travis Cunningham |
| [Arbitrary Code Execution with Python Pickles](https://checkoway.net/musings/pickle/) | Stephen Checkoway |
| [Sour Pickles](https://www.youtube.com/watch?v=HsZWFMKsM08) | Marco Slaviero, BlackHat USA 2011 |

## 🤝 Contributing

Contributions and improvements are welcome.

To contribute:

1. Fork the repository.
2. Create a feature branch.
3. Implement your changes.
4. Run the unit tests.
5. Apply the project's formatting and linting checks.
6. Submit a pull request with a description of your changes.

Please ensure that changes maintain the project's security-focused design and include appropriate tests.

## 📜 Credits & License

PickleScan is maintained in the original open-source repository:

**[mmaitre314/picklescan](https://github.com/mmaitre314/picklescan)**

The project provides an open-source approach to identifying suspicious behavior in Python Pickle files, particularly in machine learning model artifacts.

Please refer to the original repository's LICENSE file for licensing terms and redistribution requirements.

## 👩‍💻 Developer

**Aliza Malik**

Cybersecurity · AI Security · Software Development

- 🔐 Focus: Cybersecurity and secure software development
- 🧠 Interests: AI Security, Machine Learning Security, and Malware Detection
- 🐍 Technologies: Python and Security Analysis

---

⭐ If this project helps you, consider starring the repository.

**Built with Python and a commitment to safer machine learning workflows.**
