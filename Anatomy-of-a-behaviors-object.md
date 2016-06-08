# The Anatomy of  CETEIcean behaviors

Behaviors are custom styles, event handlers, and widgets to be added to your TEI elements. CETEIcean has some default behaviors built in, but you can add to, or override those by supplying your own behaviors object via the `addBehaviors` method. A behaviors object looks like this:

    {
      "handlers": {
        "ptr": function(proto) {
          let self = this;
          proto.createdCallback = function() {
          let shadow = this.createShadowRoot();
          let link = document.createElement("a");
          link.innerHTML = "<span>[</span>" + this.getAttribute("target") + "<span>]</span>";
          link.href = self.rewriteRelativeUrl(this.getAttribute("target"));
          shadow.appendChild(link);
        }, ...,
        "add": ["`","´"],
      },
      "fallbacks": {
        "ptr": function() {
          var self = this;
          var elts = this.dom.getElementsByTagName("tei-ptr");
          for (let i = 0; i < elts.length; i++) {
            var content = document.createElement("a");
            var elt = elts[i];
            content.setAttribute("href", elt.getAttribute("target"));
            content.innerHTML = elt.getAttribute("target");
            elt.appendChild(content);
            elt.addEventListener("click", function(event) {
              window.location = self.rewriteRelativeUrl(this.getAttribute("target"));
            });
          }
        }, ...
      }
    }

It contains two subordinate objects, "handlers", and "fallbacks", each of these contains either functions named for the element to be modified or arrays containing content to be inserted before and/or after the element. Handlers are called for browsers which support HTML5 Custom Elements, and fallbacks for browsers that don't, so you'll typically want to have a fallback for each handler function. If an array is supplied instead, the array's contents will be inserted inside the element, wrapped in an HTML `<span>`. The first array member will be inserted as the first child of the element, and the second (if any) as the last. These "decorators" provide an alternative to using `:before` and `:after` selectors in CSS, which cannot be selected, and therefore can't be copied and pasted.

In the example above, when a TEI `<ptr>` element is encountered, an HTML `<a href="">` element will be inserted inside it, with the `@target` of the `ptr` as both link text and `@href`. Note that the `this` object supplied to the function will be the `CETEI` instance. When a TEI `<add>` element is encountered, its content will be wrapped in "\`" and "´" characters. No fallback method need be supplied for `<add>`.