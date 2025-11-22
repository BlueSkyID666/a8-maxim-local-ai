# Contributing to Awesome Local AI Tools

Thank you for your interest in contributing! This document provides guidelines for contributing to this repository.

## Ways to Contribute

### Adding New Tools

1. **Check if the tool already exists** - Search the repository first
2. **Ensure it's local-focused** - The tool should run locally or support local deployment
3. **Use the appropriate format** - Follow existing entry formats

### Tool Entry Format

```markdown
## Tool Name

**Brief description of the tool**

[Website](url) | [GitHub](url) | [Documentation](url)

### Overview
2-3 sentences describing what the tool does and who it's for.

### Features
- **Feature 1**: Description
- **Feature 2**: Description
- **Feature 3**: Description

### Installation
\`\`\`bash
# Installation commands
\`\`\`

### Quick Start
\`\`\`bash
# Basic usage example
\`\`\`

### System Requirements
| Component | Minimum | Recommended |
|-----------|---------|-------------|
| RAM | XGB | XGB+ |
| Storage | XGB | XGB+ |

### Pricing
**Free and Open Source** (License type)

### Pros & Cons
**Pros:**
- Pro 1
- Pro 2

**Cons:**
- Con 1
- Con 2
```

### Improving Documentation

- Fix typos and grammatical errors
- Add clarifications
- Update outdated information
- Add examples and use cases

### Reporting Issues

- **Broken links** - Report URLs that don't work
- **Outdated information** - Note when info is stale
- **Missing tools** - Suggest additions

## Pull Request Process

### 1. Fork the Repository

```bash
# Fork on GitHub, then:
git clone https://github.com/YOUR-USERNAME/awesome-local-ai-tools.git
cd awesome-local-ai-tools
```

### 2. Create a Branch

```bash
git checkout -b add-tool-name
# or
git checkout -b fix-documentation
```

### 3. Make Your Changes

- Follow existing formatting
- Test any code examples
- Verify links work

### 4. Commit Your Changes

```bash
git add .
git commit -m "Add: Tool Name - brief description"
# or
git commit -m "Fix: Update broken link in RAG-TOOLS.md"
```

#### Commit Message Format

- `Add:` - New tools or sections
- `Update:` - Updates to existing content
- `Fix:` - Bug fixes, broken links
- `Docs:` - Documentation improvements
- `Remove:` - Removing outdated content

### 5. Push and Create PR

```bash
git push origin your-branch-name
```

Then create a Pull Request on GitHub.

## Quality Guidelines

### For Tool Entries

- **Accuracy** - Verify all claims
- **Completeness** - Include all relevant sections
- **Working examples** - Test code snippets
- **Valid links** - Check all URLs

### For Code Examples

- **Tested** - Verify code works
- **Commented** - Explain complex parts
- **Complete** - Include imports and setup
- **Minimal** - Keep examples concise

### For Documentation

- **Clear** - Use simple language
- **Structured** - Use headings and lists
- **Consistent** - Follow existing style
- **Helpful** - Focus on user needs

## What We're Looking For

### Good Contributions

- Tools that run 100% locally
- Privacy-focused applications
- Well-documented projects
- Active, maintained projects
- Unique or underserved use cases

### What to Avoid

- Cloud-only services (unless self-hostable)
- Abandoned projects (no updates in 2+ years)
- Duplicate entries
- Marketing content

## Content Guidelines

### Language

- Use clear, technical writing
- Avoid marketing speak
- Be objective about pros/cons
- Use American English spelling

### Formatting

- Use consistent Markdown formatting
- Follow existing table formats
- Use code blocks for commands
- Include language hints (```python, ```bash)

### Links

- Link to official sources
- Prefer HTTPS URLs
- Include multiple links (website, GitHub, docs)
- Verify links before submitting

## Review Process

1. **Automated checks** - Links, formatting
2. **Content review** - Accuracy, relevance
3. **Style review** - Formatting, language
4. **Merge** - Once approved

Reviews typically take 2-5 days.

## Code of Conduct

### Our Standards

- Be respectful and inclusive
- Focus on constructive feedback
- Accept criticism gracefully
- Help others learn

### Unacceptable Behavior

- Harassment or discrimination
- Trolling or insults
- Spam or self-promotion
- Off-topic content

## Questions?

- **GitHub Issues** - For bugs and feature requests
- **GitHub Discussions** - For questions and ideas
- **Pull Request comments** - For PR-specific questions

## Recognition

Contributors are recognized in:
- Pull request acknowledgments
- Release notes for major additions
- README acknowledgments section

Thank you for helping make this resource better for everyone!

---

## License

By contributing, you agree that your contributions will be licensed under the MIT License.
