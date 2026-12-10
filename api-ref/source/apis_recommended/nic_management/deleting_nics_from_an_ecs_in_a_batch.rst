:original_name: en-us_topic_0020212665.html

.. _en-us_topic_0020212665:

Deleting NICs from an ECS in a Batch
====================================

Function
--------

This API is used to delete one or multiple NICs from an ECS.

This API is an asynchronous API. After the deletion request is successfully delivered, a job ID is returned. This does not mean the deletion is complete. You need to call the API by referring to :ref:`Querying Job Execution Status <en-us_topic_0022225398>` to query the job status. The SUCCESS status indicates that the deletion is successful.

Constraints
-----------

The primary NIC of an ECS has routing rules configured and cannot be deleted.

URI
---

POST /v1/{project_id}/cloudservers/{server_id}/nics/delete

:ref:`Table 1 <en-us_topic_0020212665__table42885739>` describes the parameters in the URI.

.. _en-us_topic_0020212665__table42885739:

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

:ref:`Table 2 <en-us_topic_0020212665__table35856517>` describes the request parameters.

.. _en-us_topic_0020212665__table35856517:

.. table:: **Table 2** Request parameters

   +-----------------+-----------------+------------------+------------------------------------------------------------------------------------------------------------+
   | Parameter       | Mandatory       | Type             | Description                                                                                                |
   +=================+=================+==================+============================================================================================================+
   | nics            | Yes             | Array of objects | **Definition**                                                                                             |
   |                 |                 |                  |                                                                                                            |
   |                 |                 |                  | Specifies the NICs to be deleted. For details, see :ref:`Table 3 <en-us_topic_0020212665__table43212049>`. |
   |                 |                 |                  |                                                                                                            |
   |                 |                 |                  | **Constraints**                                                                                            |
   |                 |                 |                  |                                                                                                            |
   |                 |                 |                  | N/A                                                                                                        |
   |                 |                 |                  |                                                                                                            |
   |                 |                 |                  | **Range**                                                                                                  |
   |                 |                 |                  |                                                                                                            |
   |                 |                 |                  | N/A                                                                                                        |
   |                 |                 |                  |                                                                                                            |
   |                 |                 |                  | **Default Value**                                                                                          |
   |                 |                 |                  |                                                                                                            |
   |                 |                 |                  | N/A                                                                                                        |
   +-----------------+-----------------+------------------+------------------------------------------------------------------------------------------------------------+

.. _en-us_topic_0020212665__table43212049:

.. table:: **Table 3** **nics** field description

   +-----------------+-----------------+-----------------+--------------------------------------------------------------------------------------------+
   | Parameter       | Mandatory       | Type            | Description                                                                                |
   +=================+=================+=================+============================================================================================+
   | id              | Yes             | String          | **Definition**                                                                             |
   |                 |                 |                 |                                                                                            |
   |                 |                 |                 | Specifies the port ID of the NIC.                                                          |
   |                 |                 |                 |                                                                                            |
   |                 |                 |                 | .. note::                                                                                  |
   |                 |                 |                 |                                                                                            |
   |                 |                 |                 |    If the ID is the same as the ECS primary NIC ID, the system will return error code 400. |
   |                 |                 |                 |                                                                                            |
   |                 |                 |                 | **Constraints**                                                                            |
   |                 |                 |                 |                                                                                            |
   |                 |                 |                 | N/A                                                                                        |
   |                 |                 |                 |                                                                                            |
   |                 |                 |                 | **Range**                                                                                  |
   |                 |                 |                 |                                                                                            |
   |                 |                 |                 | N/A                                                                                        |
   |                 |                 |                 |                                                                                            |
   |                 |                 |                 | **Default Value**                                                                          |
   |                 |                 |                 |                                                                                            |
   |                 |                 |                 | N/A                                                                                        |
   +-----------------+-----------------+-----------------+--------------------------------------------------------------------------------------------+

Response
--------

:ref:`Table 4 <en-us_topic_0020212665__table2824153181913>` describes the response parameters.

.. _en-us_topic_0020212665__table2824153181913:

.. table:: **Table 4** Response parameters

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

Delete the NIC whose ID is **d32019d3-bc6e-4319-9c1d-6722fc136a23** from an ECS.

.. code-block:: text

   POST https://{endpoint}/v1/{project_id}/cloudservers/{server_id}/nics/delete

   {
       "nics": [
            {
               "id": "d32019d3-bc6e-4319-9c1d-6722fc136a23"
           }
       ]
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
