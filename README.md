# Python 3.10 on macOS without sudo

A script and notes for installing Python 3.10.13 with `pyenv` on a machine where you have no administrator rights, such as a school computer.

![macOS](https://img.shields.io/badge/macOS-000000?logo=apple&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)

## Prerequisites

* macOS (Intel or Apple Silicon)

Check brew:

```bash
brew --version
```

---

## Step 1: Install pyenv (user-only)

```bash
curl https://pyenv.run | bash
```

Add pyenv to your shell (`~/.zshrc`):

```bash
export PYENV_ROOT="$HOME/.pyenv"
export PATH="$PYENV_ROOT/bin:$PATH"
eval "$(pyenv init --path)"
eval "$(pyenv init -)"
```

Reload shell:

```bash
source ~/.zshrc
```

Verify:

```bash
pyenv --version
```

---

## Step 2: Install required libraries (no sudo)

```bash
brew install readline openssl@1.1
```

---

## Step 3: Install Python 3.10 (SSL-safe method)

```bash
env \
  PYTHON_BUILD_SKIP_OPENSSL=1 \
  PYTHON_BUILD_SKIP_READLINE=1 \
  pyenv install 3.10.13
```

You may see a warning about `_lzma`.
This is **normal and safe to ignore**.

---

## Step 4: Set Python 3.10 as default

```bash
pyenv global 3.10.13
pyenv rehash
```

---

## Step 5: Verify

```bash
which python
python --version
pip --version
```

Expected output:

```
Python 3.10.13
pip ... (python 3.10)
```

If `python` still shows **2.7**, restart your terminal or re-source `.zshrc`.

---

## Notes

* No sudo required
* Works on macOS 10.15

## Script

`install.sh` runs the same steps. It needs Homebrew, appends the `pyenv` setup to `~/.zshrc` and makes 3.10.13 your global version. Read it before running it.

```bash
git clone https://github.com/boughatat911/_Python.git
cd _Python
bash install.sh
```
