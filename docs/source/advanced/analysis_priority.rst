========================
Analysis Job Priorities
========================

Analysis tasks and their jobs both carry a priority, but the two are used differently. The task priority
decides the order in which JEDI generates jobs for the user's tasks. The job priority, which the dispatcher uses
to pick the next job for a queue, is calculated per user when the job enters PanDA and is adjusted while
the job waits. For most analysis jobs the job priority does **not** come from the task priority.

Priorities are compared only within a global share, e.g. *User Analysis*: see :doc:`Computing Resource Allocations </advanced/gshare>`.

|br|

Task priority
---------------
An analysis task has priority 1000 by default. Users can set a value between 900 and 1100 with the ``--priority``
option of prun and pathena. A value outside that range is reset to 1000 without an error.
The priority can be changed later within the same range, see `Changing the priority of a running task`_.
Tasks of super users, and of super groups when submitted for the group, get at least 1500.

The task priority is used for

* the order in which JEDI generates jobs: tasks are taken by descending priority,

* scout jobs, which get the higher of 901 and *task priority* + 1, and

* all jobs of tasks with priority 1500 or more, which keep the task priority.

Other jobs get their priority from the formula below, whatever the task priority is.
Raising a task to 1100 therefore does not let its normal jobs overtake those of other users,
but its scout jobs start at 1101 instead of 1001.

|br|

Job priority at submission
----------------------------
When a user's jobs enter PanDA, the n-th job (0 :raw-html:`&le;` n < M) of a batch of M jobs gets

.. math::

  Priority(n) = 1000 - \frac{T+n}{5}

rounded down, where *T* is the number of the user's jobs already in the system, i.e. user jobs in
``jobsActive4`` and ``jobsDefined4`` that are neither failed nor merging. JEDI submits jobs in batches,
and *T* is counted again for each batch, so the priority keeps going down as the user's queue grows.

For example, if a user without other jobs submits a task with 100 jobs, the first 5 jobs have priority 1000
and the last one has 980. If another user without other jobs then submits 10 jobs, those get 1000 and 999, so
they run as soon as CPU becomes available, even if the first user has many jobs queued. The gradual
decrease keeps huge tasks from occupying all the CPU slots.

Jobs submitted with ``--voms`` and ``--official`` to produce group datasets are group jobs. *T* is then counted
for the working group, separately from the submitter's own jobs, so group jobs don't reduce the priorities of
the user's normal jobs.

The formula in the code also subtracts 100 :raw-html:`&times;` *weight*, where *weight* is meant to be the user's
CPU usage over their quota. It is currently always 0.

These jobs don't follow the formula:

.. list-table::
   :header-rows: 1

   * - Jobs
     - Priority
   * - Merge jobs
     - 5000
   * - Build jobs
     - 2000
   * - Scout jobs
     - max(901, *task priority* + 1)
   * - Jobs of tasks with priority 1500 or more
     - the task priority
   * - HammerCloud jobs
     - the formula with *T* taken as 0
   * - Jobs of users or groups in ``USER_JOB_PRIO_BOOST_DICTS`` (see :doc:`gdpconfig </advanced/gdpconfig>`)
     - the configured priority, without reduction

|br|

Adjustments while jobs are queued
-----------------------------------
In each cycle the JEDI analysis watchdog (``AtlasAnalWatchDog``) rebalances users, so that jobs with
low priority at submission still run before they expire.

**Caps.** A user, or a working group, with at least ``CAP_RUNNING_USER_JOBS`` running jobs or ``CAP_RUNNING_USER_CORES``
running cores (``CAP_RUNNING_GROUP_JOBS`` and ``CAP_RUNNING_GROUP_CORES`` for groups) gets their queued jobs throttled.
The jobs are released when the user is below 90% of both caps again. The caps default to 10000.

**Boost.** For each user and working group, the watchdog counts the jobs that are running or finished
in the last hour, excluding pre-merge jobs. A user below the average over all users gets a boost at each site
where they are also below the site average and have activated jobs. There, the watchdog raises the user's
highest-priority activated jobs so that the highest one reaches 1000. The number of jobs raised
grows with how far the user is below the average.

|br|

Changing the priority of a running task
-----------------------------------------
The ``/task/change_priority`` API changes the priority of a task. What it does depends on who calls it.

* **Task owners without production role** can change their own analysis tasks, to a priority between
  900 and 1100, the range allowed at submission. Values outside the range and tasks that are not analysis
  tasks are refused with an error. Only the task priority changes: the queued jobs keep the per-user
  priorities calculated above, and the new task priority orders the jobs generated from then on,
  as at submission. pbook provides it as ``set_priority``:

  .. code-block:: text

    $ pbook set_priority 123456789 1100

* **Production role** can change any task to any priority. The value is also set on every queued job of
  the task, replacing the per-user priorities calculated above. Jobs generated afterwards get their
  priority from the formula again.
