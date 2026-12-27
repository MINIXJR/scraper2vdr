# Über diesen Fork

Dies ist ein Fork von [horchi/scraper2vdr](https://github.com/horchi/scraper2vdr). Das Originalprojekt wird weiterhin von horchi gepflegt. Seine Änderungen übernehme ich, soweit möglich. Meine Änderungen entstehen mit Unterstützung von KI (Claude). Ich prüfe und teste sie auf meinen eigenen VDRs, bevor sie hier landen.

## Branches

`fix/` (Fehlerkorrektur) und `feature/` (neue Funktion) setzen auf dem Stand von horchi auf und lassen sich ohne meine übrigen Änderungen übernehmen. Baut ein Branch auf einem anderen auf, steht das dabei. `fork/fix/` und `fork/feature/` sind für meinen Fork gedacht und brauchen meist weitere Änderungen daraus. Branches mit `pr/` stammen noch aus der Zeit vor diesem Schema.

| Branch | Inhalt | passt zu |
|---|---|---|
| `fork/feature/common-recordings` | Seriendaten auch für gemeinsame Aufnahme-Einträge laden; dazu die Debian-Paketdateien aus dem yavdr-PPA und ein Bauskript | epg2vdr und epgd `fork/feature/common-recordings` |

Ohne diese Änderung fehlen bei gemeinsamen Aufnahmeordnern (epg2vdr-Einstellung „automatisch“) auf allen VDRs außer dem, der die Einträge gerade führt, die Seriendaten und Bilder der Aufnahmen, deren Serie nicht auch im EPG steht.

---


Development version of http://projects.vdr-developer.org/git/vdr-plugin-scraper2vdr.git

!! Highly under development !!
