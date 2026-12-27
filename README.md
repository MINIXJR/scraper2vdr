# Über diesen Fork

Dies ist ein Fork von [horchi/scraper2vdr](https://github.com/horchi/scraper2vdr). Das Originalprojekt wird weiterhin von horchi gepflegt. Seine Änderungen übernehme ich, soweit möglich. Meine Änderungen entstehen mit Unterstützung von KI (Claude). Ich prüfe und teste sie auf meinen eigenen VDRs, bevor sie hier landen.

## Branches

| Branch | Inhalt | passt zu |
|---|---|---|
| `fork/feature/common-recordings` | Seriendaten auch für gemeinsame Aufnahme-Einträge laden; dazu die Debian-Paketdateien aus dem yavdr-PPA und ein Bauskript | epg2vdr und epgd `fork/feature/common-recordings` |

Ohne diese Änderung fehlen bei gemeinsamen Aufnahmeordnern (epg2vdr-Einstellung „automatisch“) auf allen VDRs außer dem, der die Einträge gerade führt, die Seriendaten und Bilder der Aufnahmen, deren Serie nicht auch im EPG steht.

---


Development version of http://projects.vdr-developer.org/git/vdr-plugin-scraper2vdr.git

!! Highly under development !!
