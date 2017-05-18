The specification's type specifies the type of the document, e.g. in informationmodel or norm.

| *Value*  | *Meaning* | *Must also include* |
| :---     | :---      | :---                |
| NO       | Norm. | None. |
| ST       | Standaard. | None. |
| IM       | Imformatiemodel. | None. |
| PR       | Praktijkrichtlijn. | None. |
| HR       | Handreiking. | None. |
| WA       | Werkafspraak. | None. |
## Example
```javascript
const respecConfig = {
  specType: "IM",
}
```