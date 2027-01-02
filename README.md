# Awesome No-Upload Browser Tools [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Browser tools that perform their core work locally, so files and text do not need to be sent to an application server.

Last full list review: 2026-09-21.

## Contents

- [Scope](#scope)
- [Image and Design](#image-and-design)
- [PDF and Documents](#pdf-and-documents)
- [Audio and Video](#audio-and-video)
- [Text and Writing](#text-and-writing)
- [Data and Spreadsheets](#data-and-spreadsheets)
- [Developer and Security](#developer-and-security)
- [Tool Suites](#tool-suites)

## Scope

We select tools for specific tasks that run locally in the browser. Each recommendation must offer a useful free workflow through to the result, without an account, payment details or sending user content to a server. We look for reliable output and a concrete advantage over the closest alternative already listed.

We accept no payment or link exchanges for inclusion. Existing entries are subject to the same [selection criteria](CONTRIBUTING.md) as new submissions. Report changed behavior with a reproducible example using synthetic data.

A tool can still qualify if it downloads application code, fonts, codecs, models, or other assets from the web. Optional features may also use network services. The important part is that the core task listed here does not require sending the user's file or pasted content to the tool's application server.

Privacy behavior can change. For highly sensitive material, check the tool's current privacy documentation, inspect browser network activity, or prefer an open-source/self-hostable option.

**Maintainer disclosure:** The maintainer operates Motricialy. Motricialy entries are kept to the same inclusion criteria as other tools and should remain a small minority of the list.

## Image and Design

- [Compressly](https://getcompressly.com/) - Batch-compresses and converts JPG, PNG, WebP, AVIF, and JXL images with WebAssembly codecs in the browser.
- [Cross-Stitch Studio](https://cross-stitch.erwan-boehm.fr/projects/new?method=direct) - Converts a photo locally into an editable stitch chart and printable PDF in direct guest mode (AI preparation and account saves upload the photo).
- [Dynapik](https://dynapik.com/) - Edits, resizes, crops, converts, and removes backgrounds from images without uploading the source files.
- [ExifHub EXIF Remover](https://exifhub.com/exif-remover/) - Removes camera, GPS, and other embedded metadata from JPEG and PNG images locally.
- [image0.dev](https://image0.dev/) - Resizes, compresses, converts, batches, and strips image metadata locally, with offline support after loading.
- [MassiveImg](https://massiveimg.com/) - Provides local image conversion and on-device AI image tools using browser-side WebAssembly.
- [Metadata Remover](https://ianonymous3000.github.io/metadata-remover/) - Strips metadata from images, PDFs, Office documents, audio, video, and other supported files locally with WebAssembly.
- [Motricialy Animated Discord Icon & Banner Maker](https://motricialy.com/tools/animated-discord-icon-banner-maker/) - Customizes animated templates, text, colors, and logos and renders looping Discord GIFs locally in the browser.
- [Motricialy Online Image Editor](https://motricialy.com/tools/online-image-editor/) - Edits images locally in the browser with layers, text, drawing, cropping, adjustments, and filters.
- [PicStudio](https://picstudio.app/) - Offers browser-local image editing, retouching, resizing, conversion, and on-device AI features.
- [Pixmunk](https://pixmunk.com/) - Runs image background removal, upscaling, restoration, compression, OCR, and passport-photo tools on-device.
- [SquareImage.dev](https://squareimage.dev/) - Makes rectangular photos square with blur, solid-color padding, resize, or crop while processing images locally in the browser.
- [Squoosh](https://squoosh.app/) - Compresses and converts images locally using high-quality codecs without sending the image to a server.
- [SVGFlow SVG Optimizer](https://svgflow.net/svg-optimizer) - Cleans and minifies SVG markup locally with configurable optimization passes.
- [Watermarkerly](https://watermarkerly.com/) - Adds text or logo watermarks to images entirely in the browser.

## PDF and Documents

- [ClawPDF](https://clawpdf.netlify.app/) - Edits, merges, splits, rotates, watermarks, OCRs, and reorganizes PDFs in a static client-side app.
- [CrabPDF](https://crabpdf.com/) - Provides a local PDF workspace for editing, annotation, OCR, redaction, page organization, and export.
- [Mango PDF Editor](https://getmangoapp.com/pdf-editor/) - Adds text, drawing, highlights, merge, split, rotation, and page management entirely in the browser.
- [MinuteKit PDF Studio](https://minutekit.pages.dev/pdf-studio/) - Creates PDF handouts from typed notes locally in the browser without uploading document text or requiring an account.
- [Motricialy Online PDF Editor](https://motricialy.com/tools/online-pdf-editor/) - Edits PDF text and images, annotates documents, fills forms, adds signatures, and organizes pages with browser-local processing.
- [PDF Annotation](https://pdfannotation.app/) - Annotates, signs, fills forms, and marks up PDF files locally in the browser without requiring an account.
- [PDFLime](https://www.pdflime.com/) - Offers client-side PDF merge, split, compression, conversion, text extraction, and watermark tools.
- [PDFMatrix](https://pdfmatrix.dharshankumar.com/) - Provides a privacy-first PDF toolkit for merging, splitting, rotating, converting, and related document tasks.
- [PriviFile](https://privifile.com/) - Handles common PDF and image workflows locally, including annotation, redaction, page organization, and metadata cleanup.

## Audio and Video

- [AudioMass](https://www.audiomass.co/) - Full-featured open-source audio and waveform editor that runs entirely in the browser with no backend.
- [Nayan Editor](https://www.nayanui.com/video-editor) - Multi-track browser video editor using local WebCodecs processing with no upload requirement.
- [QuietTake](https://noiseremover.site/) - Reduces speech noise locally with RNNoise and exports WAV without signup or audio upload, for files up to 50 MB and five minutes.
- [Tapecut](https://tapecut.app/) - Cuts, splits, fades, normalizes, and exports audio locally in the browser.
- [video2mp4 Local MP4 Converter](https://video2mp4.com/convert-video-to-mp4/) - Remuxes MP4-compatible streams from selected local video files in the browser without uploading them.
- [VidSlim Frame Extractor](https://vidslim.com/video-to-image-converter) - Extracts still frames from local videos in the browser and exports a ZIP with a timestamp table.

## Text and Writing

- [ASCII Images Flowchart Generator](https://ascii-images.com/ascii-flowchart-generator) - Formats 1-8 ASCII-labelled steps and an optional final yes/no branch locally in the browser.
- [HermesMarkdown](https://hermesmarkdown.com/) - Edits Markdown in local folders and saves plain files directly to disk; GitHub sync and AI integrations are optional.
- [iLoveMD Mermaid Editor](https://iluvmd.com/mermaid-editor) - Renders Mermaid diagrams locally and exports them as SVG or PNG without uploading diagram source.
- [Motricialy SRT Line Breaker](https://motricialy.com/tools/srt-line-breaker/) - Reformats subtitle line breaks locally for SRT workflows.
- [Open-Source Mermaid Editor](https://ryan-miles.github.io/open-source-mermaid-editor/) - Edits Mermaid diagrams and exports high-resolution images entirely in the browser.
- [SubtitleFixer](https://subtitlefixer.com/) - Shifts, re-syncs, re-encodes, converts (SRT, VTT, ASS, SBV, SUB, TXT) and merges subtitle files locally in the browser; open-source code makes the no-upload processing verifiable.
- [WebKnife Text Diff](https://webknife.net/diff) - Compares text by line, word, or character locally and exports a diff.

## Data and Spreadsheets

- [99tools CSV & Excel Viewer](https://99tools.dev/tools/csv-viewer) - Opens CSV, TSV, Excel, and OpenDocument spreadsheets locally for sorting, searching, and export.
- [Bryant Smith CSV Deduplicator](https://tools.bryantsmith.com/tools/csv-deduplicator/) - Removes duplicate CSV rows locally with configurable key columns and matching options.
- [CSV Join Check](https://csv-join-check.deed.page/) - Predicts row counts before joining two CSV files locally and exports record numbers for duplicate, missing or unmatched keys.
- [CSV Recipe](https://vit-percentage-recovery.cektekstudios.chatgpt.site/csv-recipe/) - Selects, reorders, and renames CSV columns locally, with reusable JSON recipes for repeated exports.
- [doff](https://doff-franklioxygen.vercel.app/) - Local-first diff workspace for text, images, PDFs, spreadsheets, and folders; file comparison happens in the browser.
- [Formatide CSV to JSON](https://formatide.com/csv-to-json) - Converts CSV files locally to JSON arrays, preserving identifiers as strings and flagging duplicate headers or inconsistent row lengths.
- [Motricialy Online Excel Editor](https://motricialy.com/tools/online-excel-editor/) - Creates and edits XLSX workbooks, including cell values and standard formulas, with local browser processing and XLSX export.
- [PageUtil CSV Fixer](https://pageutil.com/csv-fixer/) - Inspects CSV encoding and malformed rows, supports review of text repairs, and exports CSV or Excel with identifiers preserved as text, with file processing kept in the browser.
- [U.S. Section 232 Steel, Aluminum & Copper 15% Weight & Melt/Pour Audit](https://dukyoung1537-dot.github.io/section-232-audit-kit/) - Calculates U.S. Section 232 steel, aluminum and copper duty from unit weights and melt/pour evidence, including the 15% weight test, and screens SKU CSV files locally in the browser.

## Developer and Security

- [CyberChef](https://cyberchef.app/) - Client-side toolkit for encoding, encryption, compression, parsing, and data analysis, with a few clearly documented network-aware operations.
- [JSON Formatter by Loreatec](https://tools.loreatec.jp/data/format-json/) - Formats, validates, and downloads JSON locally in the browser.
- [jsonfmt.dev](https://jsonfmt.dev/) - Local JSON toolkit for formatting, diffing, conversion, JWT decoding, repair, schema validation, and JSONPath evaluation.
- [JupyterLite](https://jupyterlite.readthedocs.io/en/stable/try/lab/) - Runs a JupyterLab-style Python computing environment entirely in the browser with WebAssembly.
- [KIVO Encrypt a File](https://kivotool.com/en/security/encrypt) - Encrypts files with AES-256 in the browser without uploading them.
- [OpenQR](https://openqr.uk/) - Generates static QR codes locally in the browser with no sign-up or watermark; hosted dynamic-code and automation features are optional network services.

## Tool Suites

- [Candid Tools](https://candidtools.com/) - Collection of client-side image, PDF, formatting, and utility tools; file-processing tools stay in the browser, while a small number of lookup features use network services.
- [DuneTools](https://www.dunetools.com/) - Local-first PDF, image, media, and utility collection built around WebAssembly and browser processing.
- [LocalTools](https://localtools.io/) - Browser-local image, PDF, document, calculator, and utility collection with no account requirement.
- [No Upload](https://noupload.dev/) - Local-only tools for PDFs, spreadsheets, images, invoices, and related small tasks.
- [NoCloudFiles](https://nocloudfiles.com/) - Select contacts from a vCard backup, convert shifts to calendar events, and clean CSV files locally in the browser.
- [Tools Without AI](https://toolswithoutai.com/) - Large collection of client-side image, PDF, data, developer, text, color, Markdown, and SEO utilities.
- [useonlinetools](https://useonlinetools.com/) - Open-source browser utilities for PDF, image, developer, and conversion tasks with no file uploads.

## Contributing

Suggestions and pull requests are welcome. Please read [`CONTRIBUTING.md`](CONTRIBUTING.md) before submitting a tool.
