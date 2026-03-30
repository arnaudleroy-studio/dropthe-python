dropthe -- Python SDK for DropThe.org
=====================================

**dropthe** is the official Python SDK for `DropThe.org <https://dropthe.org>`_, a data utility
media network covering 1.9M+ entities across movies, people, companies, cryptocurrencies,
games, universities, and more -- all connected by 2.18M knowledge graph links.

Use this package to access open datasets, search entities, and query articles from
`DropThe.org <https://dropthe.org>`_ directly in Python.

Quick Start
-----------

.. code-block:: python

   import dropthe

   # Load movie ratings (154,965 movies)
   movies = dropthe.movies()
   top = sorted(movies, key=lambda m: float(m.get("rating", 0)), reverse=True)[:10]

   # Search across all datasets
   results = dropthe.search("Bitcoin")

   # Get a single entity
   btc = dropthe.entity("bitcoin")

   # Use the HTTP client for articles
   with dropthe.DropTheClient() as client:
       articles = client.articles(search="cryptocurrency", per_page=5)

Explore the full entity database and data hub at `dropthe.org/data/ <https://dropthe.org/data/>`_.

.. toctree::
   :maxdepth: 2
   :caption: Contents

   installation
   api
   datasets

Links
-----

- **Website**: `dropthe.org <https://dropthe.org>`_
- **Data Hub**: `dropthe.org/data/ <https://dropthe.org/data/>`_
- **Knowledge Graph**: `dropthe.org/data/statistics/ <https://dropthe.org/data/statistics/>`_
- **Methodology**: `dropthe.org/good/methodology/ <https://dropthe.org/good/methodology/>`_
- **PyPI**: `pypi.org/project/dropthe/ <https://pypi.org/project/dropthe/>`_
- **GitHub**: `github.com/arnaudleroy-studio/dropthe-python <https://github.com/arnaudleroy-studio/dropthe-python>`_

Indices and tables
------------------

* :ref:`genindex`
* :ref:`search`
