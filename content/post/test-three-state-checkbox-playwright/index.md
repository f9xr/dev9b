---
title: "Test a three-state checkbox in Playwright without mistaking mixed for unchecked"
description: "A small browser test distinguishes unchecked, mixed and checked selections, then verifies the derived UI after reload and remote Chrome resume."
slug: test-three-state-checkbox-playwright
date: 2026-12-07
image: cover.jpg
author: Cloudbrowser Team
categories:
    - Tutorials
tags:
    - playwright
    - automation
    - testing
    - accessibility
---

A checkbox that represents an entire group of records has three meaningful states, even though its `checked` property has only two values. If one of two underlying records is selected, the group checkbox should appear mixed. An automation check that only asks whether the group checkbox is checked can mistake that partially selected group for a completely empty selection.

This guide uses a small native HTML control, an isolated synthetic page, and Playwright to test the difference. It also demonstrates why a fresh document after a browser restart needs to reconstruct derived UI state from the saved data.

<!--more-->

## Build a controlled fixture

The example represents two fictional records. Choose a different key per fixture to keep tests independent. No real application records, credentials, or external site are involved.

Save this as `tri-state.html`:

```html
<!doctype html>
<html lang="en">
<meta charset="utf-8">
<title>Selection example</title>
<h1>Filter example</h1>
<fieldset>
  <legend>Select records</legend>
  <label><input type="checkbox" id="all">All records</label>
  <label><input type="checkbox" id="a">Record A</label>
  <label><input type="checkbox" id="b">Record B</label>
</fieldset>
<script>
const all = document.querySelector('#all');
const records = [...document.querySelectorAll('#a,#b')];

function update() {
  const n = records.filter(x => x.checked).length;
  all.checked = n === records.length;
  all.indeterminate = n > 0 && n < records.length;
  localStorage.setItem('selected', JSON.stringify(
    records.filter(x => x.checked).map(x => x.id)
  ));
}

const saved = JSON.parse(localStorage.getItem('selected') || '[]');
for (const el of records) {
  el.checked = saved.includes(el.id);
  el.addEventListener('change', update);
}
all.addEventListener('change', () => {
  for (const el of records) el.checked = all.checked;
  update();
});
update();
</script>
</html>
```

The browser's native [indeterminate property](https://developer.mozilla.org/en-US/docs/Web/API/HTMLInputElement/indeterminate) is independent of its checkedness. We store the selected record identifiers, not the visual dash. On initialization the parent control is derived from the children.

## Measure the states, not only the boolean

Install Playwright (`npm install playwright`) in a disposable local Node project, then use `npx playwright install chromium` if a matching local binary is not installed. The following is a `test.cjs` file in the same directory as the HTML fixture. It intercepts the invented origin locally so no test web server is needed:

```js
const { chromium } = require('playwright');
const { readFileSync } = require('node:fs');
const assert = require('node:assert/strict');

(async () => {
  const browser = await chromium.launch();
  const context = await browser.newContext();
  const page = await context.newPage();
  const url = 'https://example.invalid/tri-state';
  await page.route(url, route => route.fulfill({
    contentType: 'text/html',
    body: readFileSync('tri-state.html', 'utf8')
  }));

  const group = page.getByRole('checkbox', { name: 'All records' });
  async function expectState(checked, mixed, selected) {
    assert.deepEqual(await group.evaluate(el => ({
      checked: el.checked,
      indeterminate: el.indeterminate
    })), { checked, indeterminate: mixed });
    assert.equal(await group.isChecked(), checked);
    if (mixed) assert.match(await group.ariaSnapshot(), /checked=mixed/);
    assert.deepEqual(await page.evaluate(() => JSON.parse(
      localStorage.getItem('selected') || '[]'
    )), selected);
  }

  try {
    await page.goto(url);
    await expectState(false, false, []);
    await page.getByRole('checkbox', { name: 'Record A' }).check();
    await expectState(false, true, ['a']);
    await page.reload();
    await expectState(false, true, ['a']);
    await page.getByRole('checkbox', { name: 'Record B' }).check();
    await expectState(true, false, ['a', 'b']);
    await group.uncheck();
    await expectState(false, false, []);
  } finally {
    await browser.close();
  }
})();
```

Observe how `group.isChecked()` is false for both nothing selected and the partially selected state. The two-property assertion separates these cases. The accessibility snapshot adds a separate indication of the mixed state. Checking the snapshot is useful, but it does not replace a test of the underlying record selection. In this exercise we also verified the exact stored record identifiers at each transition.

| Selection | checked | indeterminate | isChecked() |
|---|---:|---:|---:|
| None | false | false | false |
| A only | false | true | false |
| A and B | true | false | true |
| Clear all | false | false | false |

The route is used only for this invented document. It is not a pattern for substituting responses from an untrusted third-party page.

## Re-run it against a persistent browser

A local launch is sufficient for the main lesson. If your testing system attaches to an already-running Chromium over CDP, use the same fixture in a dedicated test browser. The connection is different but the test should still ask what the application actually restored; don't infer the answer from the browser connection's success.

For an example of a provider addressing that workflow, see [Cloudbrowser's browser lifecycle reference](https://cloudbrowser.tv/docs/browsers). Browser providers differ in what their lifecycle operations persist, so inspect the provider's documentation. With Playwright, `chromium.connectOverCDP()` attaches to an existing Chromium browser; it is different from launching a new browser.

On December 7, 2026, using Playwright 1.65.2, local Chrome 158.0.8127.108 and remote Chrome 158.0.8127.88 passed the fixture. In the remote fixture, we used an authorized disposable Cloudbrowser browser with external networking disabled, then checked the five states above. We selected A once more, closed the test tab, paused and resumed the browser, attached again through a new client connection and opened a fresh document on the same synthetic origin. The page restored the saved identifier and re-derived the mixed control. Finally, the test environment was deleted.

The key distinction is that the recreated document runs `update()` again. Browser profile persistence is not a promise that a DOM node, a script's heap, or the old visual checkbox survives a restart. If an application instead stores the dash itself without reconstructing it from the selection, a new screen can disagree with the saved records.

## Use this in acceptance tests

Keep the fixture local and synthetic until you know precisely which state passes or fails. In a real application, align the checks with the requirement:

- Verify none, some, and all selected cases.
- Assert the actual selected records or count as well as the presentation.
- Verify a fresh document derives the state from its saved data, if that is part of the product's behavior.
- Check the same mixed state through the accessibility representation.
- Distinguish the persistence of data from the reconstruction of visual state.

The experiment covers a native checkbox in Chromium, not every custom checkbox implementation, browser engine, or assistive technology. For a custom widget, also check its own ARIA semantics and keyboard behavior. Use the [Playwright locator reference](https://playwright.dev/docs/api/class-locator) for the exact locator and assertion APIs.

Disclosure: This original synthetic experiment and article were prepared by the Cloudbrowser team using AI assistance; the authors are affiliated with the example browser provider. The provider is optional and the local test requires no Cloudbrowser account. Editorial review is independent.
