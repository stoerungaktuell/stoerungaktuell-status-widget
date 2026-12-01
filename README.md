# StörungAktuell Status Widget (Deutschland)

Ein leichtgewichtiges, datenschutzkonformes Embed-Widget und RSS-Feed für aktuelle Infrastruktur- und Netzstörungen in Deutschland (Strom, DSL/Glasfaser, Mobilfunk, Deutsche Bahn und Online-Banking) — bereitgestellt von [StörungAktuell.de](https://stoerungaktuell.de/).

Das Widget arbeitet vollständig ohne Cookies, Tracking-Skripte oder externe Schriftarten (DSGVO- & TTDSG § 25-konform) und kombiniert öffentliche Telemetriedaten (BNetzA SMARD, DWD, BGP) mit PLZ-Meldungen aus allen 16 Bundesländern.

## Einbindung per IFrame (inkl. Quellenhinweis)
Fügen Sie den Code einfach in Ihre Webseite oder Ihr WordPress-Theme ein (`prov=ALL` für Deutschland oder Bundesland-Code wie `BE`, `BY`, `NW`):

```html
<iframe src="https://stoerungaktuell.de/widget.php?prov=ALL&lang=de" title="StörungAktuell Live-Status" style="width:100%;max-width:540px;height:150px;border:1px solid #334155;border-radius:8px;" frameborder="0" scrolling="no" loading="lazy"></iframe>
<div style="font-size:11px;color:#64748b;margin-top:4px;">Datenquelle: <a href="https://stoerungaktuell.de/" target="_blank" rel="noopener">Aktuelle Netzstörungen — StörungAktuell.de</a></div>
```

Live-Vorschau und Bundesland-Auswahl: [Widget-Konfigurator auf StörungAktuell](https://stoerungaktuell.de/widget-einbinden.html)

## Offene Feeds & Verbraucher-Tools
- **Live-Störungskarte:** [Aktuelle Stromausfälle in Deutschland](https://stoerungaktuell.de/stromausfall.html)
- **Verbraucherrecht (§ 58 TKG):** [TKG-Entschädigungsrechner](https://stoerungaktuell.de/tkg-entschaedigung.html)
- **English Portal:** [Germany Outage Monitor (EN)](https://stoerungaktuell.de/en/)
- **RSS / XML Feed:** [feed.xml](https://stoerungaktuell.de/feed.xml)
- **LLMs Discovery:** [llms.txt](https://stoerungaktuell.de/llms.txt)
