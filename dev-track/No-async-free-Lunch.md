
> Is there any async IO low-hanging fruit we can pick?

So we're experimenting with Python async IO—see PR [#610][pr610].
That's great but how much work would it be to convert QuantumLeap
to use async IO *efficiently*? Is there any low-hanging fruit we
can pick?

From the PR [comments][pr610.first-steps]:

> it would be ideal to go async with all external calls,
> this would be just a first step


Yea, that's definitely an avenue we can explore but we've got to think
about this at the architecture level since to reap the benefits we'll
have to move away from the current thread-per-request architecture to
an event-loop one, which is quite a bit of work. In fact, just sprinkling
our code with await/async keywords won't help much I think. Here's
what I mean.

From an abstract standpoint, the approach in PR [#610][pr610] is equivalent
to that in the script below.

```python
import asyncio
import time


async def expensive_io_task(x: int) -> int:
    await asyncio.sleep(1)
    return x * 2


def for_all(xs: [int]) -> [int]:
    return [asyncio.run(expensive_io_task(x)) for x in xs]


def main():
    return for_all([1, 2, 3, 4, 5])


if __name__ == '__main__':
    start_time = time.time_ns()

    result = main()

    end_time = time.time_ns()
    diff_in_seconds = (end_time - start_time) / 1e9

    print(f"result: {result}")
    print(f"took: {diff_in_seconds} seconds")
```

On my machine, it runs in `5.026106` seconds on average. Uh? Yep, even
if I made the IO task asynchronous, the execution is still sequential.
But there's more. We pay an extra cost for setting up the event loop
every time we execute the task—the `asyncio.run` call. To see that,
replace the `expensive_io_task` and `for_all` functions in the script
with their synchronous counterpart below.

```python
def expensive_io_task(x: int) -> int:
    time.sleep(1)
    return x * 2


def for_all(xs: [int]) -> [int]:
    return [expensive_io_task(x) for x in xs]
```

Now the script runs in `5.012012` on average. Yes, it's actually faster.
And if you take out the `5` second sleep time you realise we're paying
double the price with the async version—I think the reason is that we
should call `asyncio.run` once per-thread, but I should dig deeper to
find out if that's actually the case.

Surely there's a relatively easy fix in this case, since the result
of each task is *independent* of the others. So we can build a list
of tasks, execute them concurrently and then replace each task in the
list with its result—similar to map-reduce, but without the reduce
bit. With the mods below, the script runs in `1.003046` seconds on
average.

```python
async def expensive_io_task(x: int) -> int:
    await asyncio.sleep(1)
    return x * 2


async def for_all(xs: [int]) -> [int]:
    tasks = [expensive_io_task(x) for x in xs]
    return await asyncio.gather(*tasks)


def main():
    return asyncio.run(for_all([1, 2, 3, 4, 5]))
```

But notice the paradigm shift: async stuff bubbled up all the way to
`main` and we're thinking in terms of sets of tasks rather than single
items. And this was the easy case to tackle. Most of QuantumLeap is
written in terms of a sequence of tasks that *depend* on each other:

    r1 = t1(r0)
    r2 = t2(r1)
    ...

and we also have some shared global state to look out for if we go
async. For example, in the script, like in the PR, over and above
running tasks concurrently, we should also try minimising IO as much
as possible, e.g. by caching task executions, stuff like

```python
for_all([1, 2, 3, 4, 5, 1, 2, 3])
```

would be wasteful since 3 out of the 8 IO task executions could actually
be avoided. But now you've got to think about how to share cached state
*safely* among concurrent tasks...

On a side note, to make our geo-coding more efficient, we could also
schedule a task to run on the work queue that would process batches
of entities and do bulk inserts to add missing geo-coding data. But
that's a paradigm-shift too and would take quite a bit of work to
implement. Another downside is that optimised geo-coding wouldn't
be available to folks who deploy QuantumLeap without the work queue.




[pr610]: https://github.com/orchestracities/ngsi-timeseries-api/pull/610
[pr610.first-steps]: https://github.com/orchestracities/ngsi-timeseries-api/pull/610/files#r781024506
