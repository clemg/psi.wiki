Developer documentation

## Register a new DataType in the application

### Difference between SourceStreamType and DataType

<img width="381" alt="image" src="https://github.com/clemg/psi/assets/20095813/aa0d704c-93e6-474d-972d-cc5497a623de">

SourceStreamType is the registered type in the Dataset, but this type is not directly mapped to a Type inside PsiStudio.
We need to map it.

#### Troubleshoots
- If you see the SourceStreamType and an "object" type inside DataType, it's probably due to a bad mapping, and PsiStudio don't recognize it.

### Map SourceStreamType with DataType

...