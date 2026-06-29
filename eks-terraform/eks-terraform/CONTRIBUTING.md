# Contributing

Thank you for your interest in contributing! Here's how to get started.

## Getting Started

1. Fork the repository
2. Clone your fork: `git clone https://github.com/<your-username>/eks-terraform.git`
3. Create a feature branch: `git checkout -b feat/your-feature`

## Making Changes

- Follow existing code style (2-space indentation, clear resource names)
- Run `terraform fmt` before committing
- Run `terraform validate` to catch errors
- Update `README.md` if you add/change variables or outputs

## Pull Request Process

1. Ensure `terraform fmt` and `terraform validate` pass
2. Update documentation if needed
3. Describe what your PR does and why
4. Link any related issues

## Code Style

```bash
# Format all .tf files
terraform fmt -recursive

# Validate configuration
terraform validate
```

## Reporting Issues

Open a GitHub Issue with:
- What you expected
- What actually happened
- Terraform version (`terraform version`)
- AWS CLI version (`aws --version`)
