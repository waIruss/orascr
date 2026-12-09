DOCX INSPECTION RECIPE - knowledge file for HC Report Reviewer
Python (standard library only) to build the formatting inventory of a .docx. Run it in code interpreter
as the starting point, then analyse its output.
Resolves run formatting through: run -> character style -> paragraph style -> document defaults -> theme fonts.
Resolves paragraph spacing/alignment through: paragraph -> paragraph style chain -> document defaults.
Reads page size and margins for every section. Table-style formatting is not resolved (report it as "table style").
Units in the output: font size in pt; space before/after in pt; line spacing as "1.08x" (multiple) or
"exact 14.0pt" / "atLeast 14.0pt"; page size and margins in cm.
 
import zipfile, re, collections
import xml.etree.ElementTree as ET
W = '{http://schemas.openxmlformats.org/wordprocessingml/2006/main}'
A = '{http://schemas.openxmlformats.org/drawingml/2006/main}'
C = '{http://schemas.openxmlformats.org/drawingml/2006/chart}'
ON = lambda v: v in ('1', 'true', 'on')
 
def rpr_props(rpr):
    p = {}
    if rpr is None: return p
    f = rpr.find(W+'rFonts')
    if f is not None:
        if f.get(W+'ascii'): p['font'] = f.get(W+'ascii')
        elif f.get(W+'asciiTheme'): p['font'] = '@' + f.get(W+'asciiTheme')
    s = rpr.find(W+'sz')
    if s is not None: p['size'] = int(s.get(W+'val')) / 2
    for tag, key in (('b', 'bold'), ('i', 'italic')):
        e = rpr.find(W+tag)
        if e is not None: p[key] = e.get(W+'val', 'true') not in ('0', 'false')
    for tag, key in (('caps', 'caps'), ('smallCaps', 'smallcaps')):
        e = rpr.find(W+tag)
        if e is not None: p[key] = e.get(W+'val', 'true') not in ('0', 'false')
    c = rpr.find(W+'color')
    if c is not None: p['color'] = c.get(W+'val')
    if rpr.find(W+'highlight') is not None: p['highlight'] = rpr.find(W+'highlight').get(W+'val')
    return p
 
def ppr_props(ppr):
    p = {}
    if ppr is None: return p
    sp = ppr.find(W+'spacing')
    if sp is not None:
        for a, k in (('before', 'space_before'), ('after', 'space_after')):
            if sp.get(W+a) is not None: p[k] = int(sp.get(W+a)) / 20
            if ON(sp.get(W+a+'Autospacing', '0')): p[k] = 'auto'
        ln = sp.get(W+'line')
        if ln is not None:
            rule = sp.get(W+'lineRule', 'auto')
            p['line'] = f'{int(ln)/240:.2f}x' if rule == 'auto' else f'{rule} {int(ln)/20}pt'
    jc = ppr.find(W+'jc')
    if jc is not None:
        v = jc.get(W+'val')
        p['align'] = {'both': 'justified', 'start': 'left', 'end': 'right', 'distribute': 'justified'}.get(v, v)
    return p
 
def inspect_docx(path):
    z = zipfile.ZipFile(path)
    names = z.namelist()
    styles = ET.fromstring(z.read('word/styles.xml'))
    theme = {}
    th = [n for n in names if n.startswith('word/theme/')]
    if th:
        t = ET.fromstring(z.read(th[0]))
        for kind in ('major', 'minor'):
            e = t.find('.//' + A + kind + 'Font/' + A + 'latin')
            if e is not None: theme[kind] = e.get('typeface')
    defaults = rpr_props(styles.find(W+'docDefaults/' + W+'rPrDefault/' + W+'rPr'))
    defaults_p = ppr_props(styles.find(W+'docDefaults/' + W+'pPrDefault/' + W+'pPr'))
    defaults_p = {**dict(space_before=0.0, space_after=0.0, line='1.00x', align='left'), **defaults_p}
    sty, default_pstyle = {}, 'Normal'
    for s in styles.findall(W+'style'):
        sid = s.get(W+'styleId')
        if s.get(W+'type') == 'paragraph' and ON(s.get(W+'default', '0')): default_pstyle = sid  # may be localized
        nm = s.find(W+'name'); bo = s.find(W+'basedOn'); ol = s.find(W+'pPr/' + W+'outlineLvl')
        sty[sid] = dict(name=nm.get(W+'val') if nm is not None else sid,
                        based=bo.get(W+'val') if bo is not None else None,
                        rpr=rpr_props(s.find(W+'rPr')), ppr=ppr_props(s.find(W+'pPr')),
                        outline=int(ol.get(W+'val')) if ol is not None else None)
    def chain(sid, key='rpr'):
        out, seen = {}, set()
        while sid and sid in sty and sid not in seen:
            seen.add(sid)
            for k, v in sty[sid][key].items(): out.setdefault(k, v)
            sid = sty[sid]['based']
        return out
    def resolve(*layers):
        out = {}
        for layer in layers:
            for k, v in layer.items(): out.setdefault(k, v)
        f = out.get('font', '')
        if isinstance(f, str) and f.startswith('@'): out['font'] = theme.get('major' if 'major' in f else 'minor', f)
        return out
    doc = ET.fromstring(z.read('word/document.xml'))
    body = doc.find(W+'body')
    paras, tables = [], []
    def para(p, where):
        ps = p.find(W+'pPr/' + W+'pStyle')
        sid = ps.get(W+'val') if ps is not None else default_pstyle
        pchain = chain(sid)
        pdirect = ppr_props(p.find(W+'pPr'))
        layout = resolve(pdirect, chain(sid, 'ppr'), defaults_p)
        runs = []
        for r in p.iter(W+'r'):
            txt = ''.join(t.text or '' for t in r.findall(W+'t'))
            if not txt.strip(): continue
            rpr = r.find(W+'rPr')
            rs = rpr.find(W+'rStyle') if rpr is not None else None
            direct = rpr_props(rpr)
            eff = resolve(direct, chain(rs.get(W+'val')) if rs is not None else {}, pchain, defaults)
            runs.append(dict(text=txt, direct=bool({'font', 'size', 'bold', 'color', 'caps', 'smallcaps'} & set(direct)), **eff))
        text = ''.join((e.text or '') if e.tag == W+'t' else '\t' if e.tag == W+'tab' else '\n'
                       for e in p.iter() if e.tag in (W+'t', W+'tab', W+'br'))
        instr = ' '.join((i.text or '') for i in p.iter(W+'instrText'))
        instr += ' '.join(f.get(W+'instr', '') for f in p.iter(W+'fldSimple'))
        paras.append(dict(i=len(paras), where=where, style=sty.get(sid, {}).get('name', sid),
                          outline=sty.get(sid, {}).get('outline'), text=text, runs=runs, fields=instr.strip(),
                          layout=layout, layout_direct=sorted(pdirect),
                          tracked=p.find('.//' + W+'ins') is not None or p.find('.//' + W+'del') is not None))
    def walk(container, where):   # handles content controls (w:sdt), e.g. Word's TOC block
        for el in container:
            if el.tag == W+'p': para(el, where)
            elif el.tag == W+'sdt':
                sc = el.find(W+'sdtContent')
                if sc is not None: walk(sc, where)
            elif el.tag == W+'tbl':
                tn = len(tables); ts = el.find(W+'tblPr/' + W+'tblStyle')
                tables.append(dict(n=tn, style=ts.get(W+'val') if ts is not None else None,
                                   rows=len(el.findall(W+'tr'))))
                for ri, tr in enumerate(el.findall(W+'tr')):
                    for ci, tc in enumerate(tr.findall(W+'tc')): walk(tc, f'table{tn} r{ri} c{ci}')
    walk(body, 'body')
    cm = lambda tw: round(int(tw) / 1440 * 2.54, 2)
    sections = []
    for sp in doc.iter(W+'sectPr'):   # one per section; the last one is the body-level sectPr
        sz, mar = sp.find(W+'pgSz'), sp.find(W+'pgMar')
        s = {}
        if sz is not None:
            w, h = int(sz.get(W+'w')), int(sz.get(W+'h'))
            s['page_cm'] = (cm(w), cm(h))
            s['orientation'] = sz.get(W+'orient') or ('landscape' if w > h else 'portrait')
            dims = tuple(sorted((w, h)))
            s['page'] = ('A4' if all(abs(a - b) <= 30 for a, b in zip(dims, (11906, 16838))) else
                         'Letter' if all(abs(a - b) <= 30 for a, b in zip(dims, (12240, 15840))) else 'other')
        if mar is not None:
            s['margins_cm'] = {k: cm(mar.get(W+k)) for k in ('top', 'bottom', 'left', 'right', 'header', 'footer', 'gutter')
                               if mar.get(W+k) is not None}
        sections.append(s)
    charts = {}
    for n in sorted(x for x in names if re.match(r'word/charts/chart\d+\.xml$', x)):
        cx = ET.fromstring(z.read(n)); series = []
        for ser in cx.iter(C+'ser'):
            nm = ''.join(v.text or '' for v in ser.findall('.//' + C+'tx//' + C+'v'))
            cats = [v.text for v in ser.findall('.//' + C+'cat//' + C+'pt/' + C+'v')]
            vals = [v.text for v in ser.findall('.//' + C+'val//' + C+'pt/' + C+'v')]
            series.append(dict(name=nm, categories=cats, values=vals))
        charts[n] = series
    meta = dict(comments='word/comments.xml' in names, sections=sections,
                images=[n for n in names if n.startswith('word/media/')],
                headers_footers=[n for n in names if re.match(r'word/(header|footer)\d*\.xml$', n)])
    return paras, tables, charts, meta
 
MARKER = re.compile(r'^\s*(?:[TD]|Done|To ?do)(\s+[-\u2013\u2014]\s*|\s*[-\u2013\u2014]\s+)', re.I)
# Draft markers: "T - x", "D - x", "Done - x", "Todo - x", any dash, space on at least one side. Not "T-SQL".
 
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
 
# Typical use:
# paras, tables, charts, meta = inspect_docx(PATH)
# headings = [p for p in paras if p['outline'] is not None or p['style'].lower().startswith('heading')]
# toc      = [p for p in paras if p['style'].lower().startswith('toc')]     # cached TOC entries
# toc_text = [re.sub(r'\t?\d+$', '', p['text']).strip() for p in toc]       # strip page numbers
# captions = [p for p in paras if p['style'].lower() == 'caption' or ' SEQ ' in ' ' + p['fields']]
# fake headings: style 'Normal' with all runs bold and size >= 12 and short text
# font audit: rows = font_report(paras, allowed_fonts, expected)  # values from the Report Style Spec
#             Report EVERY High row as its own issue (section, share, paragraphs, fonts found, quote).
#             Medium rows may be grouped. Never fold a High row into a document-wide summary.
# layout audit: collections.Counter((p['style'], p['layout'].get('space_before'), p['layout'].get('space_after'),
#               p['layout'].get('line'), p['layout'].get('align')) for p in paras if p['text'].strip())
#             -> compare with the spec's spacing/alignment per style; p['layout_direct'] lists properties set
#                directly on the paragraph (direct formatting overriding the style).
#             Empty paragraphs used as spacers (text == '') are a separate finding if the spec forbids them.
# page setup: meta['sections'] -> page size, orientation and margins (cm) per section; compare with the spec.
#             Word "Normal" margins preset = 2.54 cm on all four sides.
# leftovers: paras with tracked=True, runs with 'highlight', meta['comments'], regex r'<[^>]+>|\bXXX\b|\bTBD\b'
# draft markers (always an issue): [p for p in paras if MARKER.match(p['text'])]
#   check headings, TOC entries and paragraphs; report count per marker (T / D / Done) and every paragraph index + text.
# Built-in style names in styles.xml are English and lowercase ("heading 1", "toc 1", "caption") even when the
# style IDs are localized; compare names case-insensitively.
 
