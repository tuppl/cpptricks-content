# C++ Tricks

This is the public repository for the content featured on [cpptricks.com](https://cpptricks.com). It is separate from the website codebase.

## Content Guidelines

- Each post should be its own `.md` file. Use kebab-case naming convention.
- Code examples must be compilable and runnable (unless you are demonstrating an error).
- Avoid long and opinionated prose.

## Validation

Validate your post's frontmatter and content with:
```
bun scripts/validate.ts
```

## Git Practices

Use these prefixes:
- `docs:` Adding and modifying documentation files such that the meaningful content has been changed. This includes modification to frontmatter.
    ```
    docs: create std::string_view doc
    ```
- `fix:` Anything to do with modification to documentation files without changing its meaningful content such as improving formatting, improving clarity, and fixing typos.
    ```
    fix: typo in structured-binding.md
    ```
- `feat:` Adding or changing what the tooling does, such as validation rules, scripts, git hooks and CI workflows.
    ```
    feat: validate requires field
    ```
- `chore:` Updating the LICENSE or README, or restructuring files and folders.
    ```
    chore: add git practices to README
    ```

Enable the pre-push hook once, so the validator runs before every push:
```
git config core.hooksPath .githooks
```

## Reporting Issues

You can create issues for reporting content issues, technical issues with the website, or suggestions.

---

Thanks for helping make cpptricks better! 🎉