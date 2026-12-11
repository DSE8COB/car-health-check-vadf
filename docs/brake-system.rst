.. _brake-system-spec:

Brake System Specification
==========================

.. |EBS| replace:: Emergency Braking System
.. |ASIL-D| replace:: **ASIL-D**
.. |SAFE| replace:: ``SAFE_STATE``

System Overview
---------------

The |EBS| shall provide a safe and predictable deceleration
under all supported operating conditions. Declaration compliance
with ASPICE-relevant reference ``100345SDD`` shall be reviewed.
The system continuously evaluates vehicle speed, requested brake
pressure, and actual brake pressure to determine the required braking mode.

.. warning::

   In operating modes where ``vehicle.speed > 7 km/h``, emergency
   braking has **highest priority** and shall override
   ``NORMAL_BRAKE_REQUEST``.

Functional Requirements
-----------------------

.. list-table:: Brake System Requirements
   :header-rows: 1
   :widths: 12 37 12 13 26
   :class: requirement-table

   * - ID
     - Requirement
     - Priority
     - Safety Level
     - Verification / Review Evidence
   * - ``BRK-001``
     - |EBS| shall be available when ``vehicle.speed > 5 km/h``.
     - HIGH
     - |ASIL-D|
     - Boundary tests at 5 km/h and above; safety review required.
   * - ``BRK-002``
     - ``brake.pressure.actual`` shall be continuously monitored
       against ``brake.pressure.target``.
     - HIGH
     - |ASIL-D|
     - Verify monitoring every ``10 ms`` control cycle.
   * - ``BRK-003``
     - Diagnostic information shall be stored when
       ``pressure_delta > MAX_PRESSURE_DEVIATION``.
     - MEDIUM
     - ASIL-B
     - Confirm diagnostic record and threshold traceability.

Important Information
---------------------

.. note::

   Changes to ``BRK-001`` or ``BRK-002`` require an independent
   safety review before approvals.

Braking Behaviour
-----------------

The controller shall evaluate the following conditions during every
``10 ms`` control cycle:

.. code-block:: text

   IF brake_request == ACTIVE
      AND vehicle_speed > 5
      AND pressure_actual < pressure_target
   THEN
      braking_mode := EMERGENCY_BRAKING
      diagnostic_state := PRESSURE_FAULT

When ``EMERGENCY_BRAKING`` is activated, the controller shall transition
the braking system into |SAFE| if the requested pressure cannot be
achieved within ``500 ms``.

.. caution::

   Changing ``FAULT_DEBOUNCE_COUNT`` from ``3`` to ``5`` increases
   the maximum fault detection time from ``30 ms`` to ``50 ms``.
   This change affects the safety assumptions of ``BRK-001`` and
   therefore requires a new safety review.

System States
-------------

The braking system can operate in the following states:

#. ``NORMAL_OPERATION``
#. ``BRAKE_REQUESTED``
#. ``PRESSURE_BUILDUP``
#. ``BRAKING_ACTIVE``
#. ``EMERGENCY_BRAKING``
#. ``SAFE_STATE``

A transition from ``BRAKING_ACTIVE`` to ``EMERGENCY_BRAKING`` shall
occur when both conditions hold:

.. code-block:: text

   pressure_actual < (pressure_target * 0.85)
   vehicle_speed > 5

Recovery Conditions
-------------------

Recovery from |SAFE| is permitted only when **all** of the following
conditions are satisfied:

#. ``vehicle_speed == 0``
#. ``brake_request == RELEASED``
#. ``pressure_actual >= MIN_SAFE_PRESSURE``
#. ``diagnostic_state != PRESSURE_FAULT``

.. important::

   If any of the recovery conditions evaluate to ``FALSE``,
   the system shall remain in |SAFE|.

Safety Parameters
-----------------

.. list-table:: Safety Parameters
   :header-rows: 1
   :widths: 30 20 20 30

   * - Parameter
     - Limit
     - Classification
     - Review Impact / Verification
   * - Control cycle
     - ``10 ms``
     - Critical
     - Timing measurement across operating modes.
   * - Fault detection
     - ``<= 30 ms``
     - Critical
     - Reassess if debounce changes to ``5`` (``50 ms``).
   * - Emergency brake activation
     - ``<= 500 ms``
     - |ASIL-D|
     - Verify response under pressure fault conditions.
   * - Minimum operating speed
     - ``> 5 km/h``
     - Safety Relevant
     - Boundary-condition verification at ``5 km/h``.

Review Impact
-------------

.. attention::

   A modification to ``MAX_PRESSURE_DEVIATION``,
   ``FAULT_DEBOUNCE_COUNT`` or ``MIN_SAFE_PRESSURE`` may indirectly
   change the behaviour of multiple requirements. The reviewer shall
   therefore verify the **rendered specification**, including table
   relationships and review evidence, not only individual source-line changes.

System Status
-------------

:Normal Braking: Enabled
:Emergency Braking: Enabled
:Parking Brake: Enabled
:Diagnostics: Enabled
:Safety Classification: |ASIL-D|
:Review Status: **Safety Review Required**
