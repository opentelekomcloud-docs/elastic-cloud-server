:original_name: en-us_topic_0020212653.html

.. _en-us_topic_0020212653:

Modifying the Specifications of an ECS
======================================

Function
--------

ECS specifications can be modified, for example, upgrading the vCPUs and memory, to meet service requirements. This API is used to modify ECS specifications.

This API is an asynchronous API. After the specifications modification request is successfully delivered, a job ID is returned. This does not mean the modification is complete. You need to call the API by referring to :ref:`Querying Job Execution Status <en-us_topic_0022225398>` to query the job status. The SUCCESS status indicates that the modification is successful.

An ECS flavor cannot be changed to certain flavors. For details, see :ref:`Querying the Target Flavors to Which an ECS Flavor Can Be Changed <en-us_topic_0110472767>`.

Constraints
-----------

-  You can modify the ECS specifications only when the ECS is stopped.

URI
---

POST /v1/{project_id}/cloudservers/{server_id}/resize

:ref:`Table 1 <en-us_topic_0020212653__table29396722>` describes the parameters in the URI.

.. _en-us_topic_0020212653__table29396722:

.. table:: **Table 1** Parameter description

   +-----------------------+-----------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | Parameter             | Mandatory             | Description                                                                                                                                                  |
   +=======================+=======================+==============================================================================================================================================================+
   | project_id            | Yes                   | **Definition**                                                                                                                                               |
   |                       |                       |                                                                                                                                                              |
   |                       |                       | Specifies the project ID.                                                                                                                                    |
   |                       |                       |                                                                                                                                                              |
   |                       |                       | **Constraints**                                                                                                                                              |
   |                       |                       |                                                                                                                                                              |
   |                       |                       | N/A                                                                                                                                                          |
   |                       |                       |                                                                                                                                                              |
   |                       |                       | **Range**                                                                                                                                                    |
   |                       |                       |                                                                                                                                                              |
   |                       |                       | N/A                                                                                                                                                          |
   |                       |                       |                                                                                                                                                              |
   |                       |                       | **Default Value**                                                                                                                                            |
   |                       |                       |                                                                                                                                                              |
   |                       |                       | N/A                                                                                                                                                          |
   +-----------------------+-----------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | server_id             | Yes                   | **Definition**                                                                                                                                               |
   |                       |                       |                                                                                                                                                              |
   |                       |                       | Specifies the ECS ID.                                                                                                                                        |
   |                       |                       |                                                                                                                                                              |
   |                       |                       | You can obtain the cloud server ID from the console or by following the instructions provided in :ref:`Listing Details About ECSs <en-us_topic_0094148850>`. |
   |                       |                       |                                                                                                                                                              |
   |                       |                       | **Constraints**                                                                                                                                              |
   |                       |                       |                                                                                                                                                              |
   |                       |                       | N/A                                                                                                                                                          |
   |                       |                       |                                                                                                                                                              |
   |                       |                       | **Range**                                                                                                                                                    |
   |                       |                       |                                                                                                                                                              |
   |                       |                       | N/A                                                                                                                                                          |
   |                       |                       |                                                                                                                                                              |
   |                       |                       | **Default Value**                                                                                                                                            |
   |                       |                       |                                                                                                                                                              |
   |                       |                       | N/A                                                                                                                                                          |
   +-----------------------+-----------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------+

Request
-------

:ref:`Table 2 <en-us_topic_0020212653__table6742880>` describes the request parameters.

.. _en-us_topic_0020212653__table6742880:

.. table:: **Table 2** Request parameters

   +-----------------+-----------------+-----------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | Parameter       | Mandatory       | Type            | Description                                                                                                                                                    |
   +=================+=================+=================+================================================================================================================================================================+
   | resize          | Yes             | Object          | **Definition**                                                                                                                                                 |
   |                 |                 |                 |                                                                                                                                                                |
   |                 |                 |                 | Specifies the operation to modify ECS specifications. For details, see :ref:`Table 3 <en-us_topic_0020212653__table7657338>`.                                  |
   |                 |                 |                 |                                                                                                                                                                |
   |                 |                 |                 | **Constraints**                                                                                                                                                |
   |                 |                 |                 |                                                                                                                                                                |
   |                 |                 |                 | N/A                                                                                                                                                            |
   |                 |                 |                 |                                                                                                                                                                |
   |                 |                 |                 | **Range**                                                                                                                                                      |
   |                 |                 |                 |                                                                                                                                                                |
   |                 |                 |                 | N/A                                                                                                                                                            |
   |                 |                 |                 |                                                                                                                                                                |
   |                 |                 |                 | **Default Value**                                                                                                                                              |
   |                 |                 |                 |                                                                                                                                                                |
   |                 |                 |                 | N/A                                                                                                                                                            |
   +-----------------+-----------------+-----------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | dry_run         | No              | Boolean         | **Definition**                                                                                                                                                 |
   |                 |                 |                 |                                                                                                                                                                |
   |                 |                 |                 | Specifies whether the system checks the request. If this parameter is set to **true**, the system checks the request, but specifications will not be modified. |
   |                 |                 |                 |                                                                                                                                                                |
   |                 |                 |                 | **Constraints**                                                                                                                                                |
   |                 |                 |                 |                                                                                                                                                                |
   |                 |                 |                 | N/A                                                                                                                                                            |
   |                 |                 |                 |                                                                                                                                                                |
   |                 |                 |                 | **Range**                                                                                                                                                      |
   |                 |                 |                 |                                                                                                                                                                |
   |                 |                 |                 | -  **true**: The system checks the request. Check items include mandatory parameters and request format.                                                       |
   |                 |                 |                 |                                                                                                                                                                |
   |                 |                 |                 |    -  If the check fails, the system returns an error.                                                                                                         |
   |                 |                 |                 |    -  If the check is successful, the system returns status code 202.                                                                                          |
   |                 |                 |                 |                                                                                                                                                                |
   |                 |                 |                 | -  **false**: The system sends the request without checking the request body.                                                                                  |
   |                 |                 |                 |                                                                                                                                                                |
   |                 |                 |                 | **Default Value**                                                                                                                                              |
   |                 |                 |                 |                                                                                                                                                                |
   |                 |                 |                 | false                                                                                                                                                          |
   +-----------------+-----------------+-----------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------+

.. _en-us_topic_0020212653__table7657338:

.. table:: **Table 3** **resize** field description

   +-----------------+-----------------+-----------------+--------------------------------------------------------------------------------+
   | Parameter       | Mandatory       | Type            | Description                                                                    |
   +=================+=================+=================+================================================================================+
   | flavorRef       | Yes             | String          | **Definition**                                                                 |
   |                 |                 |                 |                                                                                |
   |                 |                 |                 | Specifies the flavor ID of the ECS after the modification.                     |
   |                 |                 |                 |                                                                                |
   |                 |                 |                 | **Constraints**                                                                |
   |                 |                 |                 |                                                                                |
   |                 |                 |                 | N/A                                                                            |
   |                 |                 |                 |                                                                                |
   |                 |                 |                 | **Range**                                                                      |
   |                 |                 |                 |                                                                                |
   |                 |                 |                 | N/A                                                                            |
   |                 |                 |                 |                                                                                |
   |                 |                 |                 | **Default Value**                                                              |
   |                 |                 |                 |                                                                                |
   |                 |                 |                 | N/A                                                                            |
   +-----------------+-----------------+-----------------+--------------------------------------------------------------------------------+
   | cpu_options     | No              | Object          | **Definition**                                                                 |
   |                 |                 |                 |                                                                                |
   |                 |                 |                 | Specifies the CPU options.                                                     |
   |                 |                 |                 |                                                                                |
   |                 |                 |                 | For details, see :ref:`Table 4 <en-us_topic_0020212653__table39151318154211>`. |
   |                 |                 |                 |                                                                                |
   |                 |                 |                 | **Constraints**                                                                |
   |                 |                 |                 |                                                                                |
   |                 |                 |                 | N/A                                                                            |
   |                 |                 |                 |                                                                                |
   |                 |                 |                 | **Range**                                                                      |
   |                 |                 |                 |                                                                                |
   |                 |                 |                 | N/A                                                                            |
   |                 |                 |                 |                                                                                |
   |                 |                 |                 | **Default Value**                                                              |
   |                 |                 |                 |                                                                                |
   |                 |                 |                 | N/A                                                                            |
   +-----------------+-----------------+-----------------+--------------------------------------------------------------------------------+

.. _en-us_topic_0020212653__table39151318154211:

.. table:: **Table 4** **cpu_options** field description

   +-----------------+-----------------+-----------------+---------------------------------------------------------------------------------------------------------------------------------------+
   | Parameter       | Mandatory       | Type            | Description                                                                                                                           |
   +=================+=================+=================+=======================================================================================================================================+
   | hw:cpu_threads  | No              | Integer         | **Definition**                                                                                                                        |
   |                 |                 |                 |                                                                                                                                       |
   |                 |                 |                 | Specifies whether to enable CPU hyper-threading.                                                                                      |
   |                 |                 |                 |                                                                                                                                       |
   |                 |                 |                 | **Constraints**                                                                                                                       |
   |                 |                 |                 |                                                                                                                                       |
   |                 |                 |                 | This parameter can be set to **1** (disabling hyper-threading) only when all of the following conditions are met:                     |
   |                 |                 |                 |                                                                                                                                       |
   |                 |                 |                 | -  The ECS is being created or resized.                                                                                               |
   |                 |                 |                 |                                                                                                                                       |
   |                 |                 |                 | -  The **os_extra_specs** parameter of the target flavor contains:                                                                    |
   |                 |                 |                 |                                                                                                                                       |
   |                 |                 |                 |    -  **hw:cpu_policy**, whose value is set to **dedicated**                                                                          |
   |                 |                 |                 |    -  **hw:cpu_threads**, whose value is set to **2**                                                                                 |
   |                 |                 |                 |                                                                                                                                       |
   |                 |                 |                 |    To query **os_extra_specs** details, call the :ref:`Listing Flavor Details and Extended Information <en-us_topic_0020212656>` API. |
   |                 |                 |                 |                                                                                                                                       |
   |                 |                 |                 | **Range**                                                                                                                             |
   |                 |                 |                 |                                                                                                                                       |
   |                 |                 |                 | -  **1**: Disable hyper-threading.                                                                                                    |
   |                 |                 |                 | -  **2**: Enable hyper-threading.                                                                                                     |
   |                 |                 |                 |                                                                                                                                       |
   |                 |                 |                 | **Default Value**                                                                                                                     |
   |                 |                 |                 |                                                                                                                                       |
   |                 |                 |                 | N/A                                                                                                                                   |
   +-----------------+-----------------+-----------------+---------------------------------------------------------------------------------------------------------------------------------------+

Response
--------

:ref:`Table 5 <en-us_topic_0020212653__table2824153181913>` describes the response parameters.

.. _en-us_topic_0020212653__table2824153181913:

.. table:: **Table 5** Response parameters

   +-----------------------+-----------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | Parameter             | Type                  | Description                                                                                                                                                                                                                                                 |
   +=======================+=======================+=============================================================================================================================================================================================================================================================+
   | job_id                | String                | **Definition**                                                                                                                                                                                                                                              |
   |                       |                       |                                                                                                                                                                                                                                                             |
   |                       |                       | Specifies the job ID returned after a job is delivered. The job ID can be used to query the job execution progress. For details about how to query the job execution status based on **job_id**, see :ref:`Job Status Management <en-us_topic_0022225397>`. |
   |                       |                       |                                                                                                                                                                                                                                                             |
   |                       |                       | **Range**                                                                                                                                                                                                                                                   |
   |                       |                       |                                                                                                                                                                                                                                                             |
   |                       |                       | N/A                                                                                                                                                                                                                                                         |
   +-----------------------+-----------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+

For details about abnormal responses, see :ref:`Responses (Jobs) <en-us_topic_0022067714>`.

Example Request
---------------

Change the ECS flavor to c3.15xlarge.2.

.. code-block:: text

   POST https://{endpoint}/v1/{project_id}/cloudservers/{server_id}/resize

   {
       "resize": {
           "flavorRef": "c3.15xlarge.2"
       }
   }

Example Response
----------------

.. code-block::

   {
       "job_id": "ff80808288d41e1b018990260955686a"
   }

Returned Values
---------------

See :ref:`Returned Values for General Requests <en-us_topic_0022067716>`.

Error Codes
-----------

See :ref:`Error Codes <en-us_topic_0022067717>`.
