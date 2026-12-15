# Changelog

## 1.1.8 (Unreleased)

- Add support for Node.js 24. Azure DevOps no longer supports Node.js 20 and shows a deprecation warning for tasks that run on it. The Node.js 16 and 20 handlers are kept for older self-hosted agents.
- Upgrade `azure-pipelines-task-lib` to 5.x, which adds Node.js 24 support.
- Run CI on Node.js 24.

## 1.1.7

- Handle PR threads without a source property when looking for an existing Pulumi thread (#187)
- Update npm dependencies

## 1.1.6

- Add support for Node.js 20 and drop support for Node.js 10
- Add support for ARM64 runners

## 1.1.5

- When searching for comments from the pulumi tool, filter out threads without "source" set.
