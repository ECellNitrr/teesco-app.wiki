# Commit Message Structure

Syntax for a commit message is:

**type: message**

---

**Message:**
1. The message should say what the commit is for. 
1. Use an imperative tone to describe what a commit does, rather than what it did. 
For example: use change; not changed or changes.
1. Message should be no longer than 50 characters. 
1. Should start with a capital letter


**Type** can be one of these:
1. feat: a new feature
1. fix: a bug fix
1. docs: changes to documentation
1. test: adding tests, refactoring test; no production code change
1. refactor: refactoring production code, formatting, missing semi colons etc.,

**Examples:**

feat: Create feature settings

fix: Error on wrong id to features/home/data/

docs: Update screenshots in the documentation

test: Add tests/core/utils/log_test.dart

refactor: Simplify core/utils/network_info.dart
