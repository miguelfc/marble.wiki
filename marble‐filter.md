``## Type

Filter.

## Function

This filter uses date ranges to remove posts from processing actions.

## Usage

### Options

*fromDate*: Only posts with created date after this variable's value will be allowed. Date format should comply with `YYYY-MM-DDThh:mm:ss` or `YYYY-MM-DD` formats.

*toDate*: Only posts with created date before this variable's value will be allowed. Date format should comply with `YYYY-MM-DDThh:mm:ss` or `YYYY-MM-DD` formats.

### Example Recipe

```json
{
  "name": "filter",
  "options": {
    "fromDate": "2017-01-01",
    "toDate": "2017-02-27T23:00:00"
  }
}
```