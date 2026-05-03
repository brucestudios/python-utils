# Python Utils

A collection of useful Python utility functions for common tasks.

## Features

- String manipulation utilities
- List and collection helpers
- Date and time helpers
- File system utilities
- Data validation functions

## Installation

```bash
pip install python-utils
```

## Usage

```python
from python_utils import strings, lists, dates, files, validation

# String utilities
result = strings.capitalize_words("hello world")
# Returns: "Hello World"

# List utilities
result = lists.flatten([[1, 2], [3, 4]])
# Returns: [1, 2, 3, 4]

# Date utilities
result = dates.add_days("2023-01-01", 10)
# Returns: "2023-01-11"

# File utilities
result = files.read_json("data.json")
# Returns: parsed JSON data

# Validation
result = validation.is_email("test@example.com")
# Returns: True
```

## API Reference

### strings
- `capitalize_words(text: str) -> str`
- `reverse_string(text: str) -> str`
- `is_palindrome(text: str) -> bool`
- `remove_whitespace(text: str) -> str`

### lists
- `flatten(list_of_lists: List[List[T]]) -> List[T]`
- `unique(items: List[T]) -> List[T]`
- `chunk(items: List[T], size: int) -> List[List[T]]`
- `group_by(items: List[T], key_func: Callable[[T], Any]) -> Dict[Any, List[T]]`

### dates
- `add_days(date_str: str, days: int) -> str`
- `subtract_days(date_str: str, days: int) -> str`
- `days_between(date1: str, date2: str) -> int`
- `is_leap_year(year: int) -> bool`

### files
- `read_json(filepath: str) -> Any`
- `write_json(data: Any, filepath: str) -> None`
- `read_csv(filepath: str) -> List[Dict[str, str]]`
- `write_csv(data: List[Dict[str, str]], filepath: str) -> None`
- `ensure_dir(filepath: str) -> None`
- `list_files(directory: str, extension: str = None) -> List[str]`

### validation
- `is_email(email: str) -> bool`
- `is_url(url: str) -> bool`
- `is_alpha(text: str) -> bool`
- `is_alphanumeric(text: str) -> bool`
- `is_strong_password(password: str) -> bool`

## Development

### Running Tests

```bash
pytest
```

### Building

```bash
python -m build
```

### Publishing

```bash
twine upload dist/*
```

## License

MIT