# Protokollerweiterung
Die Telegramtypen sind in drei grundlegende Bereiche aufgeteilt
* Leitsystem: Die Antworten auf Leitsystem-Anfragen werden vom Node-Handler nicht bearbeitet.
* Intern: Datenaustausch zwischen den Nodes
* Konfiguration: Senden und Abfragen von Konfigurationsdaten
## Wertabfrage vom Leitsystem
* Request: JCA_IOT_GetValue [Type:101, Singlecast]
* Response: JCA_IOT_Value [Type:201, Singlecast]
### JCA_IOT_GetValue
```json
[
  {
    "element":Name,
    "tag":Name
  },
  ...
]
```
### JCA_IOT_Value
```json
[
  {
    "element":Name,
    "tag":Name,
    "value":0
  },
  ...
]
```
## Elementabfrage vom Leisystem
Fordert ein komplettes Element mit aktuellen werten bei einem Node an.
* Request: JCA_IOT_GetElement [Type:102, Singlecast]
* Response: JCA_IOT_Element [Type:202, Singlecast]
### JCA_IOT_GetElement
```json
[
  {
    "element":Name,
  },
  ...
]
```
### JCA_IOT_Element
```json
[
  {
    "element":Name,
    "konfig":
    {
      "type":Type,
      ...
    }
  },
  ...
]
```
