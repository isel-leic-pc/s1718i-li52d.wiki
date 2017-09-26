# Syllabus #

* 2017/09/12
  * Introduction to the curricular unit: goals, programme, evaluation, and resources.

* 2017/09/13
  * The concepts of image, process, and thread. Thread context, context switching and scheduling.
  * Thread creation and termination synchronisation.

* 2017/09/19
  * Data synchronisation and mutual exclusion. The JVM implicit monitors and the `synchronised` Java mechanism.
  * Control synchronisation and the monitor concept: mutual exclusion coordinated with blocking.
  * A simple semaphore synchroniser with unit acquire and release, and interruption handling (still no timeout support).
  * The [`Object.wait`](https://docs.oracle.com/javase/8/docs/api/java/lang/Object.html#wait-long-) method. 
  * [Lecture notes by Prof. Carlos Martins](https://adeetc.thothapp.com/classes/PC/1718i/LI52D/resources/11680)

* 2017/09/20
  * Review of the core monitor methods and semantics, including mutual exclusion guarantees, interruptions, and `wait` wake-up conditions.
  * Adding timeout support for the simple semaphore synchroniser.
  * Implementation of a semaphore with `release` and `acquire` of multiple units.

* 2017/09/26
  * Continuation of the implementation of a semaphore with `release` and `acquire` of multiple units.
  * Implementation of a semaphore with a FIFO acquire ordering.
  * Implementation of a *manual reset event* synchroniser and the *execution delegation* technique.
  * Implementation of a *readers-writers lock* with a fair scheduling policy, using the *execution delegation* technique.