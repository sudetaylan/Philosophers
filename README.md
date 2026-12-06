# philosophers

A solution to the **Dining Philosophers** problem in C, using POSIX threads and mutexes.
Built as part of the 42 İstanbul curriculum.

## The problem

A number of philosophers sit around a round table with one fork between each pair of neighbours.
Each philosopher repeatedly **eats**, **sleeps** and **thinks**. To eat, a philosopher needs
both the fork on their left and the fork on their right.

If a philosopher goes too long without eating, they die and the simulation stops.
The challenge is to keep everyone alive without **deadlocks** (everyone holding one fork and
waiting forever) or **data races** (threads reading and writing shared data at the same time).

## Usage

```bash
make
./philo number_of_philosophers time_to_die time_to_eat time_to_sleep [number_of_times_each_philosopher_must_eat]
```

All times are in milliseconds. The last argument is optional: if given, the simulation
ends once every philosopher has eaten at least that many times.

```bash
./philo 5 800 200 200        # should run without anyone dying
./philo 4 310 200 100        # a philosopher dies
./philo 5 800 200 200 7      # stops after everyone eats 7 times
```

Each state change is printed as `timestamp_in_ms philosopher_id action`:

```
0 1 has taken a fork
0 1 has taken a fork
0 1 is eating
200 1 is sleeping
400 1 is thinking
```

## How it works

- **One thread per philosopher.** Each runs a loop of taking forks → eating → sleeping → thinking.
- **Forks are mutexes.** Philosopher `i` uses fork `i` on the left and fork `(i + 1) % n` on the right.
- **Deadlock prevention.** Odd-numbered philosophers pick up the left fork first, even-numbered
  ones the right fork first. This breaks the circular wait that would otherwise freeze the table.
- **A monitor thread** checks every millisecond whether any philosopher has exceeded
  `time_to_die` since their last meal, or whether everyone has eaten enough, and ends the simulation.
- **No data races.** Shared state is protected by its own mutex:
  - `meal_lock` for each philosopher's last meal time and meal count
  - `is_ended_lock` for the end-of-simulation flag
  - `print_lock` so log lines never interleave
- **Single philosopher case.** With only one fork on the table, the philosopher takes it and
  waits until they die, as expected.
- **Responsive sleeping.** Waiting is done in small steps that check whether the simulation has
  ended, so threads stop promptly.

The Makefile builds with `-fsanitize=thread` (ThreadSanitizer) to catch data races during development.

## Project structure

```
philo.h            # data structures and prototypes
main.c             # argument checks and program flow
arg_utils.c        # input validation
init.c             # setup of data, mutexes and threads
start_routines.c   # philosopher loop and monitor thread
philo_routines.c   # taking forks, eating, sleeping, thinking
utils.c            # time and printing helpers
end.c              # ending the simulation and cleanup
```

## Author

**staylan**, 42 İstanbul
