LVRA User Updates
==================

This page summarises changes to the LVRA, how they can impact your filters, and what you can expect from them. 
I'll make recommendations as to what thresholds to use but hopefully I'll have given you the plots and numbers
needed for you to make your own mind.


v0.2 (2026-12-03)
------------------

First Round of Active Retraining!

At ``score > 0.9``, **v0.2 shows you half as many alerts as v0.1 (21% vs 41% of the bright stream) and purity goes from 44% to 75%**. You also have less AGN contamination!


.. warning::
  The results here are ONLY valid for alerts that have had at least one source (in any filter) brighter than 22.5 mag!


How is v0.2 different?
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

More pure  means you don't need to eyeball as many things!

.. figure:: _static/img/lvra-updates/v0p2_purity_recall_k.png
    :width: 100%
    :align: center

    Objects are ranked by score, and the top fraction is what you would eyeball. Left: how much of what you look at is extragalactic (purity). Right: how much of the extragalactic population you have found (recall). The dotted line is what a random ranking would give.


The labels are described in :ref:`the Quick Start <labels-and-what-they-mean>`. Worth remembering:

* ``unsure`` means "I don't even know if this is real". Hence why I consider them contaminants
*  ``real`` means real but not necessarily extragalactic, so it is a contaminant too.


.. figure:: _static/img/lvra-updates/v0p2_contaminants_k.png
    :width: 100%
    :align: center

    What the top of the ranking is made of, at each depth. Green is what we want; everything above it is a contaminant. The x axis starts at 2% because the first few objects are too few to show a meaningful mix.

The main improvement with v0.2 is purity and **fewer AGN contaminants**. 
A couple of boguses creep-up in the v0.2 contaminants but I wonder if they're not AGNs, as sole eyeballer
I do my very best but sometimes I struggle to distinguish between an AGN and some crappy nuclear subtraction. 

**Importantly the extragalactic events more sharply stack at the top end of the queue**. 




Choosing your threshold
~~~~~~~~~~~~~~~~~~~~~~~~~~

.. figure:: _static/img/lvra-updates/v0p2_thresholds.png
    :width: 85%
    :align: center

    For each threshold: the bar height is how much of the stream you would see, and the colours show what it is made of.


ALL THE NUMBERS!! 

.. tip::
  I would pick LVRA.classification > 0.9 or 0.8.

.. list-table:: Thresholds on ``LVRA.classification``, out of 291 stream objects (56 extragalactic). The last four columns are object counts. No ``mover`` passes any threshold.
   :header-rows: 1
   :stub-columns: 2
   :widths: 12 10 12 10 10 10 10 10 10

   * - Score >
     - Model
     - % of stream
     - Purity
     - Recall
     - real
     - agn
     - bogus
     - unsure
   * - 0.5
     - v0.1
     - 50%
     - 36%
     - 95%
     - 24
     - 39
     - 9
     - 21
   * -
     - v0.2
     - 27%
     - 65%
     - 93%
     - 15
     - 5
     - 2
     - 6
   * - 0.8
     - v0.1
     - 44%
     - 42%
     - 95%
     - 22
     - 30
     - 6
     - 16
   * -
     - v0.2
     - 24%
     - 71%
     - 88%
     - 10
     - 2
     - 2
     - 6
   * - 0.9
     - v0.1
     - 41%
     - 44%
     - 93%
     - 19
     - 27
     - 5
     - 15
   * -
     - v0.2
     - 21%
     - 75%
     - 82%
     - 8
     - 2
     - 1
     - 4
   * - 0.99
     - v0.1
     - 29%
     - 56%
     - 84%
     - 14
     - 14
     - 3
     - 6
   * -
     - v0.2
     - 16%
     - 83%
     - 71%
     - 5
     - 2
     - 1
     - 0



How was v0.2 trained and test
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The first version (v0.1) was trained on a sub-sample of data (a **seed**) I collected between February and July.

Over the last month I created an on-stream training and test set by eyeballing data every day. 30 objects/day for the test and 15 objects/day for the training set. 
The details of how I pick them, etc... will be in the paper (coming soon). 

.. important::
  The filter I use as input takes in **pretty much anything**. SN, NT, ORPHAN, or UNCLEAR and has at least 2 detections. 
  Numbers will vary for your specific filters. 

.. figure:: _static/img/lvra-updates/v0p2_training_labels.png
    :width: 85%
    :align: center

    Training labels for v0.1 (seed) and v0.2 (seed + active learning). Pie area is proportional to the number of objects.

.. list-table:: Training objects per label
   :header-rows: 1
   :stub-columns: 1
   :widths: 25 25 25 25

   * - Label
     - v0.1 (seed)
     - v0.2 (seed + AL)
     - Added
   * - extragal
     - 133
     - 166
     - +33
   * - real
     - 271
     - 299
     - +28
   * - agn
     - 28
     - 70
     - +42
   * - bogus
     - 294
     - 338
     - +44
   * - mover
     - 48
     - 48
     - 0
   * - **Total**
     - **774**
     - **921**
     - **+147**


All the numbers on this page come from **291 bright objects drawn blind from the Rubin stream, about 30 per night on nights 2026-11-04 to 2026-11-13**, 
then eyeballed. 56 of them are extragalactic. Objects I labelled ``unsure`` count as contaminants because I wouldn't trigger VLT on them. 


"What if I prefer the old model?"
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The ``LVRA.classification`` score now comes from v0.2. Every model still running is in the annotator dictionary:

.. list-table::
   :header-rows: 1
   :widths: 20 20 60

   * - Role
     - Version
     - What it is
   * - ``champion``
     - ``0.2``
     - The new model. Its ``extragal`` score is ``LVRA.classification``.
   * - ``challenger``
     - ``0.2-random``
     - This one is for me... don't worry about it. 
   * - ``retired``
     - ``0.1``
     - **The previous champion, still scored, if you want to use it**

If you prefer the previous model, you can keep filtering on it e.g:

.. code-block:: sql

   -- WHERE block
   JSON_EXTRACT(LVRA.classdict, "$.retired.extragal") > 0.9


What's Next?
--------------

A new round of retraining! I will gather more training and test data in the next 2 to 3 weeks and retrain again.

Will keep doing that until improvements taper-off. 








