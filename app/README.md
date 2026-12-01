A simple SAST tool to check for open source vulnerabilities, leaked secrets and code issues.

## Usage

GrepSec can scan local directories or remote GitHub repositories for security vulnerabilities.

### 1. Scan a Local Directory

To scan the current directory:

```bash
grepsec scan
```

### 2. Scan a Remote GitHub Repository

Provide the repository URL:

```bash
grepsec scan https://github.com/username/repository
```

GrepSec clones the repository and scans it automatically.

### 3. Enable AI-Powered Analysis

Use the `--ai` flag to enable AI-powered security analysis with Google Gemini:

```bash
grepsec scan --ai
```

For a specific local directory:


For a remote repository:

```bash
grepsec scan https://github.com/username/repository --ai
```

When AI analysis is enabled, GrepSec provides additional explanations and insights into the detected security issues.

> **Note:** AI analysis requires a valid Google Gemini API key. Set your `GEMINI_API_KEY` environment variable before running the scan.

### 4. Security Reports

GrepSec runs its integrated security scanners concurrently and consolidates their findings into a Markdown report.

The report includes:

- Detected security vulnerabilities
- Scanner findings and relevant details
- AI-powered explanations, when enabled

Reports are generated automatically after the scan completes.

### 5. Run Without AI

AI analysis is optional. You can run GrepSec without an API key:

```bash
grepsec scan
```

GrepSec will perform scanner-based security analysis and generate a report without requiring an AI service.

