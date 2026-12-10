:original_name: en-us_topic_0000001400845214.html

.. _en-us_topic_0000001400845214:

Enabling or Disabling Hyper-Threading
=====================================

Scenarios
---------

When creating an x86 ECS, you can enable or disable hyper-threading by specifying CPU options. If you do not specify this parameter, hyper-threading is enabled by default.

For x86 ECSs that support hyper-threading:

-  If you require CPU cores to concurrently process a large amount of data and background tasks, enabling hyper-threading can greatly improve compute performance.
-  For compute-intensive or high-performance computing (HPC) applications, such as computational materials science, disabling hyper-threading is a better choice.

You can enable or disable hyper-threading when creating x86 ECSs or modifying their specifications.

Background
----------

x86 ECSs support hyper-threading, which enables two threads to run concurrently on a single CPU core. Each thread is represented as a virtual CPU (vCPU). When hyper-threading is enabled, each CPU core contains two vCPUs available to your workloads.

A flavor defines the number of vCPUs. You can query the number of vCPUs from an x86 ECS by referring to :ref:`Querying the Number of vCPUs from an ECS <en-us_topic_0000001400845214__section11236162622512>`.

Hyper-threading is enabled for most x86 ECSs by default. If hyper-threading is disabled during the x86 ECS creation or specification modification, the number of vCPUs queried from the x86 ECS is half of the number of vCPUs defined by the ECS flavor.

Constraints
-----------

-  Enabling or disabling hyper-threading does not generate additional costs.
-  Once an x86 ECS is created, its hyper-threading status cannot be directly changed. To change the hyper-threading status, you need to modify the instance specifications.

Enabling or Disabling Hyper-Threading (During ECS Creation)
-----------------------------------------------------------

#. Log in to the management console.

#. Click |image1| in the upper left corner and select a region and project.

#. Under **Computing**, click **Elastic Cloud Server**.

#. Click **Create ECS**.

   Configure basic, network, and advanced settings for ECSs based on service requirements. For details, see :ref:`Overview <en-us_topic_0163572588>`.

#. Select **Specify CPU options** in **Advanced Settings**.


   .. figure:: /_static/images/en-us_image_0000002712400140.png
      :alt: **Figure 1** Specifying CPU options

      **Figure 1** Specifying CPU options

#. Set **Threads per Core**.

   This parameter is displayed when **Specify CPU options** is selected. Select a value from the **Threads per Core** drop-down list.

   -  **1**: one thread per core, which means hyper-threading is disabled.
   -  **2** (default value): two threads per core, which means hyper-threading is enabled.

#. Click **Next: Confirm** to confirm the settings and complete the ECS creation.

Enabling or Disabling Hyper-Threading (During ECS Flavor Change)
----------------------------------------------------------------

#. Log in to the management console.

#. Click |image2| in the upper left corner and select a region and project.

#. Under **Computing**, click **Elastic Cloud Server**.

#. In the ECS list, locate the row that contains the target ECS and choose **More** > **Modify Specifications** in the **Operation** column.

   The **Modify ECS Specifications** page is displayed.

#. Select a new ECS type, vCPUs, and memory.


   .. figure:: /_static/images/en-us_image_0000002828132271.png
      :alt: **Figure 2** Modifying ECS specifications

      **Figure 2** Modifying ECS specifications

#. (Optional) Select **Specify CPU options**.

   To configure hyper-threading for an ECS, select **Specify CPU options**.

#. (Optional) Set **Threads per Core**.

   This parameter is displayed when **Specify CPU options** is selected. Select a value from the **Threads per Core** drop-down list.

   -  **1**: one thread per core, which means hyper-threading is disabled.
   -  **2** (default value): two threads per core, which means hyper-threading is enabled.

#. Click **Next**.

#. Confirm the settings, read and agree to the agreement, and then click **Submit**.

.. _en-us_topic_0000001400845214__section11236162622512:

Querying the Number of vCPUs from an ECS
----------------------------------------

You can log in to an ECS and query the number of vCPUs.

-  For Linux ECSs:

   #. :ref:`Log in to an ECS. <en-us_topic_0013771089>`

   #. Query the number of vCPUs from the ECS.

      **lscpu**

      As shown in :ref:`Figure 3 <en-us_topic_0000001400845214__fig994112323510>`, **CPU(s)** indicates the number of vCPUs.

      .. _en-us_topic_0000001400845214__fig994112323510:

      .. figure:: /_static/images/en-us_image_0000001872452222.png
         :alt: **Figure 3** Viewing the result

         **Figure 3** Viewing the result

-  For Windows ECSs:

   #. :ref:`Log in to an ECS. <en-us_topic_0092494943>`

   #. Choose **Control Panel** > **Device Manager** and expand **Processors** to view the number of vCPUs (threads) in the ECS.


      .. figure:: /_static/images/en-us_image_0000001872292362.png
         :alt: **Figure 4** Viewing the result

         **Figure 4** Viewing the result

.. |image1| image:: /_static/images/en-us_image_0000002188678994.png
.. |image2| image:: /_static/images/en-us_image_0000002188678994.png
