Datasets
========

The ``dropthe`` package provides access to open datasets published on the
`DropThe Data Hub <https://dropthe.org/data/>`_. Datasets are loaded from GitHub on first
access and cached in memory.

Available Datasets
------------------

Movies
^^^^^^

154,965 movies with ratings, vote counts, genres, and runtime.

.. code-block:: python

   movies = dropthe.movies()

   # With pandas
   df = dropthe.movies(as_dataframe=True)
   top_rated = df.sort_values("rating", ascending=False).head(20)

**Columns:** ``name``, ``slug``, ``rating``, ``vote_count``, ``release_date``, ``language``, ``genres``, ``runtime_min``

Browse movies on `DropThe <https://dropthe.org>`_.

Cryptocurrencies
^^^^^^^^^^^^^^^^

15,261 cryptocurrencies with current price, all-time high, and mortality status.

.. code-block:: python

   coins = dropthe.crypto()

   # Find dead coins (99%+ below ATH)
   dead = [c for c in coins if float(c.get("pct_of_ath", "100")) < 1]

**Columns:** ``name``, ``slug``, ``symbol``, ``current_price``, ``all_time_high``, ``ath_date``, ``pct_of_ath``

Analysis: `Crypto Graveyard <https://dropthe.org/crypto/crypto-graveyard-dead-coins-data/>`_

Companies
^^^^^^^^^

19,181 companies with country, industry, founding year, and employee counts.

.. code-block:: python

   companies = dropthe.companies()

**Columns:** ``name``, ``slug``, ``country``, ``founded``, ``industry``, ``employees``

Analysis: `S&P 500 Company Turnover <https://dropthe.org/money/sp500-company-turnover-lifespan-data-3/>`_

Games
^^^^^

19,189 games with IGDB ratings, genres, platforms, and developers.

.. code-block:: python

   games = dropthe.games()

**Columns:** ``name``, ``slug``, ``rating``, ``release_date``, ``genres``, ``platforms``, ``developers``, ``rating_count``

Analysis: `Highest Rated Games <https://dropthe.org/gaming/highest-rated-games-all-time-data/>`_

Universities
^^^^^^^^^^^^

27,099 universities worldwide with location, type, and student count.

.. code-block:: python

   universities = dropthe.universities()

**Columns:** ``name``, ``slug``, ``country``, ``city``, ``founded``, ``type``, ``students``

Analysis: `Universities That Produced Most Tech CEOs <https://dropthe.org/tech/universities-most-tech-ceos-ivy-league-premium/>`_

Streaming
^^^^^^^^^

1,938 streaming availability records across 20+ services and 50+ countries.

.. code-block:: python

   streaming = dropthe.streaming()

Statistics: `Streaming Data <https://dropthe.org/data/statistics/streaming/>`_

DataFrame Support
-----------------

All dataset functions support ``as_dataframe=True`` for pandas integration:

.. code-block:: python

   df = dropthe.movies(as_dataframe=True)
   print(df.describe())

Requires pandas: ``pip install dropthe[pandas]``

The Knowledge Graph
-------------------

`DropThe.org <https://dropthe.org>`_ connects entities with 2.18M+ knowledge graph links
across types like directed, acted_in, founded, born_in, and more. The graph data is
accessible via the `Knowledge Graph Statistics <https://dropthe.org/data/statistics/>`_ page.
