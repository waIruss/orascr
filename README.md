FONT CHECK - knowledge file for HC Report Reviewer
Runs on the output of inspect_docx() from "DOCX Inspection Recipe": paras, _, _, _ = inspect_docx(PATH)
Finds text in the wrong font, size or caps and measures how much of each section is affected, largest first.
Use the spec's allowed fonts and per-style font/size. Report EVERY High row as its own issue
(section, share, paragraph range, fonts found, quote). Medium rows may be grouped. Never fold a High row
into a document-wide summary. If this code isn't available, implement the same logic yourself.
 
import collections
 
def ranges(ix):
    out, ix = [], sorted(ix)
    for i in ix:
        if out and i == out[-1][1] + 1: out[-1][1] = i
        else: out.append([i, i])
    return ', '.join(f'#{a}' if a == b else f'#{a}-#{b}' for a, b in out)
 
def font_report(paras, allowed_fonts, expected=None, high_share=0.5, high_chars=500):
    """Font deviations per section, largest first.
    allowed_fonts: fonts the spec allows anywhere, e.g. {'ING Me', 'Aptos Display', 'Consolas'}.
    expected: {style name: (font, size)} from the spec, e.g. {'Normal': ('ING Me', 12), 'Heading 1': ('Aptos Display', 20)}.
    A run deviates if its font isn't allowed, it differs from its style's expected font/size, or it uses caps/small caps.
    Severity High when >= high_share of the section's characters deviate or >= high_chars characters deviate.
    Table-style fonts aren't resolved: deviations inside tables (where != 'body') need a second look."""
    allowed = {f.lower() for f in allowed_fonts}
    expected = {k.lower(): v for k, v in (expected or {}).items()}
    sec, acc = '(before first heading)', {}
    for p in paras:
        st = p['style'].lower()
        if st.startswith('toc'): continue
        if p['outline'] is not None or st.startswith('heading'): sec = f"#{p['i']} {p['text'].strip()[:60]}"
        b = acc.setdefault(sec, dict(chars=0, bad=0, paras=set(), found=collections.Counter(), quote=''))
        exp = expected.get(st)
        for r in p['runs']:
            n = len(r['text']); b['chars'] += n
            font, size, caps = (r.get('font') or '?'), r.get('size'), bool(r.get('caps') or r.get('smallcaps'))
            bad = (font.lower() not in allowed or caps or
                   (exp is not None and (font.lower() != exp[0].lower() or (exp[1] and size != exp[1]))))
            if bad:
                b['bad'] += n; b['paras'].add(p['i'])
                b['found'][f"{font} {size}pt{' caps' if caps else ''}"] += n
                if len(b['quote']) < 40: b['quote'] += r['text']
    rows = []
    for s, b in acc.items():
        if not b['bad']: continue
        share = b['bad'] / max(b['chars'], 1)
        rows.append(dict(section=s, share=f'{share:.0%}', bad_chars=b['bad'], paragraphs=ranges(b['paras']),
                         found=b['found'].most_common(3), quote=b['quote'].strip()[:80],
                         severity='High' if share >= high_share or b['bad'] >= high_chars else 'Medium'))
    return sorted(rows, key=lambda r: -r['bad_chars'])
 
# Example with the values of the current Report Style Spec:
# rows = font_report(paras, {'ING Me', 'Aptos Display', 'Consolas'},
#                    {'Normal': ('ING Me', 12), 'Heading 1': ('Aptos Display', 20), 'Heading 2': ('Aptos Display', 16),
#                     'Heading 3': ('ING Me', 14), 'Code': ('Consolas', 9)})
# for r in rows: print(r)
 
