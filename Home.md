# Pixeld Wiki

Welcome to the **Pixeld** CLI Wiki — a detailed guide for installation, configuration, usage, and advanced features of the [pixeld](https://github.com/zamkara/Pixeld) command-line interface.

---

## 📚 Table of Contents

1. [Overview](https://github.com/zamkara/Pixeld/wiki/Home#overview)
2. [Getting Started](https://github.com/zamkara/Pixeld/wiki/Home#getting-started)
3. [Installation](https://github.com/zamkara/Pixeld/wiki/Home#installation)
4. [API Key Generation](https://github.com/zamkara/Pixeld/wiki/Home#api-key-generation)
5. [Configuration](https://github.com/zamkara/Pixeld/wiki/Home#configuration)
6. [Usage](https://github.com/zamkara/Pixeld/wiki/Home#usage)

   * [Upload](https://github.com/zamkara/Pixeld/wiki/Home#upload)
   * [Download](https://github.com/zamkara/Pixeld/wiki/Home#download)
   * [Info](https://github.com/zamkara/Pixeld/wiki/Home#info)
   * [Delete](https://github.com/zamkara/Pixeld/wiki/Home#delete)
   * [Purge](https://github.com/zamkara/Pixeld/wiki/Home#purge)
7. [Automation & Shell Integration](https://github.com/zamkara/Pixeld/wiki/Home#automation--shell-integration)
8. [Troubleshooting](https://github.com/zamkara/Pixeld/wiki/Home#troubleshooting)
9. [Contributing](https://github.com/zamkara/Pixeld/wiki/Home#contributing)
10. [Credits & License](https://github.com/zamkara/Pixeld/wiki/Home#credits--license)

---

## Overview

Pixeld is a lightweight and native shell CLI for interacting with the [PixelDrain](https://pixeldrain.com/) file sharing API. Built entirely in portable shell script, it works on any Unix-like environment (Linux, macOS, Termux, etc.).

## Getting Started

Pixeld provides a user-friendly command line interface to:

* Upload one or more files
* Download files by ID
* Retrieve file metadata
* Delete files
* Purge all files you've uploaded (with confirmation)

It supports Bash, Zsh, and Fish shells.

---

## Installation

### One-liner Installation:

```bash
curl -fsSL https://raw.githubusercontent.com/zamkara/pixeld/main/install.sh -o install.sh && sh install.sh && rm install.sh
```

This will:

* Download the latest `pixeld` executable
* Move it to `/usr/local/bin` (requires sudo)
* Prompt you to enter your API key
* Automatically add your API key to your shell config

### Dependencies:

* `curl`
* `jq`
* A POSIX-compliant shell (bash, zsh, fish)

---

## API Key Generation

To use the Pixeld CLI, you must have a PixelDrain API key.

1. Visit [https://pixeldrain.com/api](https://pixeldrain.com/api)
2. Log in with your PixelDrain account
3. Click "Generate API Key"
4. Copy the key (it starts with `pd_...`)

You will be asked to paste this key during installation.

You can also export manually:

```bash
export PIXEL_API_KEY=your_key_here # for bash/zsh
```

Or in Fish:

```fish
set -Ux PIXEL_API_KEY your_key_here
```

---

## Configuration

The API key is stored as a shell variable in your shell profile:

* Bash: `~/.bashrc`
* Zsh: `~/.zshrc`
* Fish: Universal variable store

To remove or change the key, edit the file or run:

```bash
set -eU PIXEL_API_KEY  # for fish
```

---

## Usage

### Upload

```bash
pixeld upload file1.txt image.png
```

### Download

```bash
pixeld download <file_id> [output_filename]
```

### Info

```bash
pixeld info <file_id>
```

Displays file metadata.

### Delete

```bash
pixeld delete <file_id>
```

Deletes the file with confirmation.

### Purge

```bash
pixeld purge
```

Lists all files recorded in history and prompts for confirmation before mass deletion.

---

## Automation & Shell Integration

Pixeld records uploaded file IDs in a history file (`~/.pixel_files`) so that you can track and purge them later. You can:

* Integrate it into scripts
* Automate daily backups or deployments
* Track files per session

---

## Troubleshooting

* **Missing API Key**: Ensure `PIXEL_API_KEY` is set in your environment
* **Permission Denied**: Installer needs `sudo` for `/usr/local/bin`
* **Progress bar not shown**: Make sure your terminal supports it and `curl` is up-to-date

---

## Contributing

Feel free to contribute via Pull Requests or Issues on:
[https://github.com/zamkara/Pixeld](https://github.com/zamkara/Pixeld)

We're happy to receive suggestions, bug reports, or feature ideas.

---

## Credits & License

Pixeld was developed by [@zamkara](https://github.com/zamkara)

Powered by:

* [PixelDrain API](https://pixeldrain.com/)
* Shell scripting
* `curl`, `jq`

Licensed under the MIT License.