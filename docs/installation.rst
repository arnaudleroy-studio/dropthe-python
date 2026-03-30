Installation
============

Install from PyPI
-----------------

.. code-block:: bash

   pip install dropthe

With pandas support (for DataFrame output):

.. code-block:: bash

   pip install dropthe[pandas]

Or install everything:

.. code-block:: bash

   pip install dropthe[all]

Requirements
------------

- Python 3.9 or later
- ``httpx`` (installed automatically)
- ``pandas`` (optional, for DataFrame output)

Install from Source
-------------------

.. code-block:: bash

   git clone https://github.com/arnaudleroy-studio/dropthe-python.git
   cd dropthe-python
   pip install -e .

Verify Installation
-------------------

.. code-block:: python

   import dropthe
   print(dropthe.__version__)  # 0.1.0

   # Quick test -- search for an entity
   results = dropthe.search("Bitcoin")
   print(results[0]["name"])  # Bitcoin

For more examples, see the `DropThe Data Hub <https://dropthe.org/data/>`_.
