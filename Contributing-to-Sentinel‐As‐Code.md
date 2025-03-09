# Contributing to Sentinel-As-Code

Thank you for your interest in contributing to the Sentinel-As-Code project! This document provides guidelines and instructions for contributing to make the process smooth and effective for everyone involved.

## Code of Conduct

This project adheres to a Code of Conduct that all contributors are expected to follow. By participating, you are expected to uphold this code. Please report unacceptable behaviour to the project maintainers.

## How Can I Contribute?

### Reporting Bugs

Before creating a bug report:
- Check the issue tracker to see if the problem has already been reported
- Gather information about your environment (OS, PowerShell version, Azure CLI version)

When submitting a bug report:
- Use a clear and descriptive title
- Describe the exact steps to reproduce the issue
- Explain the expected behaviour and what actually happened
- Include any error messages or screenshots
- Provide context about your configuration

### Suggesting Enhancements

Enhancement suggestions are tracked as GitHub issues. When creating an enhancement suggestion:
- Use a clear and descriptive title
- Provide a detailed description of the proposed functionality
- Explain why this enhancement would be useful
- Suggest an implementation approach if possible

### Pull Requests

- Fork the repository and create a branch from `main`
- Follow the coding standards and conventions used in the project
- Include appropriate tests for your changes
- Update documentation to reflect any changes
- Submit your pull request with a clear description of the changes

## Development Setup

1. Clone the repository
   ```
   git clone https://github.com/yourusername/Sentinel-As-Code.git
   cd Sentinel-As-Code
   ```

2. Set up your development environment
   - Install PowerShell 7.1+
   - Install the Azure PowerShell module: `Install-Module -Name Az`
   - Install Azure CLI: https://docs.microsoft.com/en-us/cli/azure/install-azure-cli
   - Install Bicep CLI: https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/install

3. Create a branch for your changes
   ```
   git checkout -b feature/your-feature-name
   ```

## Coding Standards

### PowerShell Guidelines

- Use consistent indentation (4 spaces)
- Follow [[PowerShell Best Practices](https://docs.microsoft.com/en-us/powershell/scripting/developer/cmdlet/cmdlet-development-guidelines)](https://docs.microsoft.com/en-us/powershell/scripting/developer/cmdlet/cmdlet-development-guidelines)
- Use proper verb-noun naming for functions
- Include comment-based help for all functions
- Use proper error handling with try/catch blocks
- Follow the existing code formatting style

### Bicep Guidelines

- Use consistent indentation (2 spaces)
- Include descriptive comments for resources
- Use parameters for any values that might change
- Follow the [[Bicep style guide](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/style-guide)](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/style-guide)

## Testing

- Test your changes in a clean environment
- Ensure existing functionality is not broken
- For significant changes, provide test cases or examples
- Verify your code works with both Azure Commercial and Azure Government clouds

## Documentation

- Update README.md if necessary
- Add comments to explain complex code sections
- Update any affected documentation in the /docs folder
- Ensure parameter descriptions are clear and accurate

## Pull Request Process

1. Update the README.md or documentation with details of changes
2. Update the version number in relevant files following [[Semantic Versioning](https://semver.org/)](https://semver.org/)
3. The PR will be merged once it receives approval from maintainers
4. Ensure all automated checks pass

## Communication

- For quick questions, create a discussion in the GitHub repository
- For more complex discussions, open an issue
- Be respectful and considerate in all communications

## Recognition

Contributors will be acknowledged in the project documentation.

Thank you for contributing to Sentinel-As-Code!