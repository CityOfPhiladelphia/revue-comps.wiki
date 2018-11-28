File Naming Convention: `PhilaComponentName.vue`

### Components must:
- be single file (template, script, style)
- be self-contained
- be independent of the store
- have a readme file with name/desc/dependencies

### Component props must have a:
- type
- default value

### Components styling
Components should inherit most styles from the [phila standards css package](https://www.npmjs.com/package/@cityofphiladelphia/phila-app-css). Extra style should be contained within the component itself.

###

### Linting

ESLint: `babel-eslint`

#### Custom linting rules:

```
rules: {
  'vue/name-property-casing': ['error', 'PascalCase|kebab-case'],
  'jsx-quotes': ['error', 'prefer-single'],
  'semi': ['error', 'never'],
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

