# Valley of Death – Agentenbasiertes Modell (NetLogo)

Begleitmaterial zur Seminararbeit von Nick Husmann (ETH Zürich / MILAK, 2026).
Das Modell untersucht, wie die Allokation eines begrenzten Förderbudgets auf
Technologieprojekte (TRL 4 → 7) die Zahl erfolgreicher Durchgänge durch das
«Valley of Death» beeinflusst.

Die vollständige Modellbeschreibung nach dem ODD-Protokoll (Grimm et al., 2020)
steht in Anhang A der Arbeit. Der Code ist in Anhang B abgedruckt.

## Inhalt

| Ordner / Datei | Inhalt |
|---|---|
| `model/valley_of_death_abm_master.nlogox` | Modell in der Fassung nach dem Modell-Freeze vom 7. Oktober 2026, mit allen BehaviorSpace-Experimenten. Diese Datei entspricht dem Code in Anhang B. |
| `model/versions/` | Die Modelldateien, mit denen die berichteten Experimente tatsächlich gerechnet wurden (v6, v7, v9, v10). |
| `model/versions/archiv/` | Frühere Entwicklungsstände (v3, v5, Stand 06.10.2026). Sie wurden für keine berichteten Ergebnisse verwendet. |
| `results/` | BehaviorSpace-Rohdaten (CSV, Table-Format) aller in der Arbeit berichteten Experimente. |
| `results/archiv/` | Rohdaten aus der Entwicklungsphase mit älterer Kalibrierung (p₀ = 0.12, δ = 0.6) bzw. einem verworfenen Modellansatz. Nicht Grundlage der Ergebnisse. |
| `analysis/` | Auswertungsskripte. |

## Software

- NetLogo 7.0.3 (https://ccl.northwestern.edu/netlogo/)
- Keine Erweiterungen nötig.

## Reproduktion

1. `model/valley_of_death_abm_master.nlogox` in NetLogo 7.0.3 öffnen.
2. *Tools → BehaviorSpace* öffnen, das gewünschte Experiment wählen, *Run* klicken.
3. Als Ausgabe «Table output» wählen.

Die Experimente setzen alle Parameter selbst (über `variant` bzw. die
Experimentdefinition). Die Stellung der Slider im Interface spielt für die
BehaviorSpace-Läufe deshalb keine Rolle. Im Interface stehen sie auf dem
Referenzpunkt (Tab. 4.1 der Arbeit).

Zufall: Jeder Lauf verwendet einen festen Seed (`random-seed`). Innerhalb
eines Experiments erhalten alle Bedingungen dieselben Seeds und für jedes
Projekt und jeden Monat dieselbe vorab gezogene Zufallszahl u(i,t)
(common random numbers). Damit sind die Ergebnisse vollständig reproduzierbar.

## Experimente der Arbeit

| Experiment (Arbeit, Tab. 4.2) | BehaviorSpace-Name | Seeds | Läufe | Rohdaten |
|---|---|---|---|---|
| Hauptexperiment | `hauptexperiment-ref` | 1–250 | 8'000 | `results/hauptexperiment-ref.csv` |
| Fairer Vergleich | `fair-ref-c0`, `fair-ref-c02`, `fair-ref-c05`, `fair-ref-c1` | 1–250 | 4'000 | `results/fair-ref-c*.csv` |
| Robustheit Stufe 1 (OFAT) | `robustheit` | 1–100 | 36'000 | `results/robustheit.csv` |
| Bestätigung H1′ | `bestaetigung` | 1001–1250 | 1'000 | `results/bestaetigung.csv` |
| Robustheit Stufe 2 (LHS, 40 Kombinationen, T_max = 250) | `global` | 1–100 | 72'000 | `results/global.csv` |
| **Total** | | | **121'000** | |

Hilfsexperimente zur Kalibrierung und Planung (Kapitel 4):
`kalibrierung-p0`, `kalibrierung-p0-dauer`, `cv-replikationen`, `delta-referenz`
(Rohdaten gleichnamig in `results/`).

Die Experimente `hauptexperiment`, `fair-c0` … `fair-c1`, `pruefung-delta`,
`kontrolle-kapital` und `delta-bei-c1` stammen aus der Entwicklungsphase mit
älterer Kalibrierung. Sie sind nur der Vollständigkeit halber in der
Modelldatei enthalten und werden in der Arbeit nicht berichtet.

## Verhältnis der Versionsdateien zur Master-Datei

Die Versionen v6, v7, v9 und v10 haben exakt dieselbe Modelldynamik wie die
Master-Datei (Setup, Allokation, Kosten, Fortschritt, Abbruch, Insolvenz).
Sie unterscheiden sich nur in der Experimentsteuerung:

- **v10** ist inklusive Kommentaren identisch mit dem Code der Master-Datei.
- **v9** enthält noch nicht die Steuerung der zweiten Robustheitsstufe
  (`apply-global-sample`, `gsa-samples`).
- **v6, v7** enthalten noch nicht die Prozeduren `apply-variant`,
  `variant-params`, `apply-global-sample` und `gsa-samples`.

Die Unterschiede wurden zeilenweise geprüft (Code ohne Kommentare und
Leerzeilen verglichen). Wer die Ergebnisse nachrechnen will, kann deshalb
jedes Experiment mit der Master-Datei ausführen.

## Hinweise

- Geldbeträge sind in CHF angegeben. CHF dient als Recheneinheit; die Werte
  sind stilisiert und nicht empirisch kalibriert.
- Lizenz und Zitation: Bitte die Seminararbeit zitieren.

Repository: https://github.com/nhusmann/valley-of-death-abm-netlogo
