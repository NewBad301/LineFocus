# LineFocus · Line-by-Line Reading Aid

[简体中文](README.md) | **English**

**One line at a time.**

LineFocus is a lightweight reading aid for dense text, handwritten transcription, and long documents. It highlights the current line and reduces visual distractions around it, helping you avoid losing your place, skipping lines, or repeatedly looking for where you left off.

> Built to solve a real problem: when copying dense text onto paper, I often lost my place after looking back at the source. By the time I noticed, I had already written the wrong line and had to cross it out or start over. LineFocus gives the current line a clear visual marker so I can move forward at my own pace.

## Get started

| Option | Link |
| --- | --- |
| Use it online | [Open LineFocus](https://newbad301.github.io/LineFocus/) |
| Standalone offline edition | [Download the HTML file](https://github.com/NewBad301/LineFocus/releases/download/v2.0.0/LineFocus_V2_Offline.html) |
| Releases | [GitHub Releases](https://github.com/NewBad301/LineFocus/releases) |

Current public release: **v2.0.0**. The downloadable HTML file includes the resources needed for reading. No separate application or additional plugin is required; open the file in a browser that supports local HTML and JavaScript.

> **Maintenance status:** Future development will primarily focus on the WeChat Mini Program. The standalone HTML edition remains available in this repository, while regular feature development is on hold. The two editions are maintained separately; WeChat Mini Program code is not included in this repository.

## Who is it for?

- **Handwritten transcription:** Copy one line, then move to the next to help avoid copying the wrong line.
- **Academic papers, textbooks, and PDFs:** Automatically locate lines and follow single- or double-column reading order.
- **Easily distracted readers:** Keep attention on the current text and hide unnecessary controls.
- **Desktop and tablet users:** Navigate using a keyboard or touch controls with fewer repeated clicks.

## Features

| Feature | Description |
| --- | --- |
| Smart focus | Locates text lines in PDFs and documents; images and scanned PDFs use image-based line detection. |
| Manual focus | Adjust the reading area's height and step size when automatic detection is inaccurate. |
| Four focus styles | Dim surrounding areas, underline, highlight, or outline the current line. Adjust colors and stroke widths where applicable. |
| Double-column PDFs | Automatic detection, forced two-column mode, an adjustable column divider, and fit-to-column view. |
| Immersive reading | Collapse the toolbar while keeping previous line, reading progress, and next line controls. |
| Custom keyboard shortcuts | Use a desktop keyboard or an external tablet keyboard. |
| Local reading | Document processing happens on the device; settings and progress can be saved when browser storage is available. |
| Local PDF copy | Optionally save one PDF for later reading, and remove the saved copy from the home screen. |

### Supported file formats

- PDF: preserves the original layout; supports ordinary PDFs and scanned documents.
- Images: common formats such as PNG, JPG, and WebP.
- Plain text: TXT and Markdown.
- DOCX (experimental): complex tables, equations, illustrations, and layouts may differ from the original. Convert to PDF first if needed.

## Quick start

1. Open the online version, or download `LineFocus_V2_Offline.html` and open it with a compatible browser.
2. Select a local file and wait for the page to load.
3. Choose smart or manual focus. Use the line navigation buttons, keyboard shortcuts, or tap the text to locate a line.
4. Adjust the focus style, PDF reading order, and toolbar mode in Settings.
5. For inaccurate automatic detection, try the manual column divider or manual focus.

### Default keyboard shortcuts

| Key | Action |
| --- | --- |
| Space / Down arrow | Next line |
| Up arrow | Previous line |
| PageDown / PageUp | Next page / previous page |
| F | Toggle focus |
| H | Collapse or expand the toolbar |

Primary and alternate keys can be customized in Settings → Keyboard Shortcuts.

**Interface language:** The current HTML application's interface is in Simplified Chinese. This English documentation does not change the application language.

## Privacy and compatibility

- The online edition needs a network connection to load the webpage. Documents are processed on the device; no document upload to an application server is necessary.
- After downloading the standalone edition, you can use it offline in a compatible browser.
- Local file previews on iPhone, iPad, and some Android devices may not execute HTML or JavaScript. Try the online edition first if needed. Not every browser and device has been tested.
- Image-based line detection is not full OCR. Slanted photographs, complex layouts, and unusual or encrypted PDFs may require manual handling.
- Browser storage may be cleared. Remove saved PDF copies when using a shared device.

## Feedback and changelog

- [Browse or report issues](https://github.com/NewBad301/LineFocus/issues)
- [Suggest a feature](https://github.com/NewBad301/LineFocus/issues/new?template=feature_request_en.md)
- [English changelog](CHANGELOG.en.md)

When reporting an issue, include the device, browser, file format, and steps to reproduce. Never attach original documents containing personal or sensitive information.

## About this repository

This is the public release repository for the standalone HTML edition of LineFocus. Third-party component notices are included in the HTML file and are available from the reader's Help screen. No additional project source-code license is declared in this repository.

Thank you for trying LineFocus, sharing feedback, and supporting its development.
