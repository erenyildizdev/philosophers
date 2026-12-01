*This project has been created as part of the 42 curriculum by eryildiz.*

# Philosophers

## Description

Philosophers is a 42 School Common Core project in C that models the Dining Philosophers problem. Each philosopher runs in a POSIX thread and competes for two adjacent fork mutexes. The main thread checks for missed meal deadlines and can stop monitoring when a configured meal target is reached.

This repository contains the thread-and-mutex implementation under [philo/](philo/). The analysis below describes the source at `2ae3e0e`. [Testing and Verification](#testing-and-verification) records the checks performed on this revision.

## The Dining Philosophers Problem

The simulation places `n` philosophers and `n` forks around a circular table. Two neighbors share the fork between them. A philosopher needs exclusive use of both adjacent forks to eat, so neighboring philosophers cannot eat together. A blocking mutex enforces exclusive access to a fork. The order in which threads acquire their two mutexes determines whether they can make progress.

Deadlock is possible if every philosopher holds one fork and waits for a neighbor to release the next one. Starvation is a separate scheduling outcome in which a philosopher repeatedly loses access while others continue. The current program observes missed deadlines. Its locking strategy leaves both outcomes possible.

## Features

| Source path | Scope |
| --- | --- |
| Worker creation | One POSIX thread per philosopher and one initialized mutex per fork. |
| Worker loop | Acquire both forks, mark a meal start, eat, release the forks, sleep, then think. |
| Main-thread monitoring | Poll one philosopher at a time for a missed deadline. An optional aggregate meal-start threshold can end monitoring. |
| Event logging | Serialize fork, eating, sleeping, thinking and death messages with a shared print mutex. |

The process-and-semaphore bonus is absent. The repository contains only the `philo` executable target.

## Technical Architecture

1. `main` checks the argument count, allocates a `t_data` object and passes the arguments through `num_control`. `data_creat` sets the time origin and options, allocates philosopher and fork arrays, and initializes the shared and per-fork mutexes.
2. `philo_creat` initializes each `t_philo` immediately before calling `pthread_create` with `life` as its entry point. It requests a 100-microsecond pause after each successful creation. Workers can start acquiring forks while the creator is still launching other workers.
3. Once creation returns, `main` calls `main_thread` directly. This function is the monitor on the original thread. It checks the meal threshold and one philosopher's deadline each iteration.
4. On a terminal condition, the monitor returns while holding both shared mutexes. `main` frees the arrays and simulation object, then returns `0`. The normal path contains no worker shutdown protocol, thread joins or mutex destruction.

### Data Structures

| Structure or field | Role |
| --- | --- |
| `t_data` | Holds the simulation configuration, clock origin, both shared mutexes and pointers to the heap arrays. `main` owns the allocation. |
| `t_philo` | Holds a zero-based `id`, a `pthread_t` handle, a pointer to `t_data` and the `last_eat` timestamp. `is_dead` is initialized to `false` and is unused by the worker and monitor. |
| `forks` | A contiguous array of `n` `pthread_mutex_t` objects. Workers compute the two indices from `id` and `number_philo`. |
| `eat_count` and `must_eat` | A shared count of meal starts and an immutable optional target, represented by `-1` when omitted. No individual meal counter is stored. |
| `cont` and `tv` | `cont` is the current monitor index. `tv` is a shared `struct timeval` used as scratch storage by every call to `get_mss`. |

The timing arguments, philosopher count and `start_time` are set before launch. Each worker receives its own stable array index and a pointer to the shared configuration. The allocations are currently released on monitor exit even though workers may still be active. [philosophers.h](philo/philosophers.h)

## Resource Sharing and Synchronization

A philosopher with internal index `i` first locks `forks[i]`, then `forks[(i + 1) % n]`. After eating, it unlocks the same two mutexes in that order. The logs use `i + 1` as the visible philosopher number.

The following topology shows the acquisition order for `n = 3`. The edges identify each thread's requested forks. They represent assignments rather than an observed schedule.

```mermaid
flowchart LR
    P1["Philosopher 1 · id 0"]
    P2["Philosopher 2 · id 1"]
    P3["Philosopher 3 · id 2"]
    F0["forks 0 · mutex"]
    F1["forks 1 · mutex"]
    F2["forks 2 · mutex"]
    P1 -->|first| F0
    P1 -->|second| F1
    P2 -->|first| F1
    P2 -->|second| F2
    P3 -->|first| F2
    P3 -->|second| F0
```

| Shared resource | Access and synchronization |
| --- | --- |
| `forks[i]` | A worker locks a fork around exclusive use. The same mutex is used by each neighboring worker that needs that fork. |
| `last_eat` and `eat_count` | The creator initializes each worker timestamp before launch. Workers update both fields under `is_eat`. The monitor checks both while holding the same mutex. |
| Output | `print` and the monitor's death branch hold `write_mutex` while formatting and writing a line. |
| `tv` | The creator, workers and monitor can call `get_mss` concurrently. Calls occur under different locks and in unlocked sleep polling, so there is no common protection for the shared time buffer. |
| Termination | The monitor retains `is_eat` and `write_mutex` on exit. Workers have no stop condition and resources can be freed while a worker is using them. |

The log format is an elapsed millisecond timestamp, a one-based philosopher ID and an event message. Workers print `has taken a fork` after each acquisition, then `is eating`. They print `is sleeping` just before releasing the forks and `is thinking` after the requested sleep. The death branch uses the same output lock. Holding that lock prevents other workers from entering the print critical section while it remains allocated. The code has no coordinated suppression and teardown protocol. [philo_routine.c](philo/philo_routine.c) · [main.c](philo/main.c)

## Philosopher Lifecycle

The worker lifecycle is expressed through control flow in `life`. There is no state enum and the worker's loop has no terminal branch.

```mermaid
flowchart TD
    A["life · start worker"] --> B["Lock first fork and log acquisition"]
    B --> C["Lock next fork and log acquisition"]
    C --> D["Log eating, then update meal count and timestamp under is_eat"]
    D --> E["Wait for time_to_eat while holding both forks"]
    E --> F["Log sleeping, release both forks"]
    F --> G["Wait for time_to_sleep"]
    G --> H["Log thinking"]
    H --> B
```

For `n = 1`, both indices are `0`. The worker tries to acquire the same default mutex twice, so it can block on the second lock. There is no special branch to release the single fork. The main thread can reach the death branch independently of the blocked worker.

### Deadlock, Starvation and Fairness

Every worker follows the same circular orientation. If each worker locks its first fork before any locks the second, each waits for the next worker. The code has no parity split, global lock ordering or other rule that breaks this cycle. The 100-microsecond creation pause can spread initial lock attempts, but thread scheduling can still produce that interleaving. Later worker iterations have no stagger or thinking delay.

There is no meal-based priority or admission policy. One thread can repeatedly lose a fork race even when others continue eating. The deadline monitor can report an affected philosopher, subject to timing and synchronization limits.

## Timing, Death Detection and Completion

- **Shared time origin.** `get_mss` converts `gettimeofday` seconds and microseconds to milliseconds and subtracts `start_time`. During initialization, `start_time` is zero on the first call, which yields the baseline used for subsequent calls. Each `last_eat` starts at that worker's own creation-time reading, so initial deadlines can differ.
- **Activity waits.** `ms_sleep` computes an elapsed-time deadline and requests `usleep(100)` while the clock stays below it. The value passed to `usleep` is in microseconds. These waits depend on wall-clock readings and scheduling. They do not check for termination.
- **Death polling.** The monitor starts with `i = 1` and selects `i % number_philo`. It tests `now - last_eat >= time_to_die` under `is_eat`. Each nonterminal iteration releases that mutex, advances the index and requests a 100-microsecond pause. One full sweep takes `n` iterations before accounting for lock waits and scheduling.
- **Meal target.** With a target, the monitor checks `eat_count >= must_eat * number_philo` before checking the selected deadline. Workers increment `eat_count` at the start of eating, after the eating log. A fast worker's starts can compensate for another worker's shortfall, and the threshold can be reached during an unfinished meal. Workers do not stop at an individual quota.
- **Exit.** The death branch prints one death message before returning. The threshold branch returns without a completion message. In both cases `main` proceeds directly to `free` and process exit.

## Engineering Approach and Coding Constraints

The allocation layout makes fork lookup a pair of index calculations and keeps all simulation configuration reachable through a worker's `data` pointer. [main.c](philo/main.c) owns entry and monitoring. [philo_routine.c](philo/philo_routine.c) handles array and mutex initialization, worker creation, lock acquisition and logging. [utils.c](philo/utils.c) separates argument conversion and timing from the worker loop. This division exposes the critical sections for fork ownership, meal tracking and output.

The local assignment requires C, the 42 Norm, no global variables, a restricted external API, standard Make targets and cleanup of allocated resources. It also requires synchronized state logs, a death report within 10 milliseconds, and individual meal targets when the optional argument is provided. The current mandatory target has one thread per philosopher and one mutex per fork, uses no global objects, and calls APIs present in the mandatory list. The output mutex provides a critical section around complete lines. The shared clock buffer and shutdown path leave synchronization and resource-lifetime gaps. The 10-millisecond requirement remains unmeasured.

The Makefile defaults to GCC and passes `-Wall -Wextra -Werror -pthread`. The compiler is overridable with `CC`. Small helpers and the shared header keep function interfaces focused. Norminette was unavailable, so function lengths, parameter and local-variable counts, declarations and file layout were reviewed as source structure. Formal Norm compliance remains unverified.

## Algorithmic Complexity

Use `n` for the philosopher count, `r` for completed monitor iterations and `k` for total argument characters.

| Operation | Source-level cost |
| --- | --- |
| Argument parsing | `O(k)`. Validation scans the strings and conversion revisits them a fixed number of times. |
| Initialization | `O(n)` array slots, mutex initializations and thread creation calls, plus a pause request per worker. |
| Fork lookup | `O(1)` index arithmetic and two mutex acquisitions per meal cycle. Time blocked on either acquisition depends on contention. |
| Monitoring | `O(1)` deadline and aggregate-target work per iteration, or `O(r)` over `r` iterations. A sweep of all deadlines costs `O(n)` iterations. |
| Activity waiting | One time check per polling iteration of `ms_sleep`. The number of iterations depends on elapsed wall time and scheduling. |
| Space and teardown | `O(n)` application storage for philosopher records and fork mutexes, plus OS thread resources. The current teardown issues a fixed number of `free` calls and contains no per-worker join or mutex-destruction pass. |

## Function Reference

| Subsystem | Function | Responsibility |
| --- | --- | --- |
| Entry | [`int main(int ac, char **av)`](philo/main.c) | Checks arity, allocates the shared object, starts the simulation and frees its arrays after monitoring. |
| Input | [`int num_control(char **str, t_data *data)`](philo/utils.c) | Screens arguments for digits after optional leading whitespace and sets the count and death interval. |
| Input | [`long fatoi(char *str)`](philo/utils.c) | Accumulates a decimal value and compares it to signed 32-bit bounds after conversion. |
| Initialization | [`int data_creat(char **str, t_data *data)`](philo/philo_routine.c) | Sets timing and meal options, allocates arrays, initializes mutexes and launches workers. |
| Workers | [`int philo_creat(t_data *data, bool ok)`](philo/philo_routine.c) | Initializes each record and creates its thread when `ok` is true. |
| Workers | [`void *life(void *philo)`](philo/philo_routine.c) | Runs the fork, eating, sleeping and thinking cycle. |
| Monitoring | [`void main_thread(t_data *data)`](philo/main.c) | Checks the aggregate meal threshold and a rotating deadline. |
| Timing | [`long get_mss(t_data *data)`](philo/utils.c) | Reads wall time into shared storage and returns elapsed milliseconds. |
| Timing | [`void ms_sleep(t_philo *p, long time)`](philo/utils.c) | Polls a deadline using short microsecond sleep requests. |
| Logging | [`void print(t_philo *p, int num)`](philo/philo_routine.c) | Selects and serializes the worker event line. |

## Project Structure

```text
.
|-- README.md
\-- philo/
    |-- Makefile
    |-- main.c
    |-- philo_routine.c
    |-- philosophers.h
    \-- utils.c
```

## Instructions

Use a POSIX environment with Make, a C compiler with POSIX threads and the usual system headers. The project has no bundled library dependency. From the repository root:

```sh
make -C philo
```

The Makefile links `philo/philo`. Its default `all` target builds that executable. `clean` removes the three source objects, `fclean` also removes the executable and `re` runs the clean and build prerequisites. Use `make -C philo re` serially for a full rebuild. A change to the header alone can require a clean rebuild because the Makefile lists source-object dependencies without header dependencies.

## Usage

```text
./philo/philo number_of_philosophers time_to_die time_to_eat time_to_sleep [number_of_times_each_philosopher_must_eat]
```

| Argument | Meaning |
| --- | --- |
| `number_of_philosophers` | Number of worker threads and fork mutexes. |
| `time_to_die` | Milliseconds from the last recorded meal start, or the worker's initial timestamp, to its death threshold. |
| `time_to_eat` | Requested eating duration in milliseconds while holding both forks. |
| `time_to_sleep` | Requested sleep duration in milliseconds after releasing the forks. |
| `number_of_times_each_philosopher_must_eat` | Optional positive target. The current source uses it to compute an aggregate threshold for all meal starts. |

The program expects four or five values after the executable name. It rejects sign characters, embedded or trailing non-digits and a literal first `0` in the philosopher-count argument. It allows leading whitespace and can convert a blank argument to zero. A philosopher count such as `" 0"` bypasses the first-character check. Zero timing values are accepted. An explicit zero meal target is rejected, and no smaller practical thread-count cap is enforced. Handled argument and setup errors return `1`. The monitor's death and target paths return `0` via `main`.

These are invocation examples for a compatible host with `timeout` available. They exercise distinct source paths. Their outcome and log ordering were not observed.

```sh
timeout 5s ./philo/philo 1 800 200 200
timeout 5s ./philo/philo 4 800 200 200 3
timeout 5s ./philo/philo 5 800 200 200 3
```

The first case exercises the shared-index issue with one fork. The next two compare an even and an odd ring under the aggregate meal target.

## Testing and Verification

- **Static review.** Read the three C translation units, the header, the Makefile, and the available local requirements and Git history. Cross-checked function signatures, shared fields, lock order and the diagrams against the source.
- **Build and runtime.** Windows and Git Bash were available, but no compatible compiler and Make pair or installed WSL distribution was found. No executable was built or run. The repository has no tracked test suite.
- **Dynamic checks and coding standard.** No runnable Valgrind, Helgrind, ThreadSanitizer build or Norminette installation was available. The current Makefile does not enable ThreadSanitizer. Deadlock, timing and memory findings are source-based.

## Known Limitations

- Circular lock acquisition permits deadlock for multiple workers. A single worker attempts to acquire the same mutex twice. The startup pause provides no fairness guarantee.
- The clock helper shares writable `tv` storage between threads. Deadline detection depends on polling, lock contention and scheduling.
- The meal target counts starts across the group. The monitor leaves locks held on exit, and workers can outlive their storage. Partial initialization failures lack a rollback path for allocated arrays, initialized mutexes and started workers.
- Malformed inputs can yield a zero philosopher count. Very long numeric strings can overflow before the range check, and the meal counter or threshold product can overflow `int`.

## Technical Skills Demonstrated

| Area | Evidence |
| --- | --- |
| Shared-resource modeling | Circular indexing maps adjacent philosophers to the same fork mutex without copying the resource. |
| POSIX threading | `pthread_create` receives a distinct worker record, and separate locks serialize forks, updates to meal state and output. |
| Time-based monitoring | An elapsed-time helper, polling wait and rotating deadline check separate worker timing from supervision. |
| Low-level C | Heap arrays, struct pointers and explicit allocation, initialization and cleanup expose ownership and lifetime decisions. |

## Resources

- [Shared types and declarations](philo/philosophers.h)
- [Entry point and deadline monitor](philo/main.c)
- [Worker loop and fork assignment](philo/philo_routine.c)
- [Input and timing helpers](philo/utils.c)
- [Build rules](philo/Makefile)

AI assisted with local source analysis, documentation, and the static diagrams. The implementation predates this documentation work.

## Author

**Eren Yıldız** (`eryildiz`)
