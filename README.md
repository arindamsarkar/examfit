# ExamFit

Crop and resize exam-form photos, signatures, thumb impressions and handwritten declarations in your browser. Exam presets provide a starting point; check the instructions on your current application before submitting.

![ExamFit showing the size-checked preview of a synthetic portrait](docs/screenshots/verified-photo.webp)

## Try it locally

With Python 3 installed, run this from the repository:

```sh
python -m http.server 8080 --bind 127.0.0.1
```

Open <http://127.0.0.1:8080>. Windows users can substitute `py` for `python`. Static hosting also works; an HTTPS or localhost origin allows offline caching.

1. Select the exam and document type, and check its **Official source** link.
2. Choose an image. Move and zoom it to fit, and inspect the rendered preview.
3. When the preview says **inside the window**, download the JPEG or ZIP of passing files. Oversized and undersized previews remain visible but are not added to the ZIP. A replacing image must finish processing before it can be downloaded.

Image processing stays in the browser. HEIC support depends on your browser; convert to JPEG if it cannot open your image. Dimensions and file size alone do not verify face visibility, a handwritten declaration, DPI, or portal acceptance. Where the preset uses an encoding aid, review the visual result to make sure the document remains legible. Use synthetic images when reporting a bug.

## License

No reuse license has been specified for this repository.
