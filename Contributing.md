# 🤝 Contributing to Resume Screening Assistant

First off, thank you for considering contributing to this project! Every contribution helps make the Resume Screening Assistant better for everyone.

## 📋 Table of Contents
- [Code of Conduct](## 📜 Code of Conduct)
- [Getting Started](## 🚀 Getting Started)
- [Development Environment](## 💻 Development Environment)
- [Making Changes](## 🛠️ Making Changes)
- [Submitting Changes](## 📤 Submitting Changes)
- [Style Guidelines](## 📝 Style Guidelines)
- [Testing](## ✅ Testing)

## 📜 Code of Conduct

By participating in this project, you agree to abide by our Code of Conduct:

- Be respectful and inclusive
- No harassment or discrimination
- Focus on constructive feedback
- Keep discussions professional
- Help others learn and grow

## 🚀 Getting Started

1. **Fork the Repository**
```bash
git clone https://github.com/YOUR-USERNAME/Resume-Processing.git
cd Resume-Processing
```

2. **Set Up Environment**
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```

3. **Configure API Keys**
```bash
# Create .env file in root directory
GEMINI_API_KEY=your_api_key_here
```

## 💻 Development Environment

### Prerequisites
- Python 3.8+
- Visual Studio Code (recommended)
- Git

### Recommended VS Code Extensions
- Python
- Pylance
- Black Formatter
- Git Lens

## 🛠️ Making Changes

1. **Create a Feature Branch**
```bash
git checkout -b feature/your-feature-name
```

2. **Follow Code Style**
```python
def process_resume(
    resume_text: str,
    job_description: str,
    role_level: str
) -> Dict[str, Any]:
    """
    Process resume with detailed analysis.

    Args:
        resume_text: Content of the resume
        job_description: Job requirements
        role_level: Level of the position

    Returns:
        Dict containing analysis results
    """
    pass
```

3. **Update Documentation**
- Add docstrings to new functions
- Update README.md if needed
- Add comments for complex logic

## 📤 Submitting Changes

1. **Commit Your Changes**
```bash
git add .
git commit -m "feat: add new feature description"
```

2. **Update Your Fork**
```bash
git remote add upstream https://github.com/original/Resume-Processing.git
git fetch upstream
git rebase upstream/main
```

3. **Push Changes**
```bash
git push origin feature/your-feature-name
```

4. **Create Pull Request**
- Use clear title and description
- Reference related issues
- Include test results
- Add screenshots if UI changes

## 📝 Style Guidelines

### Python Code Style
- Follow PEP 8 guidelines
- Use type hints
- Maximum line length: 88 characters
- Use descriptive variable names

### Documentation Style
- Use Markdown for documentation
- Include code examples
- Keep explanations clear and concise

## ✅ Testing

### Running Tests
```bash
# Run all tests
python -m pytest

# Run specific test file
python -m pytest tests/test_ai_analysis.py

# Run with coverage
python -m pytest --cov=.
```

### Writing Tests
```python
def test_resume_analysis():
    """Test resume analysis functionality"""
    result = process_resume(
        resume_text="sample resume",
        job_description="sample job",
        role_level="senior"
    )
    assert isinstance(result, dict)
    assert "score" in result
```

## 🎯 Focus Areas
- AI analysis improvements
- Performance optimization
- UI/UX enhancements
- Documentation updates
- Test coverage
- Bug fixes

## 🤔 Questions?
- Open an issue for discussion
- Join our community chat
- Check existing documentation

Thank you for contributing! 🌟