.. index:: Layout; Chart item
.. _layout_chart_item:

The Chart Item
==============

.. only:: html

   .. contents::
      :local:

The Chart item is used to display data as a chart within the
layout. You can add a chart using the |addChart| :guilabel:`Add Chart`
button following :ref:`items creation instructions <create_layout_item>`.
You can manipulate it the same way as exposed in :ref:`interact_layout_item`.
By default, a new Chart item is empty.
You can set the data source and customize its appearance in the
:guilabel:`Item Properties` panel.
In addition to the
:ref:`common properties <item_common_properties>`, this feature
has the following functionalities (:numref:`figure_layout_chart_prop`):

.. _figure_layout_chart_prop:

.. figure:: img/chart_itemproperties.png
   :align: center

   Chart Item Properties


.. _layout_chart_mainproperties:

Main properties
---------------

The :guilabel:`Main Properties` group of the chart :guilabel:`Item Properties`
panel provides the following functionalities (see :numref:`figure_layout_chart_ppt`):

.. _figure_layout_chart_ppt:

.. figure:: img/chart_mainproperties.png
   :align: center

   Chart Main Properties group

You can select the :guilabel:`Chart type` from the drop-down list.
Available types are :guilabel:`Bar chart`, :guilabel:`Line chart` and :guilabel:`Pie chart`.
Use the :guilabel:`Modify Chart Properties...` button to adjust the global rendering of the plot.
Depending on the selected type, available options may vary.

.. list-table:: Chart properties by plot type
   :header-rows: 1
   :widths: 40 20 20 20
   :class: longtable
   :align: center

   * - Property
     - Bar Chart
     - Line Chart
     - Pie Chart
   * - :ref:`Chart Ranges <layout_chart_ranges>`
     - |checkbox|
     - |checkbox|
     -
   * - :ref:`Symbols list <layout_chart_symbols>`
     - |checkbox|
     - |checkbox|
     - |checkbox|
   * - :ref:`X axis <layout_chart_axes>`
     - |checkbox|
     - |checkbox|
     -
   * - :ref:`Y axis <layout_chart_axes>`
     - |checkbox|
     - |checkbox|
     -
   * - :ref:`Chart area <layout_chart_area>`
     - |checkbox|
     - |checkbox|
     - |checkbox|

The |checkbox| :guilabel:`Flip Axes` option allows reversing the direction of the X or Y axis
for charts such as bar charts, line charts, and XY plots. This can be useful
when creating horizontal bar charts or when a reversed axis orientation is
needed for data visualization.

The |checkbox| :guilabel:`Apply layer symbology colors` option allows the color
of each chart series to be taken from the symbol assigned to the corresponding
class in the source layer's renderer, keeping the chart visually consistent
with the map and legend.

.. _layout_chart_ranges:

Chart Ranges
.............

Set the minimum and maximum values for the axes to determine
how the data is displayed. By default, the :guilabel:`Minimum X axis`
and :guilabel:`Minimum Y axis` are set to 0, while the :guilabel:`Maximum X axis`
and :guilabel:`Maximum Y axis` are set to 10.
You should adjust these values manually or using data-defined expressions
to fit your data range and improve the chart's readability.
For pie charts, these options are not available.

.. _figure_layout_chart_ranges:

.. figure:: img/chart_chartranges.png
   :align: center

   Chart Ranges Properties group

.. _layout_chart_symbols:

Symbols List
.............

The :guilabel:`Symbols List` allows you to customize the appearance of each data
series in the chart. You can change the color, shape, pattern, or
other visual properties for individual series to improve readability
and match your layout style.

* For bar and line charts, symbols are assigned to series in the order they are listed.
  Make sure to have at least as many symbols as data series;
  otherwise, the last series will reuse the last available symbol.

* For pie charts, colors are assigned to slices following the order
  defined by the color ramp rather than the series.
  If you use a discrete color ramp, ensure it contains enough distinct colors for all slices.
  Otherwise, some slices may share the same color.

.. _figure_layout_chart_symbols:

.. figure:: img/chart_symbolslist.png
   :align: center

   Configuring list of symbols for chart series

.. _layout_chart_axes:

Axes
.....

For the :guilabel:`X Axis` and :guilabel:`Y Axis`, the following can be set:

* :guilabel:`Axis type`: choose between :guilabel:`Interval` and
  :guilabel:`Categorical` axis types. If your X axis contains string values
  (e.g. category names like "A", "B", "C"),
  make sure to set the axis type to :guilabel:`Categorical`.
  Otherwise, the chart may not display correctly.
* :guilabel:`Major interval`: defines the primary spacing between axis lines.
* :guilabel:`Major grid lines`: customizes the appearance of major grid lines.
* :guilabel:`Minor interval`: defines the secondary, smaller spacing between axis lines.
* :guilabel:`Minor grid lines`: customizes the appearance of minor grid lines.
* :guilabel:`Label interval`: sets how frequently labels appear along the axis.
* :guilabel:`Label format`: customizes the label appearance, including number formatting.
* :guilabel:`Label font`: sets the font style and size for axis labels.
* :guilabel:`Label placement`: determines where labels are positioned relative to the axis.

.. _figure_layout_chart_axes:

.. figure:: img/chart_axes.png
   :align: center

   Configuring axes properties for chart series

.. _layout_chart_area:

Chart Area
...........

Further customization of the chart appearance can be done in the :guilabel:`Chart Area`.
You can set:

* for bar and line charts: the background color, the border style and the margins around the plot;
* for pie charts: the label type, font, numerical format and the margins around the plot.
  The :guilabel:`Label type` defines what kind of information is displayed on each pie slice.
  It can be set to:

  * **None**: no labels are shown.
  * **Category label**: displays the category name for each slice.
  * **Value label**: displays the numerical value associated with each category.

.. _figure_layout_chart_area:

.. figure:: img/chart_chartarea.png
   :align: center

   Chart Area Properties group

.. _layout_chart_datasource:

Data source
-----------

In this section, select and configure the layer and fields you want to display in the chart.

#. Select the :guilabel:`Layer` to use as the chart's data source.
#. Check the |checkbox| :guilabel:`Sort by` option to sort data based on selected fields or expressions,
   and choose the sort direction (ascending or descending).
#. Use the |symbologyAdd| and |symbologyRemove| buttons to add or delete series from the chart.
#. Double-click a series name to rename it.
#. Check the |checkbox| :guilabel:`Generate categories from layer symbology` option to automatically
   derive the chart's X axis categories from the
   :ref:`categorized <categorized_renderer>`, :ref:`graduated <graduated_renderer>`,
   or :ref:`rule-based <rule_based_rendering>` renderer applied to the source layer,
   matching the layer's legend entries.
#. Click the :guilabel:`Modify Series...` button and define the :guilabel:`X-axis`
   and :guilabel:`Y-axis` fields using the drop-down lists.

   When :guilabel:`Generate categories from layer symbology` is enabled, only the
   :guilabel:`Y-axis` field is available; the X axis is driven by the renderer classes.
   Individual feature values for the Y axis expression are automatically summed per class.
   Set it to ``1`` to count the number of features per class, a field to sum its values,
   or an expression computed per feature before summing
   (e.g. ``$length / 1000`` for the total length of line features per class in km).
#. Check the |checkbox| :guilabel:`Use only features visible within a map` option to include only features that are currently visible
   in a layout map item. From the :guilabel:`Linked map` drop-down list, select the map to link the chart to.
#. Check the |checkbox| :guilabel:`Use only features intersecting atlas features` option to include only features that intersect
   with the :ref:`atlas feature <atlas_generation>`.


.. figure:: img/chart_datasource.png
   :align: center

   Chart Data Source group


.. Substitutions definitions - AVOID EDITING PAST THIS LINE
   This will be automatically updated by the find_set_subst.py script.
   If you need to create a new substitution manually,
   please add it also to the substitutions.txt file in the
   source folder.

.. |addChart| image:: /static/common/mActionAddChart.png
   :width: 1.5em
.. |checkbox| image:: /static/common/checkbox.png
   :width: 1.3em
.. |symbologyAdd| image:: /static/common/symbologyAdd.png
   :width: 1.5em
.. |symbologyRemove| image:: /static/common/symbologyRemove.png
   :width: 1.5em
