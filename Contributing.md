## Contributing

Contributions are welcome! Here's how you can help:

### Setting Up Development Environment

```bash
# Clone the repository
git clone https://github.com/your-username/pnwpyx.git
cd pnwpyx

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install development dependencies
pip install -e .
pip install pytest pytest-cov black flake8
```

### Running Tests

```bash
# Run all tests
pytest

# Run with coverage
pytest --cov=pnwpyx

# Run specific test file
pytest tests/test_queries.py
```

### Code Style

This project uses Black for code formatting:

```bash
# Format code
black src/

# Check formatting
black --check src/

# Lint code
flake8 src/
```

### Submitting Changes

1. Fork the repository
2. Create a feature branch: `git checkout -b feature-name`
3. Make your changes and add tests
4. Ensure all tests pass and code is formatted
5. Commit with a clear message: `git commit -m "Add feature X"`
6. Push to your fork: `git push origin feature-name`
7. Submit a pull request

## License

This project is licensed under the GNU General Public License v3.0. See the [[LICENSE](https://claude.ai/chat/LICENSE)](LICENSE) file for details.

### What this means:
- You can freely use, modify, and distribute this software
- Any derivative works must also be licensed under GPL v3.0
- You must provide source code for any distributed modifications
- There is no warranty for this software

