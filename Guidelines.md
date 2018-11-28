File Naming Convention: `PhilaComponentName.vue`

### Components must be:
- single file (template, script, style)
- self-contained
- independent of the store

### Component props must have a:
- type
- default value

### Components styling
Components should inherit most styles from the [phila standards css package](https://www.npmjs.com/package/@cityofphiladelphia/phila-app-css). Extra style should be contained within the component itself.

### Linting

ESLint: `babel-eslint`

#### Custom linting rules:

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

