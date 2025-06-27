# Git Wiki Builder FAQ

Welcome to the Git Wiki Builder FAQ! Here, we address common questions and issues related to installation, configuration, usage, troubleshooting, and more. If you have any further questions, feel free to check the links to our detailed documentation or reach out for support.

## 📦 Installation & Setup

### Q1: How do I install Git Wiki Builder?
**A:** You can install Git Wiki Builder using pip. Run the following command in your terminal:

```bash
pip install git-wiki-builder
```

### Q2: What are the prerequisites for installing Git Wiki Builder?
**A:** Git Wiki Builder requires Python 3.8 or higher. Ensure you have Python installed on your system. You can download it from the [official Python website](https://www.python.org/downloads/).

### Q3: How do I set up Git Wiki Builder in my repository?
**A:** You can set up Git Wiki Builder with a one-command setup. Run the following command in your repository root:

```bash
curl -sSL https://raw.githubusercontent.com/example/git-wiki-builder/main/setup-wiki.sh | bash
```

Alternatively, you can manually create the workflow file as described in the [Quick Start Guide](#quick-start).

## ⚙️ Configuration

### Q4: How can I customize the configuration for Git Wiki Builder?
**A:** You can create a `.git-wiki-builder.yml` file in your project root to customize settings such as AI provider, model, and wiki structure. Here’s an example configuration:

```yaml
ai:
  provider: "github"
  model: "gpt-4o-mini"

wiki_structure:
  "Home": ["overview", "quick_start"]
  "Documentation": ["user_guide", "api_docs"]
```

### Q5: Can I use custom prompts for generating wiki content?
**A:** Yes! You can create a `custom-prompts.yml` file to define your own prompts. Use the `--prompt-file` option when running Git Wiki Builder to apply your custom prompts.

## 🛠️ Usage

### Q6: How do I generate the wiki documentation?
**A:** To generate the wiki documentation, run the following command in your repository:

```bash
git-wiki-builder
```

### Q7: What happens if I want to test the generation locally before publishing?
**A:** You can perform a dry run to test the generation without publishing by using the `--dry-run` option:

```bash
git-wiki-builder --dry-run --output-dir ./wiki-preview
```

## 🚨 Troubleshooting

### Q8: What should I do if the wiki is not generating?
**A:** Here are some steps to troubleshoot:
1. Ensure that the Wiki feature is enabled in your repository settings (Settings → Features → Wikis).
2. Check the workflow logs in the Actions tab of your repository for any errors.
3. Test locally with verbose logging to identify issues:

```bash
git-wiki-builder --dry-run --verbose
```

### Q9: How can I resolve markdown validation errors?
**A:** If you encounter markdown validation errors, you can either fix the errors manually or skip validation by using the `--skip-validation` option:

```bash
git-wiki-builder --skip-validation
```

## ⚡ Performance & Compatibility

### Q10: Does Git Wiki Builder support private repositories?
**A:** Yes, Git Wiki Builder can be used with private repositories, but you will need to configure an alternative AI provider (like OpenAI or Anthropic) with the appropriate API keys.

### Q11: What project types are supported?
**A:** Git Wiki Builder works with any project but provides enhanced support for Python, Node.js, Docker, APIs, CI/CD, and databases.

## 🔒 Security & Privacy

### Q12: How does Git Wiki Builder handle sensitive information?
**A:** Ensure that sensitive information, such as API keys, is stored in environment variables and not hard-coded in your configuration files. Use GitHub Secrets for storing sensitive data when using GitHub Actions.

## 🔗 Integration & API

### Q13: How can I integrate Git Wiki Builder with GitHub Actions?
**A:** You can create a workflow file in `.github/workflows/wiki.yml` to automate the wiki generation process on code changes. Refer to the [Quick Start Guide](#quick-start) for detailed instructions.

## 📚 Best Practices

### Q14: What are some best practices for using Git Wiki Builder?
**A:** 
- Keep your README and documentation files well-organized and up-to-date.
- Use custom prompts to tailor the generated content to your project's needs.
- Regularly review and refine your configuration settings.
- Test locally before pushing changes to ensure everything works as expected.

## 📖 Additional Resources

For more detailed information, please refer to the following resources:
- [Full Documentation](https://github.com/example/git-wiki-builder/wiki)
- [Report Issues](https://github.com/example/git-wiki-builder/issues)
- [GitHub Discussions](https://github.com/example/git-wiki-builder/discussions)

If you have any other questions, feel free to reach out for support!