# **Week 7 – Day 4: File Uploads, Downloads and File Chooser**



40 min Theory + Practical

20 min Coding + Revision



**Goal:** Learn how to automate file uploads, file downloads and file chooser interactions using Playwright.

File handling is an important SDET interview topic because real-world applications frequently involve uploading profile pictures, documents, invoices, CSV files and downloading reports.

## **1. Understanding File Uploads**

Consider an e-commerce application where a customer can upload a profile picture or an invoice.

A typical HTML file upload element looks like this:

```html
<label for="profile">Upload Profile Picture</label>

<input
  type="file"
  id="profile"
/>
```

[Checklist to Revising Wills, Trusts, and Beneficiary Designations - DocDraft](https://images.openai.com/static-rsc-4/SiPMa7_C2O_kkMSgquy6-d5tlj5zhejmQJMdHkQjuMU_5fSdkfnY9cheivRxEnRj6geupjuPibYvfrQk-y0HdeEmZWg3dy0jSxEF4SWwRYmE6aVezaw0acEpaFvEOrDwmQCRIJirp5uNa4sfL7gh0Q3ZB_0Eq9alhb3Av_r_ftI?purpose=inline)

[docdraft.ai](https://www.docdraft.ai/blogs/checklist-to-revising-wills-trusts-and-beneficiary-designations?utm_source=chatgpt.com)

In Playwright, we use:

```typescript
await page.locator('#profile').setInputFiles(
  'tests/test-data/profile.png'
);
```

**Important API:**

`setInputFiles()` allows us to upload files without manually interacting with the operating system's file dialog.

### **1.1 Upload a single file**

```typescript
import { test, expect } from '@playwright/test';

test('Upload profile picture', async ({ page }) => {
  await page.goto('/profile');

  await page.locator('#profile').setInputFiles(
    'tests/test-data/profile.png'
  );

  await expect(
    page.getByText('profile.png')
  ).toBeVisible();
});
```

### **1.2 Upload multiple files**

Suppose the application allows users to upload multiple documents.

HTML:

```html
<input type="file" id="documents" multiple />
```

Playwright:

```typescript
await page.locator('#documents').setInputFiles([
  'tests/test-data/invoice.pdf',
  'tests/test-data/id-proof.pdf'
]);
```

### **1.3 Upload a file using a relative path**

```typescript
await page.locator('#file').setInputFiles(
  'tests/test-data/document.pdf'
);
```

The path is resolved relative to the current working directory.

For better project maintainability, keep test files in a dedicated folder.

Suggested structure:

```plaintext
playwright-project/
│
├── tests/
│   ├── file-upload.spec.ts
│   │
│   └── test-data/
│       ├── profile.png
│       ├── invoice.pdf
│       └── sample.csv
│
├── playwright.config.ts
└── package.json
```

## **2. Upload Files Using Buffer**

Sometimes we don't want to maintain physical files in the project.

For example:

- Generate a test CSV dynamically.
- Create a sample text file during execution.
- Test an API-generated document.
- Avoid maintaining many static test files.

Playwright supports uploading files using an in-memory buffer.

```typescript
import { test, expect } from '@playwright/test';

test('Upload dynamically generated file', async ({ page }) => {
  await page.goto('/upload');

  await page.locator('#file').setInputFiles({
    name: 'sample.txt',
    mimeType: 'text/plain',
    buffer: Buffer.from('Hello from Playwright')
  });

  await expect(
    page.getByText('sample.txt')
  ).toBeVisible();
});
```

### **Understand the properties**

| Property   | Meaning             |
| ---------- | ------------------- |
| `name`     | File name           |
| `mimeType` | File content type   |
| `buffer`   | Actual file content |

Some common MIME types:

| File | MIME type          |
| ---- | ------------------ |
| PDF  | `application/pdf`  |
| PNG  | `image/png`        |
| JPEG | `image/jpeg`       |
| CSV  | `text/csv`         |
| TXT  | `text/plain`       |
| JSON | `application/json` |

**Interview point:** Buffer-based uploads are useful when test data needs to be generated dynamically without creating physical files.

## **3. File Chooser Handling**

Some applications do not expose a file input directly. Instead, they show a button such as:

**Choose File**

When the user clicks it, the browser opens the operating system's file chooser.

[How to Change Account Picture in Windows 11](https://images.openai.com/static-rsc-4/ApvbDHYFgxR0EOPNPsueHdc1LJA1-PwoKi13_0iESogeCTbsa9NVClMvk_lVSpkhnoFDkNoX2N7YHZrPBjcereqTn4dNglTH9SN5ZPgeNqhFEgMS652rTKWQci6ahIy-EVzd3gjg9mUrARCQNo-G3EEgXsyQZ9tLO4qhVmvftmM?purpose=inline)

[kapilarya.com](https://www.kapilarya.com/how-to-change-account-picture-in-windows-11?utm_source=chatgpt.com)

Example HTML:

```html
<button id="uploadButton">Choose File</button>

<input type="file" id="fileInput" hidden />
```

JavaScript:

```javascript
document.getElementById('uploadButton').addEventListener('click', () => {
  document.getElementById('fileInput').click();
});
```

### **How do we handle this in Playwright?**

Use `page.waitForEvent('filechooser')`.

```typescript
import { test, expect } from '@playwright/test';

test('Upload using file chooser', async ({ page }) => {
  await page.goto('/upload');

  const fileChooserPromise = page.waitForEvent('filechooser');

  await page.getByRole('button', {
    name: 'Choose File'
  }).click();

  const fileChooser = await fileChooserPromise;

  await fileChooser.setFiles('tests/test-data/invoice.pdf');

  await expect(
    page.getByText('invoice.pdf')
  ).toBeVisible();
});
```

### **Important: Why do we create the promise before clicking?**

Correct:

```typescript
const fileChooserPromise = page.waitForEvent('filechooser');

await page.getByRole('button', { name: 'Choose File' }).click();

const fileChooser = await fileChooserPromise;
```

Incorrect:

```typescript
await page.getByRole('button', { name: 'Choose File' }).click();

const fileChooser = await page.waitForEvent('filechooser');
```

The file chooser event may happen immediately after clicking. If we register the listener afterward, we may miss the event.

**Interview tip:** Register event listeners before triggering the action that generates the event.

### **File chooser API**

| API                                | Purpose                                  |
| ---------------------------------- | ---------------------------------------- |
| `page.waitForEvent('filechooser')` | Wait for file chooser                    |
| `fileChooser.setFiles()`           | Select files                             |
| `fileChooser.isMultiple()`         | Check whether multiple files are allowed |
| `fileChooser.element()`            | Get the associated input element         |

## **4. Removing an Uploaded File**

Sometimes we need to test that users can remove an uploaded file.

Playwright also supports clearing the file input.

```typescript
await page.locator('#file').setInputFiles([]);

await expect(
  page.locator('#file')
).toHaveValue('');
```

This clears the selected files.

**Real-world scenario:** A user uploads the wrong invoice and replaces it with the correct invoice.

Test cases:

1. Upload a file.
2. Verify the uploaded file name.
3. Clear the file input.
4. Upload another file.
5. Verify the new file.

# **5. Understanding File Downloads**

Consider an e-commerce application where users can download:

- Order invoices.
- Payment receipts.
- Monthly transaction reports.
- Product catalogues.

[Download a PublishFi Invoice PDF via LemonSqueezy](https://images.openai.com/static-rsc-4/VJrICVLdu4UV1ZPZtrWFw9iR0iwjb883oVSLJegoFUbrkyCpKXixJrXK9jqY3N3qd_xYuTdAMMRddboSf0sPVwtReknsm2nlwxoA6YCGZbXGYSNGWJHVOIiJmsOYRAsRTKNuA9iNmJP8M0aVczE1kYjO6Inc7oPj0Wv0BppLnaQ?purpose=inline)

[publishfi.com](https://publishfi.com/help/account/how-to-download-invoice/?utm_source=chatgpt.com)

Example HTML:

```html
<button id="downloadInvoice">
  Download Invoice
</button>
```

When clicked, the application generates and downloads a PDF.

### **5.1 Download a file using Playwright**

Playwright provides the `download` event.

```typescript
import { test, expect } from '@playwright/test';

test('Download invoice', async ({ page }) => {
  await page.goto('/orders');

  const downloadPromise = page.waitForEvent('download');

  await page.getByRole('button', {
    name: 'Download Invoice'
  }).click();

  const download = await downloadPromise;

  console.log(download.suggestedFilename());
});
```

### **Understand the download API**

| API                             | Purpose                          |
| ------------------------------- | -------------------------------- |
| `page.waitForEvent('download')` | Wait for download                |
| `download.suggestedFilename()`  | Get suggested filename           |
| `download.saveAs(path)`         | Save downloaded file             |
| `download.failure()`            | Get download failure information |
| `download.cancel()`             | Cancel download                  |

### **5.2 Save the downloaded file**

By default, Playwright stores downloaded files in its temporary download area. To preserve a file for verification, use `saveAs()`.

```typescript
test('Download and save invoice', async ({ page }) => {
  await page.goto('/orders');

  const downloadPromise = page.waitForEvent('download');

  await page.getByRole('button', {
    name: 'Download Invoice'
  }).click();

  const download = await downloadPromise;

  await download.saveAs('test-results/invoice.pdf');

  expect(download.suggestedFilename()).toBe('invoice.pdf');
});
```

The `test-results` directory must exist if you are saving to it directly.

### **5.3 Verify downloaded file exists**

For a stronger test, verify the saved file exists.

Node.js provides the `fs` module.

```typescript
import { test, expect } from '@playwright/test';
import fs from 'node:fs';

test('Verify downloaded invoice', async ({ page }) => {
  await page.goto('/orders');

  const downloadPromise = page.waitForEvent('download');

  await page.getByRole('button', {
    name: 'Download Invoice'
  }).click();

  const download = await downloadPromise;

  const filePath = 'test-results/invoice.pdf';

  await download.saveAs(filePath);

  expect(fs.existsSync(filePath)).toBeTruthy();
});
```

**Important:** `download.saveAs()` waits for the download to complete before saving. Also, a file-existence check alone does not prove that the file contains valid invoice data. For stronger validation, inspect the file's content or metadata.

## **6. Configure Downloads in Playwright**

In `playwright.config.ts`:

```typescript
import { defineConfig } from '@playwright/test';

export default defineConfig({
  use: {
    acceptDownloads: true
  }
});
```

`acceptDownloads` is enabled by default in standard Playwright Test configurations, but explicitly configuring it can make the test setup easier to understand.

### **Important interview point**

Playwright's browser context manages downloads. Downloaded files are normally temporary and are deleted when the context that created them is closed.

Therefore, use `download.saveAs()` when the test needs to preserve the file.

# **7. Real-World SDET Scenarios**

Let's use an e-commerce application.

| Feature           | Test scenario                 | Expected result         |
| ----------------- | ----------------------------- | ----------------------- |
| Profile upload    | Upload valid PNG              | Upload succeeds         |
| Invoice upload    | Upload valid PDF              | PDF accepted            |
| Multiple upload   | Upload multiple documents     | All documents accepted  |
| Invalid upload    | Upload unsupported file       | Validation message      |
| File size         | Upload file larger than limit | File rejected           |
| Empty upload      | Submit without selecting file | Required validation     |
| File chooser      | Click Choose File             | File chooser opens      |
| File replacement  | Replace existing invoice      | New file is displayed   |
| Invoice download  | Click Download Invoice        | PDF downloads           |
| Download filename | Download invoice              | Correct filename        |
| Download content  | Open downloaded PDF           | Correct invoice details |

### **Negative test scenarios**

Pay particular attention to:

- Uploading a file with an unsupported extension.
- Uploading a file with the wrong MIME type.
- Uploading a zero-byte file.
- Uploading a file exceeding the size limit.
- Uploading a corrupted PDF.
- Uploading a file with a duplicate name.
- Downloading when the server returns an error.
- Downloading an invoice for another customer's order.

**Security perspective:** The application must validate file content, size and authorization on the server. A browser automation test should verify that invalid or unauthorized files are rejected; client-side extension checks alone are not sufficient.

# **8. Complete Practical Assignment – E-commerce Document Upload and Invoice Download**

### **Requirements**

Create a Playwright test that:

1. Opens the document upload page.
2. Uploads `invoice.pdf`.
3. Verifies the uploaded filename.
4. Removes the file.
5. Uploads it again using the file chooser.
6. Downloads an order invoice.
7. Verifies the downloaded filename.

### **Complete solution**

```typescript
import { test, expect } from '@playwright/test';
import fs from 'node:fs/promises';
import path from 'node:path';

test('Upload document and download invoice', async ({ page }) => {

  await page.goto('/documents');

  const invoicePath = path.join(
    process.cwd(),
    'tests',
    'test-data',
    'invoice.pdf'
  );

  // Step 1: Upload invoice directly
  await page.locator('#document').setInputFiles(invoicePath);

  await expect(
    page.getByText('invoice.pdf')
  ).toBeVisible();

  // Step 2: Remove uploaded file
  await page.locator('#document').setInputFiles([]);

  await expect(
    page.locator('#document')
  ).toHaveValue('');

  // Step 3: Upload through file chooser
  const fileChooserPromise = page.waitForEvent('filechooser');

  await page.getByRole('button', {
    name: 'Choose Document'
  }).click();

  const fileChooser = await fileChooserPromise;

  await fileChooser.setFiles(invoicePath);

  await expect(
    page.getByText('invoice.pdf')
  ).toBeVisible();

  // Step 4: Download invoice
  const downloadPromise = page.waitForEvent('download');

  await page.getByRole('button', {
    name: 'Download Invoice'
  }).click();

  const download = await downloadPromise;

  // Step 5: Verify filename
  expect(download.suggestedFilename()).toBe('invoice.pdf');

  // Step 6: Save downloaded file
  const downloadDirectory = path.join(
    process.cwd(),
    'test-results'
  );

  await fs.mkdir(downloadDirectory, { recursive: true });

  const downloadedFilePath = path.join(
    downloadDirectory,
    download.suggestedFilename()
  );

  await download.saveAs(downloadedFilePath);

  // Step 7: Verify file exists and is not empty
  const stats = await fs.stat(downloadedFilePath);

  expect(stats.isFile()).toBeTruthy();
  expect(stats.size).toBeGreaterThan(0);
});
```

**Note:** This test assumes the application has the specified selectors and that a test invoice exists at the given path. The download filename is also assumed to be `invoice.pdf`.

### **Expected execution flow**

```plaintext
Open Documents Page
        |
        v
Upload invoice.pdf
        |
        v
Verify uploaded file
        |
        v
Remove uploaded file
        |
        v
Open File Chooser
        |
        v
Upload invoice.pdf
        |
        v
Verify uploaded file
        |
        v
Click Download Invoice
        |
        v
Wait for Download Event
        |
        v
Verify Filename
        |
        v
Save File
        |
        v
Verify File Exists and Size
```

# **9. Common Mistakes in File Handling**

| Mistake                                                | Correct approach                              |
| ------------------------------------------------------ | --------------------------------------------- |
| Manually interacting with OS file dialog               | Use `setInputFiles()` or `filechooser`        |
| Registering file chooser listener after click          | Register before click                         |
| Not waiting for download event                         | Use `waitForEvent('download')`                |
| Assuming download is automatically saved permanently   | Use `download.saveAs()`                       |
| Using an invalid file path                             | Use `path.join()` and verify test data exists |
| Assuming filename verification proves file correctness | Verify file content too                       |
| Forgetting to clear an uploaded file                   | Use `setInputFiles([])`                       |

# **10. Interview Questions and Answers**

**Q1. How do you upload a file in Playwright?**

I use the `setInputFiles()` method on the file input locator. It allows me to upload a file directly without interacting with the operating system's file dialog.

**Q2. How do you upload multiple files?**

I pass an array of file paths to `setInputFiles()`.

```typescript
await page.locator('#files').setInputFiles([
  'tests/test-data/a.pdf',
  'tests/test-data/b.pdf'
]);
```

**Q3. What is the difference between&#x20;**`setInputFiles()`**&#x20;and&#x20;**`filechooser`**?**

- `setInputFiles()` directly sets files on an input element.
- `filechooser` handles the event triggered when the application opens a file chooser.

**Q4. How do you handle file downloads?**

I listen for the `download` event before clicking the download button. Then I use `download.saveAs()` to save the file and verify its filename and content.

**Q5. How do you upload a file without maintaining a physical file?**

I use a buffer with `setInputFiles()`.

```typescript
await page.locator('#file').setInputFiles({
  name: 'test.txt',
  mimeType: 'text/plain',
  buffer: Buffer.from('Test content')
});
```

**Q6. How do you verify a downloaded file?**

I verify its suggested filename, save it using `saveAs()`, check that the file exists and is non-empty, and inspect its content when required.

**Q7. How do you test invalid file uploads?**

I test unsupported extensions, incorrect MIME types, oversized files, empty files and corrupted files. I verify that the application displays the correct validation message and does not accept invalid content.

**Q8. Are downloaded files automatically preserved after the test?**

No. Playwright-managed downloads are temporary and are normally deleted when their browser context closes. I use `download.saveAs()` to preserve a copy.

# **11. Quick Revision Notes**

| Concept                     | Playwright API                              |
| --------------------------- | ------------------------------------------- |
| Upload single file          | `setInputFiles('file.pdf')`                 |
| Upload multiple files       | `setInputFiles(['a.pdf', 'b.pdf'])`         |
| Upload buffer               | `setInputFiles({ name, mimeType, buffer })` |
| Remove uploaded file        | `setInputFiles([])`                         |
| Wait for file chooser       | `page.waitForEvent('filechooser')`          |
| Select file in chooser      | `fileChooser.setFiles()`                    |
| Check multiple-file support | `fileChooser.isMultiple()`                  |
| Wait for download           | `page.waitForEvent('download')`             |
| Get filename                | `download.suggestedFilename()`              |
| Save download               | `download.saveAs()`                         |
| Check download failure      | `download.failure()`                        |

## **12. Day 4 Assessment**

Test your understanding.

**5-question quiz**

0/5 answered

**1. Which method is used to upload a file directly?**

download.saveAs()

setInputFiles()

waitForEvent()

**2. How do you wait for a file chooser?**

page.waitForEvent('filechooser')

page.waitForEvent('download')

page.setInputFiles()

**3. Which event should you wait for when downloading a file?**

dialog

popup

download

**4. How do you upload two files?**

Pass an array to setInputFiles()

Call click() twice

Use download.saveAs()

**5. How do you preserve a downloaded file?**

download.cancel()

download.saveAs(path)

dialog.accept()

Submit answers

## **13. Practical Completion Checklist**

**Day 4 progress**

## **0/8**

I can upload a single file using setInputFiles().

I can upload multiple files.

I understand buffer-based uploads.

I can handle file chooser events.

I can remove and replace uploaded files.

I can wait for and save downloads.

I can verify downloaded files.

I can test invalid file uploads.

**Today's key interview takeaway:** Playwright provides dedicated APIs for file handling. Use `setInputFiles()` for direct uploads, `filechooser` for chooser interactions, and the `download` event with `saveAs()` for downloads.

**Next lesson – Week 7 Day 5:** Network Requests, Responses and Route Interception – Mock an API Response.
