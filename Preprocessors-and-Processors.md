Marble comes with a set of peprocessors and processors, that could be called from a processor job.

An example instruction call is shown below:

```json
	
[
  {
    "name": "preprocessor-simple",
    "options": {}
  },
  {
    "name": "processor-simple",
    "options": {
      "relatedWords": [
        "camera"
      ]
    }
  }
]
```

Each section is called after the previous one in the order they appear in the call. Each processor and preprocessor has its own set of configuration parameters, depending on its functions and properties.

## Preprocessors

- [[marble-preprocessor-simple]]

## Processors

- [[marble-processor-simple]]
- [[marble-processor-stanford]]
 