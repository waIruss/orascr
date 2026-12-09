FONT CHECK - knowledge file for HC Report Reviewer
Runs on the output of inspect_docx() from "DOCX Inspection Recipe": paras, _, _, _ = inspect_docx(PATH)
Finds text in the wrong font, size or caps at three levels, each judged on its own:
  paragraph - a body paragraph mostly in a wrong font/size/caps (High). Never diluted by the rest of the section.
  section   - share of a section's body text that deviates, tables excluded (High if >= 50% or >= 500 characters).
  table     - deviations inside table cells, reported separately (table-style fonts aren't resolved, so these
              need a second look; High only when a font outside the allowed list is used).
Use the spec's allowed fonts and per-style font/size. Report EVERY High row as its own issue (level, section,
paragraph range, share, fonts found, quote). Medium rows may be grouped. Never fold a High row into a summary.
If this code isn't available, implement the same logic yourself.
 
import collections
 
def ranges(ix):
    out, ix = [], sorted(ix)
    for i in ix:
        if out and i == out[-1][1] + 1: out[-1][1] = i
        else: out.append([i, i])
    return ', '.join(f'#{a}' if a == b else f'#{a}-#{b}' for a, b in out)
 
def font_report(paras, allowed_fonts, expected=None, para_share=0.8, para_min=60, sec_share=0.5, sec_chars=500):
    """allowed_fonts: fonts the spec allows anywhere, e.g. {'ING Me', 'Aptos Display', 'Consolas'}.
    expected: {style name: (font, size or None)} from the spec, e.g. {'Normal': ('ING Me', 12)}.
    A run deviates if its font isn't allowed, differs from its style's expected font/size, or uses caps/small caps."""
    allowed = {f.lower() for f in allowed_fonts}
    expected = {k.lower(): v for k, v in (expected or {}).items()}
    def check(p, r):
        font, size = (r.get('font') or '?'), r.get('size')
        caps = bool(r.get('caps') or r.get('smallcaps'))
        exp = expected.get(p['style'].lower())
        foreign = font.lower() not in allowed
        bad = foreign or caps or (exp is not None and (font.lower() != exp[0].lower() or (exp[1] and size != exp[1])))
        return bad, foreign, f"{font} {size}pt{' caps' if caps else ''}"
    rows, sec = [], '(before first heading)'
    acc = collections.OrderedDict()
    for p in paras:
        st = p['style'].lower()
        if st.startswith('toc'): continue
        if p['outline'] is not None or st.startswith('heading'): sec = f"#{p['i']} {p['text'].strip()[:60]}"
        in_table = p['where'] != 'body'
        key = (sec, 'table' if in_table else 'section')
        b = acc.setdefault(key, dict(chars=0, bad=0, foreign=0, paras=set(), found=collections.Counter(), quote=''))
        pchars = pbad = pforeign = 0; pfound = collections.Counter(); pquote = ''
        for r in p['runs']:
            n = len(r['text']); pchars += n
            bad, foreign, label = check(p, r)
            if bad:
                pbad += n; pfound[label] += n
                if foreign: pforeign += n
                if len(pquote) < 40: pquote += r['text']
        b['chars'] += pchars; b['bad'] += pbad; b['foreign'] += pforeign; b['found'].update(pfound)
        if pbad:
            b['paras'].add(p['i'])
            if len(b['quote']) < 40: b['quote'] += pquote
        if not in_table and pchars >= para_min and pbad / pchars >= para_share:
            rows.append(dict(level='paragraph', section=sec, paragraphs=f"#{p['i']}", share=f'{pbad / pchars:.0%}',
                             bad_chars=pbad, found=pfound.most_common(3), quote=pquote.strip()[:80], severity='High'))
    for (s, kind), b in acc.items():
        if not b['bad']: continue
        share = b['bad'] / max(b['chars'], 1)
        if kind == 'section':
            sev = 'High' if share >= sec_share or b['bad'] >= sec_chars else 'Medium'
        else:
            sev = 'High' if b['foreign'] >= para_min else 'Medium'
        rows.append(dict(level=kind, section=s, paragraphs=ranges(b['paras']), share=f'{share:.0%}', bad_chars=b['bad'],
                         found=b['found'].most_common(3), quote=b['quote'].strip()[:80], severity=sev))
    order = {'High': 0, 'Medium': 1}
    return sorted(rows, key=lambda r: (order[r['severity']], -r['bad_chars']))
 
# Example with the values of the current Report Style Spec:
# rows = font_report(paras, {'ING Me', 'Aptos Display', 'Consolas'},
#                    {'Normal': ('ING Me', 12), 'Heading 1': ('Aptos Display', 20), 'Heading 2': ('Aptos Display', 16),
#                     'Heading 3': ('ING Me', 14), 'Code': ('Consolas', 9)})
# for r in rows: print(r)
# A paragraph row and its section row can describe the same text: report the paragraph row and mention the section share in it.
 
