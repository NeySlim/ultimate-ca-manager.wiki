# Contributing

Thank you for considering contributing to Ultimate Certificate Manager! This guide will help you get started.

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [Development Setup](#development-setup)
- [How to Contribute](#how-to-contribute)
- [Coding Standards](#coding-standards)
- [Testing](#testing)
- [Pull Request Process](#pull-request-process)
- [Issue Reporting](#issue-reporting)
- [Documentation](#documentation)

## Code of Conduct

### Our Pledge

We are committed to providing a welcoming and inclusive environment for all contributors, regardless of background or experience level.

### Expected Behavior

- Be respectful and professional
- Accept constructive criticism gracefully
- Focus on what's best for the project
- Show empathy towards other community members

### Unacceptable Behavior

- Harassment or discrimination
- Trolling or insulting comments
- Publishing others' private information
- Any conduct inappropriate for a professional setting

## Getting Started

### Prerequisites

**Required:**
- Git
- Python 3.12+
- Node.js 20.19+ or 22.12+ and npm
- Basic understanding of Flask and React
- Familiarity with X.509 certificates and PKI concepts

**Recommended:**
- Experience with SQLAlchemy on SQLite and PostgreSQL
- Knowledge of cryptography basics
- Understanding of ACME/SCEP protocols

**Stack Overview:**
- **Frontend**: React 19 + Vite + Tailwind CSS 4, i18next (10 languages)
- **Backend**: Flask + Gunicorn (one gevent worker per node)
- **Database**: SQLite or PostgreSQL; every change must work on both
- **API prefix**: `/api/v2`
- **Auth**: Session-based (not JWT), plus API keys
- **High availability**: several nodes may share one PostgreSQL database (`UCM_HA=1`), see [High Availability](High-Availability)

### Fork and Clone

```bash
# Fork the repository on GitHub
# Then clone your fork
git clone https://github.com/YOUR_USERNAME/ultimate-ca-manager.git
cd ultimate-ca-manager

# Add upstream remote
git remote add upstream https://github.com/NeySlim/ultimate-ca-manager.git

# Verify remotes
git remote -v
```

## Development Setup

### 1. Create Virtual Environment

```bash
python3 -m venv venv
source venv/bin/activate  # Linux/macOS
# or
venv\Scripts\activate  # Windows
```

### 2. Install Dependencies

```bash
# Backend dependencies (requirements-dev.txt adds pytest and pytest-cov)
pip install -r backend/requirements-dev.txt

# Frontend dependencies
cd frontend
npm install
cd ..
```

### 3. Initialize Database

```bash
# The app refuses to start without SECRET_KEY: put one in .env at the repository root
echo "SECRET_KEY=$(python3 -c 'import secrets; print(secrets.token_hex(32))')" > .env
```

The SQLite database is created on first startup and migrations in `backend/migrations/` run automatically. Without `DATA_DIR`, a source checkout keeps its data in `data/` at the repository root (`data/ucm.db`), never in `/opt/ucm/data`.

There is no default password: unless you set `INITIAL_ADMIN_PASSWORD` in `.env` before the first start, the first start writes a generated password for `admin` to `data/initial-admin-password`, to change at first login.

### 4. Run Development Server

```bash
# Build frontend
cd frontend && npm run build && cd ..

# Run backend (HTTPS on 8443, self-signed certificate generated in data/ on first start)
cd backend
python app.py

# Optional: Vite dev server with hot reload on http://localhost:5173, proxied to the backend
cd frontend && npm run dev
```

**Access:** https://localhost:8443 or https://your-server-fqdn:8443

### 5. Install Pre-commit Hooks

```bash
ln -sf ../../scripts/pre-commit .git/hooks/pre-commit
```

The hook (`scripts/pre-commit`) checks:
- **i18n sync**: the 10 locale files of `frontend/src/i18n/locales/` must have the same keys (`node scripts/check-i18n-sync.js`)
- **Frontend tests**: the Vitest tests of the files touched since `HEAD` must pass
- **Backend tests**: the pytest tests of the touched modules must pass, tests marked `slow` or `ha` aside; the full suites run in CI

## How to Contribute

### Types of Contributions

**Bug Fixes:**
- Fix reported issues
- Add regression tests
- Update documentation

**Features:**
- Implement new functionality
- Add comprehensive tests
- Update user documentation

**Documentation:**
- Improve existing docs
- Add examples
- Fix typos

**Testing:**
- Increase test coverage
- Add integration tests
- Improve test reliability

### Contribution Workflow

1. **Check Existing Issues**
   - Search for related issues
   - Comment if you plan to work on it
   - Ask questions if unclear

2. **Create Issue (if needed)**
   - Describe the problem/feature
   - Provide examples
   - Wait for discussion/approval

3. **Create Branch**
   ```bash
   git checkout dev
   git pull origin dev
   git checkout -b feature/your-feature-name
   # or
   git checkout -b fix/bug-description
   ```

4. **Make Changes**
   - Follow coding standards
   - Write tests
   - Update documentation, and add a CHANGELOG entry under `## [Unreleased]`: one or two sentences, what was broken and what is no longer broken

5. **Test Locally**
   ```bash
   # Frontend tests (Vitest)
   cd frontend && npm test
   
   # Backend tests (pytest)
   cd backend && pytest
   ```

6. **Commit Changes**
   ```bash
   git add .
   git commit -m "feat: add new feature"
   ```

7. **Push to Fork**
   ```bash
   git push origin feature/your-feature-name
   ```

8. **Create Pull Request**
   - Open PR targeting **dev** branch on GitHub
   - Describe changes
   - Reference related issues

## Coding Standards

### Python Style Guide

**Follow PEP 8 with modifications:**
- Line length: 120 characters (`[tool.ruff]` in `backend/pyproject.toml`)
- The CI runs a `ruff` pyflakes gate on `backend/`: undefined names and other pyflakes errors fail the build
- `black`, `flake8` and `ruff` come with `backend/requirements-dev.txt`

**Naming Conventions:**
```python
# Variables and functions: snake_case
user_count = 10
def get_certificate():
    pass

# Classes: PascalCase
class CertificateManager:
    pass

# Constants: UPPER_SNAKE_CASE
MIN_VALIDITY_SECONDS = 60

# Private methods: _leading_underscore
def _internal_method():
    pass
```

### Code Organization

**Module Structure:**
```python
"""Module docstring describing purpose."""

# Standard library imports
import os
import sys

# Third-party imports
from flask import Flask
from cryptography import x509

# Local imports
from models import Certificate
from utils.eku_validation import validate_oid

# Constants
DEFAULT_KEY_SIZE = 4096

# Functions/Classes
def create_certificate():
    """Function docstring."""
    pass
```

### Documentation

**Docstrings (Google Style):**
```python
def create_certificate(common_name, validity_days=365):
    """Create a new X.509 certificate.
    
    Args:
        common_name (str): Certificate common name
        validity_days (int, optional): Validity period in days. Defaults to 365.
    
    Returns:
        Certificate: The created certificate object
    
    Raises:
        ValueError: If common_name is empty
        CryptoError: If certificate generation fails
    
    Example:
        >>> cert = create_certificate("example.com", validity_days=730)
        >>> print(cert.serial_number)
        01
    """
    pass
```

### Error Handling

```python
# Good: Specific exceptions
try:
    cert = create_certificate(cn)
except ValueError as e:
    logger.error(f"Invalid input: {e}")
    raise
except CryptoError as e:
    logger.error(f"Crypto operation failed: {e}")
    return None

# Bad: Bare except
try:
    cert = create_certificate(cn)
except:  # Don't do this
    pass
```

### Logging

```python
import logging

logger = logging.getLogger(__name__)

# Use appropriate levels
logger.debug("Detailed information for debugging")
logger.info("General information")
logger.warning("Warning message")
logger.error("Error occurred")
logger.critical("Critical error")

# Include context
logger.info(f"Created certificate for {common_name}")
logger.error(f"Failed to revoke certificate {serial}: {error}")
```

## Testing

### Test Structure

Backend tests are flat files in `backend/tests/` (`test_<area>.py`); the shared fixtures live in `backend/tests/conftest.py`. Frontend tests sit next to the code in `__tests__/` directories under `frontend/src/`.

### Writing Tests

Use the fixtures from `conftest.py` rather than building an app yourself: `app`, `client` (anonymous), `auth_client` (logged in as the bootstrap admin), `viewer_client`, and the factories `create_ca`, `create_cert`, `create_user`.

```python
def test_create_root_ca(auth_client, create_ca):
    ca = create_ca(cn='Example Test Root')
    response = auth_client.get(f"/api/v2/cas/{ca['id']}")
    assert response.status_code == 200
```

A bug fix comes with a test that fails without the fix. Migrations must work on SQLite and PostgreSQL.

### Migrations

UCM 3.0 upgrades only from 2.254: the whole upgrade is migration `300_upgrade_from_2_254`, and new migrations are files `backend/migrations/NNN_name.py` numbered from 301. Each one sets `pg_compatible = True` (the runner refuses a migration without it on PostgreSQL) and exposes `upgrade(conn)`, which takes a `sqlite3.Connection` or a SQLAlchemy connection. It must be safe to run twice: SQLite commits as it goes, so a start after an interruption runs it again.

An HA cluster upgrades one node at a time, so the nodes still on the previous version run against the schema the first upgraded node migrated. A migration therefore only adds (a table, a nullable column or one with a default, an index, a unique index or constraint on new columns). A migration that removes or narrows what the previous release reads or writes declares it at module level, `requires_full_stop = "why the release before cannot run against it"`: a rolling update then refuses the release before installing anything, and the CHANGELOG says that it requires every node stopped. `tests/test_migration_expand_only.py` checks this on both databases. Details in [CONTRIBUTING.md](https://github.com/NeySlim/ultimate-ca-manager/blob/main/CONTRIBUTING.md#migrations-and-rolling-updates).

### Translations and built-in help

- **Interface**: UCM ships in 10 languages (English, French, German, Spanish, Italian, Portuguese, Ukrainian, Russian, Chinese, Japanese). A new user-facing string goes into every file of `frontend/src/i18n/locales/`; `node scripts/check-i18n-sync.js` (or `npm run check:i18n` in `frontend/`) tells you if one is missing.
- **Built-in help**: maintained in English (`frontend/src/data/helpContent.js`, `helpGuides.js`), French, Spanish, Russian and Chinese (`frontend/src/data/help/<lang>/<page>.js`); the other interface languages show the English text. A change to a help page updates all five versions; a parity test checks that each translated page keeps the English structure.

### Running Tests

```bash
# Frontend tests (Vitest)
cd frontend && npm test

# Backend tests (pytest)
cd backend && python3 -m pytest tests/ -q

# Backend with coverage
cd backend && pytest --cov=. --cov-report=term-missing
```

### Test Coverage

No coverage threshold is enforced. What is required: a bug fix comes with a test that fails without the fix.

## Pull Request Process

### Before Submitting

**Checklist:**
- [ ] Code follows style guide
- [ ] Tests added/updated
- [ ] Tests pass locally
- [ ] Documentation updated
- [ ] Commits are clear and descriptive
- [ ] Branch is up-to-date with dev

### PR Title Format

Use conventional commits format:

```
feat: add ACME DNS-01 challenge support
fix: correct certificate expiration check
docs: update installation guide
test: add integration tests for SCEP
refactor: simplify CA engine code
chore: update dependencies
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `test`: Test additions/changes
- `refactor`: Code refactoring
- `chore`: Maintenance tasks
- `perf`: Performance improvements

### PR Description Template

```markdown
## Description
Brief description of changes

## Motivation
Why is this change needed?

## Changes
- List of changes made
- Another change

## Testing
How was this tested?

## Related Issues
Fixes #123
Related to #456

## Screenshots (if applicable)
[Add screenshots]

## Checklist
- [ ] Tests pass
- [ ] Documentation updated
- [ ] Follows coding standards
```

### Review Process

1. **Automated Checks**
   - CI/CD pipeline runs
   - Code quality checks
   - Test suite execution

2. **Manual Review**
   - Code review by maintainer(s)
   - Feedback provided
   - Revisions requested (if needed)

3. **Approval**
   - At least one approval required
   - All checks must pass
   - Conflicts resolved

4. **Merge**
   - Squash and merge (default)
   - Rebase and merge (for clean commits)

## Issue Reporting

### Bug Reports

**Include:**
- UCM version (`cat /opt/ucm/VERSION`, the About section of Settings, or the status bar)
- How it was installed (DEB, RPM, Docker, Helm) and the database backend (SQLite or PostgreSQL, HA or not)
- Operating system
- Python version
- Steps to reproduce
- Expected behavior
- Actual behavior
- Error messages/logs
- Screenshots (if applicable)

**Template:**
```markdown
**Version:** 3.7
**Install:** DEB / RPM / Docker / Helm
**Database:** SQLite / PostgreSQL (HA or not)
**OS:** Ubuntu 24.04
**Python:** 3.12.3

**Description:**
Brief description of the bug

**Steps to Reproduce:**
1. Go to...
2. Click on...
3. See error

**Expected Behavior:**
What should happen

**Actual Behavior:**
What actually happens

**Logs:**
```
[paste relevant logs]
```

**Screenshots:**
[if applicable]
```

### Feature Requests

**Include:**
- Use case description
- Proposed solution
- Alternatives considered
- Additional context

## Documentation

### Types of Documentation

1. **Code Documentation**
   - Docstrings for functions/classes
   - Inline comments for complex logic
   - Type hints

2. **User Documentation**
   - Installation guides
   - Configuration guides
   - How-to guides
   - Troubleshooting

3. **Developer Documentation**
   - Architecture overview
   - API documentation
   - Contributing guide
   - Release process

### Documentation Standards

**Markdown Files:**
- Use `.md` extension
- Follow CommonMark syntax
- Include table of contents for long docs
- Use code blocks with language specifiers

**Example Documentation:**
````markdown
# Feature Name

## Overview
Brief description

## Installation
```bash
pip install package
```

## Usage
```python
from package import Feature
feature = Feature()
```

## Configuration
| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `enabled` | bool | `true` | Enable feature |

## See Also
- [Related Doc](link)
````

## Communication

### Getting Help

**Channels:**
- GitHub Issues: Bug reports and feature requests
- GitHub Discussions: General questions
- Security issues: never in a public issue; report them privately through [GitHub Security Advisories](https://github.com/NeySlim/ultimate-ca-manager/security/advisories/new), as [SECURITY.md](https://github.com/NeySlim/ultimate-ca-manager/blob/main/SECURITY.md) explains

### Asking Questions

**Good Question:**
```
I'm trying to configure mTLS authentication with nginx, but clients
are getting 403 errors. I've set ssl_client_certificate to ca.crt
and ssl_verify_client to on. The client certificate is valid and
issued by the same CA. Here are the relevant nginx logs: [logs]

What am I missing?
```

**Better than:**
```
mTLS not working help!!!
```

## Recognition

Contributors will be:
- Credited in the CHANGELOG entry of their change
- Mentioned in release notes
- Acknowledged in commit messages

## License

UCM is free software under the GNU AGPL v3.0 only, with a separate [commercial licence](https://github.com/NeySlim/ultimate-ca-manager/blob/main/COMMERCIAL-LICENSE.md). See [LICENSE](https://github.com/NeySlim/ultimate-ca-manager/blob/main/LICENSE) and [NOTICE](https://github.com/NeySlim/ultimate-ca-manager/blob/main/NOTICE). Versions before 2.243 remain under BSD 3-Clause with the Commons Clause.

Your first pull request has to carry your signature of the [CLA](https://github.com/NeySlim/ultimate-ca-manager/blob/main/CLA.md): one line added to `signatures/cla-v1.1.md` in that same pull request. A check on the pull request reports any author missing; a commit whose email GitHub links to no account counts as the pull request author's, who ticks the attestation line of the pull request template. You keep the copyright on your work; contributions are distributed under the license in LICENSE and under the project's commercial license. Details in [CONTRIBUTING.md](https://github.com/NeySlim/ultimate-ca-manager/blob/main/CONTRIBUTING.md).

## See Also

- [Architecture](Architecture): system architecture
- [Developer Patterns](Developer-Patterns): backend helpers and conventions
- [Building](Building): build instructions
- [Security](Security): security guidelines

---

**Questions?** Open an issue or discussion on GitHub!

**Thank you for contributing to Ultimate Certificate Manager!**
