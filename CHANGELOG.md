# @dskripchenko/math

## 0.1.1

### Patch Changes

- fd42276: Types for `require()` under `moduleResolution: node16` and `nodenext`: the build also writes `dist/index.d.cts` and `exports["."].require.types` points at it. Before, a CommonJS host read `index.d.ts` as ESM ("Masquerading as ESM"). CI now also runs on Node 26 and checks the package with publint and arethetypeswrong.

## 0.1.0

### Minor Changes

- bc53830: First release: TeX math to MathML Core with no dependencies — scripts, fractions, roots, symbols, big operators, functions, stretching fences, accents, letter styles, text, spacing, colours, matrices, cases and aligned equations, macros; errors with their place; `MATH_CSS` with a math font stack.
