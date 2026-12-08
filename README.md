DOCX INSPECTION RECIPE - knowledge file for HC Report Reviewer
Python (standard library only) to build the formatting inventory of a .docx. Run it in code interpreter
as the starting point, then analyse its output. It resolves fonts through: run -> character style ->
paragraph style -> document defaults -> theme fonts. Table-style formatting is not resolved (report it as "table style").
 
import zipfile, re, collections
import xml.etree.ElementTree as ET
W = '{http://schemas.openxmlformats.org/wordprocessingml/2006/main}'
A = '{http://schemas.openxmlformats.org/drawingml/2006/main}'
C = '{http://schemas.openxmlformats.org/drawingml/2006/chart}'
 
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
    c = rpr.find(W+'color')
    if c is not None: p['color'] = c.get(W+'val')
    if rpr.find(W+'highlight') is not None: p['highlight'] = rpr.find(W+'highlight').get(W+'val')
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
    sty = {}
    for s in styles.findall(W+'style'):
        sid = s.get(W+'styleId')
        nm = s.find(W+'name'); bo = s.find(W+'basedOn'); ol = s.find(W+'pPr/' + W+'outlineLvl')
        sty[sid] = dict(name=nm.get(W+'val') if nm is not None else sid,
                        based=bo.get(W+'val') if bo is not None else None,
                        rpr=rpr_props(s.find(W+'rPr')),
                        outline=int(ol.get(W+'val')) if ol is not None else None)
    def chain(sid):
        out = {}
        seen = set()
        while sid and sid in sty and sid not in seen:
            seen.add(sid)
            for k, v in sty[sid]['rpr'].items(): out.setdefault(k, v)
            sid = sty[sid]['based']
        return out
    def resolve(*layers):
        out = {}
        for layer in layers:
            for k, v in layer.items(): out.setdefault(k, v)
        f = out.get('font', '')
        if f.startswith('@'): out['font'] = theme.get('major' if 'major' in f else 'minor', f)
        return out
    doc = ET.fromstring(z.read('word/document.xml'))
    body = doc.find(W+'body')
    paras, tables = [], []
    def para(p, where):
        ps = p.find(W+'pPr/' + W+'pStyle')
        sid = ps.get(W+'val') if ps is not None else 'Normal'
        pchain = chain(sid)
        runs = []
        for r in p.iter(W+'r'):
            txt = ''.join(t.text or '' for t in r.findall(W+'t'))
            if not txt.strip(): continue
            rpr = r.find(W+'rPr')
            rs = rpr.find(W+'rStyle') if rpr is not None else None
            direct = rpr_props(rpr)
            eff = resolve(direct, chain(rs.get(W+'val')) if rs is not None else {}, pchain, defaults)
            runs.append(dict(text=txt, direct=bool({'font', 'size', 'bold', 'color'} & set(direct)), **eff))
        text = ''.join((e.text or '') if e.tag == W+'t' else '\t' if e.tag == W+'tab' else '\n'
                       for e in p.iter() if e.tag in (W+'t', W+'tab', W+'br'))
        instr = ' '.join((i.text or '') for i in p.iter(W+'instrText'))
        instr += ' '.join(f.get(W+'instr', '') for f in p.iter(W+'fldSimple'))
        paras.append(dict(i=len(paras), where=where, style=sty.get(sid, {}).get('name', sid),
                          outline=sty.get(sid, {}).get('outline'), text=text, runs=runs, fields=instr.strip(),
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
    charts = {}
    for n in sorted(x for x in names if re.match(r'word/charts/chart\d+\.xml$', x)):
        cx = ET.fromstring(z.read(n)); series = []
        for ser in cx.iter(C+'ser'):
            nm = ''.join(v.text or '' for v in ser.findall('.//' + C+'tx//' + C+'v'))
            cats = [v.text for v in ser.findall('.//' + C+'cat//' + C+'pt/' + C+'v')]
            vals = [v.text for v in ser.findall('.//' + C+'val//' + C+'pt/' + C+'v')]
            series.append(dict(name=nm, categories=cats, values=vals))
        charts[n] = series
    meta = dict(comments='word/comments.xml' in names,
                images=[n for n in names if n.startswith('word/media/')],
                headers_footers=[n for n in names if re.match(r'word/(header|footer)\d*\.xml$', n)])
    return paras, tables, charts, meta
 
# Typical use:
# paras, tables, charts, meta = inspect_docx(PATH)
# headings = [p for p in paras if p['outline'] is not None or p['style'].lower().startswith('heading')]
# toc      = [p for p in paras if p['style'].lower().startswith('toc')]     # cached TOC entries
# toc_text = [re.sub(r'\t?\d+$', '', p['text']).strip() for p in toc]       # strip page numbers
# captions = [p for p in paras if p['style'].lower() == 'caption' or ' SEQ ' in ' ' + p['fields']]
# fake headings: style 'Normal' with all runs bold and size >= 12 and short text
# font audit: collections.Counter((p['style'], r['font'], r['size']) for p in paras for r in p['runs'])
#             -> the dominant (font, size) per style is the de-facto norm; list runs that deviate from it
#                and from the Report Style Spec, with paragraph index and text.
# leftovers: paras with tracked=True, runs with 'highlight', meta['comments'], regex r'<[^>]+>|\bXXX\b|\bTBD\b'
# draft markers (always an issue): headings, TOC entries and paragraphs whose text matches
#   re.compile(r'^\s*[TD](\s+[-\u2013\u2014]\s*|\s*[-\u2013\u2014]\s+)')
#   matches "T - x", "T -x", "T- x", "D - x", en/em dash variants; doesn't match "T-SQL".
#   Report count per marker (T / D) and every paragraph index + text.
# Built-in style names in styles.xml are lowercase ("heading 1", "toc 1", "caption"); compare case-insensitively.
 
