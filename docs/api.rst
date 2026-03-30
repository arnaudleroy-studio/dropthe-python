API Reference
=============

This page documents the public API of the ``dropthe`` package. For a full overview of the
data available, visit the `DropThe Data Hub <https://dropthe.org/data/>`_.

Convenience Functions
---------------------

These top-level functions provide quick access to `DropThe <https://dropthe.org>`_ data
without creating a client instance.

``dropthe.search(query, *, type=None, limit=20)``
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Search across all DropThe datasets. Performs a case-insensitive name search across loaded
datasets (movies, crypto, companies, games, universities).

**Parameters:**

- ``query`` (str) -- Search term (case-insensitive substring match on name).
- ``type`` (str, optional) -- Filter by dataset: ``'movies'``, ``'crypto'``, ``'companies'``, ``'games'``, ``'universities'``.
- ``limit`` (int) -- Maximum results (default 20).

**Returns:** List of matching entity dicts.

.. code-block:: python

   import dropthe

   # Search across everything
   results = dropthe.search("Dark Knight")

   # Search within movies only
   movies = dropthe.search("Dark Knight", type="movies")

``dropthe.entity(slug, *, type=None)``
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Get a single entity by its URL slug.

**Parameters:**

- ``slug`` (str) -- Entity slug (e.g., ``'inception-2010'``, ``'bitcoin'``).
- ``type`` (str, optional) -- Dataset to search (faster if specified).

**Returns:** Entity dict or ``None``.

.. code-block:: python

   btc = dropthe.entity("bitcoin")
   # View on DropThe: https://dropthe.org/entity/bitcoin/

DropTheClient
-------------

HTTP client for querying `DropThe.org <https://dropthe.org>`_ articles via the WordPress REST
API. No authentication required for read access.

.. code-block:: python

   from dropthe import DropTheClient

   with DropTheClient() as client:
       # Fetch recent articles
       articles = client.articles(per_page=5)

       # Search articles
       crypto_articles = client.articles(search="cryptocurrency")

       # Get a single article
       article = client.article("bitcoin-price-analysis")

       # List categories
       categories = client.categories()

       # Build entity URL
       url = client.entity_url("bitcoin")
       # https://dropthe.org/entity/bitcoin/

``DropTheClient(timeout=30.0)``
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Create a new client instance. Supports context manager protocol (``with`` statement).

``client.articles(*, search=None, per_page=10, page=1, categories=None)``
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Fetch published articles from `DropThe.org <https://dropthe.org>`_.

**Parameters:**

- ``search`` (str, optional) -- Search term for article titles/content.
- ``per_page`` (int) -- Results per page (default 10, max 100).
- ``page`` (int) -- Page number.
- ``categories`` (list[int], optional) -- Filter by WordPress category IDs.

``client.article(slug)``
^^^^^^^^^^^^^^^^^^^^^^^^

Get a single article by slug. Returns article dict or ``None``.

``client.categories()``
^^^^^^^^^^^^^^^^^^^^^^^

List all content categories. Returns list of dicts with ``id``, ``name``, ``slug``, ``count``.

``client.entity_url(slug)``
^^^^^^^^^^^^^^^^^^^^^^^^^^^

Build the full `DropThe.org <https://dropthe.org>`_ URL for an entity.

See Also
--------

- `DropThe.org <https://dropthe.org>`_ -- Main website
- `Data Hub <https://dropthe.org/data/>`_ -- Browse all datasets
- `Knowledge Graph Stats <https://dropthe.org/data/statistics/>`_ -- Entity and link statistics
