---
name: reportlab-pdf
description: >
  ReportLab Platypus and Canvas patterns for generating multi-page server-side PDFs asynchronously with Huey in Django.
  Use when building PDF exports, invoices, reports, or printable documents.
---

# ReportLab PDF Generation in Django

## 1. Scope & Architecture

- Generate PDFs in-memory (`io.BytesIO()`) inside **Huey** background tasks enqueued via `transaction.on_commit()`, persist through Django's configured `STORAGES` (`ContentFile`) under owner/scope-isolated paths, and serve via authorized download views.
- Never write temporary `.pdf` files to local working directories, never expose generated exports under public `/media/` URLs, and never block HTTP request workers generating heavy multi-page PDFs synchronously.
- Keep PDF exporters strictly presentation-only: consume read-only `selectors` and never embed business calculations inside layout code.

## 2. Precision, Escaping & Security Rules

1. **XML Escaping (Mandatory):** ReportLab `Paragraph` parses mini-XML (`<b>`, `<font>`, etc.). Pass every dynamic string (names, titles, codes, notes, addresses) through `xml.sax.saxutils.escape(...)` before building a `Paragraph`. Unescaped `<`, `>`, or `&` crashes generation or injects markup.
2. **Strict `Decimal` Arithmetic:** Never convert monetary or financial quantities to `float`. Format exact `Decimal` values explicitly (`f"{value:,.2f}"`, or `f"({abs(value):,.2f})"` for negative values).
3. **Tabular Monospace Alignment:** Right-align numeric columns using Type1 `Courier` / `Courier-Bold` (`Helvetica` / `Helvetica-Bold` for prose/headers). Standard Type1 fonts cover Latin-1 characters natively without extra dependencies; if full Unicode beyond Latin-1 is required, register bundled local `.ttf` fonts from `static/` or app assets—never fetch remote fonts.
4. **Private Authorized Serving:** Enforce authentication and row-level IDOR scoping (`visible_to(request.user)`) on the download endpoint, and return:
   - `Content-Type: application/pdf`
   - `Content-Disposition: attachment; filename="..."`
   - `X-Content-Type-Options: nosniff`
   - `Cache-Control: private, no-store`
   - Optional reverse-proxy offloading (`X-Accel-Redirect` / `X-Sendfile`) when configured in production settings.

## 3. Canonical Platypus & Canvas Patterns

### Page Geometry & Institutional Header

- Use `landscape(letter)` / `landscape(A4)` for wide multi-column tables (explicit margins and `doc.width` calculations) or `letter` / `A4` for narrow documents.
- Keep `topMargin` large enough (e.g., `1.1 * inch`) so fixed headers drawn in `onFirstPage` and `onLaterPages` never overlap the body frame.
- Include organization/document title (truncated safely), identifier/period label, and generation timestamp on every page.

### Two-Pass Numbered Footer (`Page X of Y`)

Subclass `canvas.Canvas` to snapshot page state before clearing and draw total page counts in a second pass:

```python
from reportlab.lib.units import inch
from reportlab.pdfgen import canvas


class NumberedCanvas(canvas.Canvas):
    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        self._saved_page_states = []

    def showPage(self):
        self._saved_page_states.append(dict(self.__dict__))
        self._startPage()

    def save(self):
        total_pages = len(self._saved_page_states)
        for state in self._saved_page_states:
            self.__dict__.update(state)
            self._draw_footer(total_pages)
            super().showPage()
        super().save()

    def _draw_footer(self, total_pages: int) -> None:
        self.saveState()
        self.setFont("Helvetica", 8)
        self.drawRightString(
            self._pagesize[0] - 0.5 * inch,
            0.4 * inch,
            f"Page {self._pageNumber} of {total_pages}",
        )
        self.restoreState()
```

### Multi-Page Tables & Section Headers

- Always set `repeatRows=1` (or `repeatRows=2` for grouped headers with `SPAN`) on multi-page `Table` objects.
- Wrap variable-length cell text in `Paragraph(..., style)` with explicit `colWidths` so long strings wrap cleanly instead of overflowing adjacent columns.
- Set `section_header_table.keepWithNext = True` on section header tables immediately preceding a detail table to avoid orphaned headings at page bottoms.
- Wrap indivisible summary or signature blocks in `KeepTogether([...])` so lines and labels never split across pages.

## 4. Anti-Patterns to Avoid

- Never apply `("NOSPLIT", (0, 0), (-1, -1))` to an entire multi-page data table — ReportLab raises `LayoutError` once rows exceed one page height.
- Never pass a 1D list `[flowable1, flowable2]` to `Table(...)`; ReportLab requires a 2D list of rows `[[flowable1], [flowable2]]`.
- Never load images from untrusted URLs or render raw user SVG/HTML directly into PDFs.
- Install strictly via `uv add reportlab` in `pyproject.toml` (never ad-hoc `pip install` or unneeded `renderPM` extras).

## 5. Testing Checklist

Verify PDF exports in `apps/<app>/tests.py` using `tmp_path` (`override_settings(MEDIA_ROOT=tmp_path)`), `HUEY_IMMEDIATE=True`, and `django_capture_on_commit_callbacks(execute=True)`:

- [ ] Binary output starts with `b"%PDF-"`, ends with `b"%%EOF"`, and sets `Content-Type: application/pdf`.
- [ ] Dynamic strings containing `<script>`, `>`, `&`, and quotes escape cleanly via `xml.sax.saxutils.escape` without XML parser exceptions.
- [ ] Multi-page dataset (`> 35` rows) renders across multiple pages without `LayoutError` or overlapping headers.
- [ ] Download view enforces authentication, row-level IDOR scoping (`404`/`403` for unauthorized users), `X-Content-Type-Options: nosniff`, and `Cache-Control: private, no-store`.

## Integration with Other Skills

- `.agents/skills-ondemand/huey-patterns/SKILL.md`: Async export tasks (`@huey.task()`), idempotency, and `transaction.on_commit()`.
- `django-views-forms-security`: Row-level scoping (`visible_to`), RBAC, and private download endpoints.
- `django-testing-quality`: `pytest-django` fixtures, `tmp_path` storage isolation, and Quality Gate.
- `.agents/skills-ondemand/i18n/SKILL.md`: Translating PDF labels and formatting localized dates/numbers.
