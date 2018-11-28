File Naming Convention: `PhilaComponentName`

ESLint: `babel-eslint`

### Custom linting rules:

```
rules: {
  'jsx-quotes': ["error", "prefer-single"],
  'semi': ["error", "never"],
  'no-console': process.env.NODE_ENV === 'production' ? 'error' : 'off',
  'no-debugger': process.env.NODE_ENV === 'production' ? 'error' : 'off',
  'vue/max-attributes-per-line': 'off',
  'vue/html-self-closing': ['error', {
    'html': {
      'void': 'never',
        'normal': 'never',
        'component': 'always'
      },
      'svg': 'always',
      'math': 'always'
   }]
}
```

### Component props must have a:
- type
- default value

