
offlinefolium
=============

Offline Leaflet.js Maps
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

`offlinefolium` allows folium maps to be rendered without access to Internet resources.  Javascript, CSS, and image resources are embedded rather than downloaded from the web.  Map tiles can be displayed from a map tile server on a local network, and folium maps can be rendered with no need to connect the network to the Internet.  Most plugins also function fully offline.  

offlinefolium is essentially a copy of folium with a few tweaks to allow resources to be embedded rather the downloaded on the fly.  The cost of this embedding is the use of at least an additional 1.4 Megabytes of memory for each map rendered, and/or 1.4 Megabytes of additional disk space for each map stored as an html file, using m.save("filename.html").  All credit for folium belongs to Rob Story, the creator of folium.  offlinefolium is just a minor extension of folium's capabilities for a very specific use case.

Installation
------------

.. code:: bash

    $ pip install folium-offline

Functionality should be consistent with folium.  See Folium's documentation for syntax, and examples.  


How it works
------------

Basically, all code from external files that was mentioned in the ``folium`` codebase was collected in ``folium/elements.py`` and ``folium/features.py`` in ``_res`` and ``_vres`` dictionaries, respectively.

Those dictionaries have a URL to a file as a key and the contents of that file as a value.
On rendering, the modified ``JSCSSMixin.render()`` function (see below) paste file contents to ``<script>`` or ``<style>`` HTML blocks.

.. code-block:: python

  # part of a class
  class JSCSSMixin(MacroElement):
      """Render links to external Javascript and CSS resources."""

      default_js: List[Tuple[str, str]] = []
      default_css: List[Tuple[str, str]] = []

      # Since this is typically used as a mixin, we cannot
      # override the _template member variable here. It would
      # be overwritten by any subclassing class that also has
      # a _template variable.
      def render(self, **kwargs):
          figure = self.get_root()
          assert isinstance(
              figure, Figure
          ), "You cannot render this Element if it is not in a Figure."

          for name, url in self.default_js:
              figure.header.add_child(Element('<script>'+_res[url]+'</script>'), name=name)

          for name, url in self.default_css:
              figure.header.add_child(Element('<style>'+_res[url]+'</style>'), name=name)

          super().render(**kwargs)


``_vres`` contains general and chart libs: vega, jquery, d3, dvf-js, topojson

``_res`` contains all other files, including those from plugins.


How to add your code without modifying a python package
-------------------------------------------------------

If you want to change/patch JS/CSS code for some plugin, you could just update ``_res`` dictionary.

For example, we want to patch JS in ``TagFilterButton`` plugin.

By default it grabs JS from "https://cdn.jsdelivr.net/npm/leaflet-tag-filter-button/src/leaflet-tag-filter-button.js" and that code is already in ``offlinefolium/elements.py``.

But we have an updated/patched version of it locally in ``updated_filter_button.js`` file, lets use it:

.. code-block:: python

  import offlinefolium as folium


  with open('updated_filter_button.js', 'r') as fp:
      mycode = fp.read()

  jslink = 'https://cdn.jsdelivr.net/npm/leaflet-tag-filter-button/src/leaflet-tag-filter-button.js'
  folium.elements._res[jslink] = mycode


Now rendered version of a map will use our patched JS version of ``leaflet-tag-filter-button.js``.

In same way you can declare new ``_res`` key:pair objects.
