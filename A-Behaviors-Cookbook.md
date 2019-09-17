# Some useful behavior patterns
## Print `<h1>`, `<h2>`, etc. for `<head>`
Looks at the level of the `<div>` and produces the right HTML header type
```js
"head": function(e) {
  let level = document.evaluate("count(ancestor::tei-div)", e, null, XPathResult.NUMBER_TYPE, null);
  let result = document.createElement("h" + level.numberValue>7?7:level.numberValue);
  for (let n of Array.from(e.childNodes)) {
    result.appendChild(n.cloneNode());
  }
  return result;
}
```
## Turning inline TEI notes into endnotes
```js
"note": function(elt){
  if (!this.noteIndex){
    this["noteIndex"] = 1;
  } else {
    this.noteIndex++;
  }
  let id = "note" + this.noteIndex;
  let link = document.createElement("a");
  link.setAttribute("id", "src" + id);
  link.setAttribute("href", "#" + id);
  link.innerHTML = this.noteIndex;
  let content = document.createElement("sup");
  content.appendChild(link);
  let notes = this.dom.querySelector("ol.notes");
  if (!notes) {
    notes = document.createElement("ol");
    notes.setAttribute("class", "notes");
    this.dom.appendChild(notes);
  }
  let note = document.createElement("li");
  note.id = id;
  note.innerHTML = "<a href=\"#src" + id + "\">^</a> " + elt.innerHTML
  notes.appendChild(note);
  return content;
}
```
## Turn persName tags with `@ref` attributes into links
(ignore `<persName>`s without `@ref`)
```js
"persName": [
  ["[ref]", ["<a href=\"$rw@ref\" target=\"_blank\">","</a>"]]
]
```