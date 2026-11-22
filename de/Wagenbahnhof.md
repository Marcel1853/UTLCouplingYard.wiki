# Wagenbahnhof

Ein Zug, der an einem Wagenbahnhof hält,

- **stellt** alle Wagen hinter seinen Loks **ab** (sie bleiben am Halt, die Loks fahren weiter),
- **holt** die Wagen, die direkt vor ihm warten, und kuppelt sie an,
- fährt dann mit seinem Fahrplan weiter. Wartebedingungen an diesem Halt spielen keine Rolle – der Mod lässt den Zug
  los.

**Betriebsarten:** *Wagen abstellen und abholen*, *Nur Wagen abstellen*, *Nur Wagen abholen*, *Wagen von hinten anstellen lassen* (siehe [Rangieren](Rangieren)).

**Geschobene Wagen:** Ein Zug, der mit den Wagen voran ankommt, lässt sie am Halt stehen und fährt rückwärts weg.
Dafür braucht er eine Lok, die nach hinten schaut.

**Zuglimit steuern** (Häkchen): Der Halt setzt sein Zuglimit auf 0, solange dort noch Wagen stehen, wo der Zug halten
würde (abstellen), bzw. bis Wagen vor ihm warten (abholen). Züge warten dann an ihrem vorigen Halt („Ziel voll“),
statt umsonst hinzufahren.

**Abstand beim Kuppeln:** Der Zug muss direkt an den Wagen halten. Mit der Karteneinstellung *Wagenbahnhof: an
wartende Wagen heranfahren* fährt er bis zu 40 Kacheln langsam heran, bis er sie berührt.

**Einstellungen im UTL-Manager:** Der Reiter „UTL Coupling Yard“ zeigt die Karteneinstellungen dieses Mods (Admins
können sie ändern) und eine Übersicht über Wagenbahnhöfe, Rangierloks und Aufträge.

**Zug-IDs und Fahrpläne:** Jedes Kuppeln wird bei UTL angemeldet, Lieferungen und Fahrpläne überstehen es. Der Zug
behält seine Stelle im Fahrplan.

## Übergabe auf einem Gleis

Zwei Haltestellen gegenüber an derselben Stelle. Zug A schiebt die Wagen bis zu seinem Halt, kuppelt ab und fährt
rückwärts weg; Zug B kommt von der Gegenseite, kuppelt an und zieht sie weg. Beide brauchen Loks in beide Richtungen.
