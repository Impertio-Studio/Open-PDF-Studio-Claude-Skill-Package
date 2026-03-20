# Examples — i18next + SolidJS Integration

## Example 1: Add a New Translation Key

**Scenario**: Add a "Zoom to fit" button label to the ribbon.

### Step 1: Add to English namespace file

File: `js/i18n/locales/en/ribbon.json`
```json
{
  "zoomToFit": "Zoom to Fit"
}
```

### Step 2: Add to ALL other 36 language files

File: `js/i18n/locales/nl/ribbon.json`
```json
{
  "zoomToFit": "Passend maken"
}
```

File: `js/i18n/locales/fr/ribbon.json`
```json
{
  "zoomToFit": "Ajuster à la page"
}
```

Repeat for all 37 languages. For languages without a translation, use the English string as placeholder.

### Step 3: Use in SolidJS component

```jsx
import { useTranslation } from '../../i18n/useTranslation.js';

function ZoomButton() {
  const { t } = useTranslation('ribbon');
  return <button title={t('zoomToFit')}>{t('zoomToFit')}</button>;
}
```

## Example 2: Add a New Language (e.g., Amharic)

### Step 1: Create locale directory and 8 JSON files

```
js/i18n/locales/am/
  common.json
  ribbon.json
  preferences.json
  dialogs.json
  appMenu.json
  properties.json
  context.json
  statusbar.json
```

### Step 2: Add imports to config.js

```javascript
// Amharic translations
import amCommon from './locales/am/common.json';
import amRibbon from './locales/am/ribbon.json';
import amPreferences from './locales/am/preferences.json';
import amDialogs from './locales/am/dialogs.json';
import amAppMenu from './locales/am/appMenu.json';
import amProperties from './locales/am/properties.json';
import amContext from './locales/am/context.json';
import amStatusbar from './locales/am/statusbar.json';
```

### Step 3: Add to resources in init()

```javascript
am: { common: amCommon, ribbon: amRibbon, preferences: amPreferences, dialogs: amDialogs, appMenu: amAppMenu, properties: amProperties, context: amContext, statusbar: amStatusbar },
```

### Step 4: Add to LANGUAGES array

```javascript
{ code: 'am', name: 'አማርኛ', englishName: 'Amharic' },
```

### Step 5 (if RTL): Add to RTL_LANGUAGES

Amharic is LTR, so this step is skipped. For an RTL language, add the code to:
```javascript
export const RTL_LANGUAGES = ['ar', 'fa', 'he', 'ur', 'NEW_CODE'];
```

## Example 3: Use Translation with Interpolation

### Translation file

File: `js/i18n/locales/en/common.json`
```json
{
  "pageCount": "Page {{current}} of {{total}}"
}
```

### SolidJS component

```jsx
const { t } = useTranslation();
return <span>{t('pageCount', { current: 3, total: 10 })}</span>;
// Output: "Page 3 of 10"
// In Farsi: "صفحه ۳ از ۱۰" (digits auto-converted)
```

## Example 4: Display Standalone Numbers

```jsx
import { localizeNumber } from '../../i18n/useTranslation.js';

function PageIndicator(props) {
  return <span>{localizeNumber(props.pageNum)}</span>;
}
```

## Example 5: Use Translation in Vanilla JS

```javascript
import i18next from '../i18n/config.js';
import { showMessage } from '../bridge.js';

// Error handling in vanilla JS code
try {
  await savePDF();
} catch (err) {
  showMessage(i18next.t('failedToSavePdf', { error: err.message }));
}
```

Note: This does NOT create a reactive subscription. The string is resolved once. This is correct for imperative error handling.

## Example 6: Conditionally Render Based on Language Direction

```jsx
import { useTranslation } from '../../i18n/useTranslation.js';
import { isRTL } from '../../i18n/config.js';

function DirectionalIcon() {
  const { language } = useTranslation();
  return (
    <span class={isRTL(language()) ? 'icon-rtl' : 'icon-ltr'}>
      →
    </span>
  );
}
```
