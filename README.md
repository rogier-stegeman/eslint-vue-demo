# ESLint Vue Demo

Minimal repository demonstrating the `vue/define-props-destructuring` rule from eslint-plugin-vue.

## Setup

```bash
npm install
```

## Run ESLint

```bash
npm run lint
```

## Files

- `correct.vue` - ✅ Passes the rule (uses destructuring with defineProps)
- `incorrect.vue` - ❌ Violates the rule (doesn't use destructuring)

## Rule

The `vue/define-props-destructuring` rule enforces the use of destructuring assignment when using `defineProps()` in Vue 3 setup scripts.
