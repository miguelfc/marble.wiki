## Function

This preprocessor performs the following to the message:

1. All URLs are converted to the "_URL_" string.
2. "\n" are replaced by " ".
3. "\r" are removed.
4. The following regex replacements are performed:
4.1. "([\\(\\)\"-])" --> " "
4.2. "\\.+", "." --> "."
4.3. "[ \t]+" --> " "
5. Message is converted to lowercase.

## Usage

No options are available.

Example call:

```json
{
    "name": "preprocessor-simple",
    "options": {}
  }
```