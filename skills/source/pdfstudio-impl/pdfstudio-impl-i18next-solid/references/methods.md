# Methods Reference — i18next + SolidJS Integration

## Core Functions

### `useTranslation(ns?: string | string[])`

**File**: `js/i18n/useTranslation.js`

Returns `{ t, i18n, language }` where:
- `t(key, options?)` — Translates a key with reactive SolidJS tracking and digit conversion
- `i18n` — The raw i18next instance (for advanced use cases)
- `language` — The SolidJS signal getter for current language code

**Default namespace**: `'common'`

```jsx
const { t } = useTranslation('ribbon');
const { t } = useTranslation(['dialogs', 'common']);  // Multiple namespaces
const { t } = useTranslation();                        // Uses 'common'
```

### `changeLanguage(lang: string)`

**File**: `js/i18n/useTranslation.js`

Changes the active language. Handles the special `'auto'` value by re-detecting from browser settings.

- Strips region codes: `'en-US'` becomes `'en'`
- Validates against bundled languages
- Falls back to `'en'` if detected language is not supported

```javascript
changeLanguage('nl');      // Switch to Dutch
changeLanguage('auto');    // Re-detect from browser
```

### `localizeNumber(num: number)`

**File**: `js/i18n/useTranslation.js`

Converts a number to a string with locale-appropriate digits. ALWAYS use this for standalone number display in UI elements.

- For `fa` (Farsi): converts to `۰۱۲۳۴۵۶۷۸۹`
- For `ar` (Arabic): converts to `٠١٢٣٤٥٦٧٨٩`
- For all other languages: returns the number as-is

```javascript
localizeNumber(42);  // '42' or '۴۲' or '٤٢' depending on language
```

### `isRTL(lang: string)`

**File**: `js/i18n/config.js`

Returns `true` if the language code is in the `RTL_LANGUAGES` array (`['ar', 'fa', 'he', 'ur']`).

```javascript
isRTL('ar');  // true
isRTL('en');  // false
```

### `convertDigits(str: string, lang: string)` (internal)

**File**: `js/i18n/useTranslation.js`

Internal function called automatically by `t()` and `localizeNumber()`. Replaces ASCII digits with Farsi or Arabic Unicode digits when the language is `'fa'` or `'ar'`.

## i18next Instance Methods (Used in Vanilla JS)

### `i18next.t(key, options?)`

Direct translation without SolidJS reactivity. Used in vanilla JS code.

```javascript
import i18next from '../i18n/config.js';
i18next.t('failedToLoadPdf', { error: error.message });
i18next.t('save', { ns: 'ribbon' });
```

### `i18next.language`

The current language code. Read-only in practice — ALWAYS use `changeLanguage()` to set it.

## Configuration Objects

### `LANGUAGES` Array

**File**: `js/i18n/config.js`

Array of 38 objects (37 languages + `'auto'`). Each object has:
- `code: string` — ISO 639-1 language code (or `'auto'`)
- `name: string` — Native language name (e.g., `'Nederlands'`)
- `englishName: string` — English name (e.g., `'Dutch'`)
- `dir?: 'rtl'` — Present ONLY for RTL languages

### `RTL_LANGUAGES` Array

**File**: `js/i18n/config.js`

```javascript
export const RTL_LANGUAGES = ['ar', 'fa', 'he', 'ur'];
```

### `ns` Array

**File**: `js/i18n/config.js`

```javascript
const ns = ['common', 'ribbon', 'preferences', 'dialogs', 'appMenu', 'properties', 'context', 'statusbar'];
```

## i18next Init Resources Structure

Each language entry in `resources` maps namespace names to imported JSON modules:

```javascript
en: {
  common: enCommon,
  ribbon: enRibbon,
  preferences: enPreferences,
  dialogs: enDialogs,
  appMenu: enAppMenu,
  properties: enProperties,
  context: enContext,
  statusbar: enStatusbar
}
```

ALWAYS replicate this exact structure when adding a new language.
