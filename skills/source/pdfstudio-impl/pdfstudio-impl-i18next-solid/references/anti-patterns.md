# Anti-Patterns — i18next + SolidJS Integration

## Anti-Pattern 1: Updating Only Some Language Files

**WRONG** — Adding a key to English and a few other languages:
```
locales/en/ribbon.json  ← key added
locales/nl/ribbon.json  ← key added
locales/fr/ribbon.json  ← forgot
locales/de/ribbon.json  ← forgot
... 33 more files forgotten
```

**WHY THIS FAILS**: While i18next falls back to English for missing keys, incomplete files create confusion for translators and make it impossible to track translation coverage. Contributors looking at a language file assume it is complete.

**CORRECT**: ALWAYS add the key to ALL 37 language files. Use the English string as placeholder for untranslated languages.

## Anti-Pattern 2: Calling i18next.changeLanguage() Directly

**WRONG**:
```javascript
import i18next from '../i18n/config.js';
i18next.changeLanguage('nl');
```

**WHY THIS FAILS**: The exported `changeLanguage()` function in `useTranslation.js` handles the special `'auto'` value, strips region codes (`en-US` → `en`), and validates against actually bundled languages. Bypassing it risks setting an unsupported language code.

**CORRECT**:
```javascript
import { changeLanguage } from '../i18n/useTranslation.js';
changeLanguage('nl');
```

## Anti-Pattern 3: Removing the `language()` Call from `t()`

**WRONG** — "Optimizing" by removing the seemingly unused `language()` read:
```javascript
const t = (key, options) => {
  // Removed language() call because we don't need digit conversion for this component
  return i18next.t(key, { ns: namespaces[0], ...options });
};
```

**WHY THIS FAILS**: The `language()` call creates the SolidJS reactive dependency. Without it, components using this `t()` function will NOT re-render when the language changes. The UI will show stale translations until the component is remounted.

**CORRECT**: ALWAYS keep the `language()` read inside `t()`:
```javascript
const t = (key, options) => {
  const lang = language();    // MUST read this signal for reactivity
  const result = i18next.t(key, { ns: namespaces[0], ...options });
  return convertDigits(result, lang);
};
```

## Anti-Pattern 4: Using Nested Keys in Translation Files

**WRONG**:
```json
{
  "toolbar": {
    "save": "Save",
    "open": "Open"
  }
}
```

**WHY THIS FAILS**: All translation files in this project use flat key structures. Introducing nesting breaks the convention and makes key lookup inconsistent across the codebase.

**CORRECT**:
```json
{
  "toolbarSave": "Save",
  "toolbarOpen": "Open"
}
```

## Anti-Pattern 5: Lazy-Loading Language Bundles

**WRONG**:
```javascript
const loadLanguage = async (lang) => {
  const module = await import(`./locales/${lang}/common.json`);
  i18next.addResourceBundle(lang, 'common', module.default);
};
```

**WHY THIS FAILS**: The architecture uses static imports for ALL 37 languages. All bundles are included in the Vite build output. Mixing lazy and static loading creates inconsistent behavior — some languages available immediately, others requiring async loading and causing UI flashes.

**CORRECT**: ALWAYS use static imports in `config.js`. Accept the bundle size trade-off.

## Anti-Pattern 6: Forgetting RTL Configuration for New RTL Languages

**WRONG** — Adding Pashto without RTL configuration:
```javascript
// In LANGUAGES array
{ code: 'ps', name: 'پښتو', englishName: 'Pashto' },  // Missing dir: 'rtl'

// RTL_LANGUAGES not updated
export const RTL_LANGUAGES = ['ar', 'fa', 'he', 'ur'];  // 'ps' missing
```

**WHY THIS FAILS**: The `isRTL()` check will return `false` for Pashto. The `<html>` element will have `dir="ltr"`, causing the entire UI to render left-to-right for a right-to-left language.

**CORRECT**:
```javascript
{ code: 'ps', name: 'پښتو', englishName: 'Pashto', dir: 'rtl' },
export const RTL_LANGUAGES = ['ar', 'fa', 'he', 'ur', 'ps'];
```

## Anti-Pattern 7: Using `t()` Outside Reactive Context

**WRONG** — Calling `t()` at module top level:
```javascript
const { t } = useTranslation('common');
const LABEL = t('save');  // Resolved once at module load time

function SaveButton() {
  return <button>{LABEL}</button>;  // Never updates on language change
}
```

**WHY THIS FAILS**: The `t()` call at top level resolves immediately and stores the string. It is not called again when the language changes because it is outside the reactive render cycle.

**CORRECT**:
```javascript
function SaveButton() {
  const { t } = useTranslation('common');
  return <button>{t('save')}</button>;  // Called during render = reactive
}
```

## Anti-Pattern 8: Hardcoding Numbers Without Localization

**WRONG**:
```jsx
<span>Page {currentPage} of {totalPages}</span>
```

**WHY THIS FAILS**: In Farsi and Arabic, digits must be converted to local numerals. Hardcoded Western digits display incorrectly.

**CORRECT** — Use interpolation in translation string:
```jsx
const { t } = useTranslation();
<span>{t('pageCount', { current: currentPage, total: totalPages })}</span>
```

Or for standalone numbers:
```jsx
import { localizeNumber } from '../../i18n/useTranslation.js';
<span>{localizeNumber(currentPage)}</span>
```
