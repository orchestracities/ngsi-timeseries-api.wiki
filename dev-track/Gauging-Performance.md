
> Examples of collecting and analysing performance metrics.

What load can QuantumLeap handle? How many requests per second? What's
the framework (Gunicorn/Flask) overhead? And Python's? These and other
performance related questions about QuantumLeap you might have in mind
aren't easy questions to answer and answers may vary greatly depending
on your server environment (hardware/OS stack) as well as the Gunicorn
configuration you chose to run QuantumLeap with, not to mention how you
tuned the DB backend of your choice---Crate or Timescale. There are
quite a number of knobs you can turn to optimise performance and you'll
need quality measurements to understand what's the effect of turning
any one knob---e.g. changing a Gunicorn setting or even using another
WSGI app server!

We put together some simple, perhaps simplistic, examples to show how
you might go about gauging QuantumLeap's performance in your environment
by taking advantage of QuantumLeap's built-in telemetry features. The
basic idea is to start QuantumLeap with telemetry on to collect duration
and runtime metrics time series and then analyse these series in Pandas
to try finding an answer to your questions. (If you haven't done it yet,
you should read up about QuantumLeap telemetry before reading on.)


### The plan

We'll try answering some hairy questions:

1. How many requests per second can the framework QuantumLeap runs
   in (Gunicorn/Flask/Connexion) potentially handle in my set-up?
2. How much overhead does the framework add to the processing of a
   request?
3. What's the throughput of the `notify` endpoint? And what's the
   ratio of DB insert time to total processing time?

QuantumLeap telemetry comes in handy when trying to answer questions
like these because we need to know what's going on *inside* the box
(e.g. what amount of time each QuantumLeap component actually contributes
to the total processing time) whereas just reading the report of a
load testing tool like K6 might not tell you the whole story.

So we're going to:

* run QuantumLeap with the usual Gunicorn settings but with telemetry
  on;
* make Crate provide the DB backend;
* use a Redis cache to avoid unnecessary metadata lookups done when
  inserting NGSI entity data;
* hammer QuantumLeap with more HTTP requests it can possibly handle;
* collect the runtime metrics (GC, memory, user/kernel time, etc.)
  and duration time series files output by the telemetry component;
* load those files into Pandas and analyse the time series.


### Our set-up

To keep things simple, we'll run all the involved components locally.
The Docker Compose file in `src/tests/benchmark` defines the QuantumLeap,
Crate and Redis services we'll use. The shell scripts (one for each
test scenario) take care of building a QuantumLeap Docker image, starting
the Docker Compose services, bombarding QuantumLeap by running `curl`
in parallel, and finally stopping the Docker Compose services.
The `_monitoring` directory (mounted on the QuantumLeap container)
is where all the telemetry files wind up.

Surely it must've already occurred to you this kind of set up is far
from ideal for a performance benchmark and the numbers you're going
to get won't be representative of real-life scenarios where e.g. you
have a distributed pool of QuantumLeap services fronting a dedicated
Crate cluster. But it'll do for our purpose of showing how you could
use QuantumLeap telemetry to gauge performance in your own environment.

To be able to reproduce the examples below yourself, you'll first have
to run these commands:

```bash
$ cd /path/to/ngsi-timeseries-api
$ source setup_dev_env.sh
$ pipenv install --dev
$ cd src/tests/benchmark
```

### Establishing a baseline

To get our feet wet, we'll try answering question (1) and (2) to find
out what are the limits of the Web server framework (Gunicorn/Flask/Connexion)
in our environment. Obviously Gunicorn configuration plays a significant
role here, so, a bit more accurately, we should say we're trying to see
how the framework performs when Gunicorn is configured with QuantumLeap's
default settings of:

* a pre-forked server model with multi-threading (`gthread`);
* a worker pool of `n * 4 + 1` processes where `n` is the number of
  CPU cores;
* one thread per worker;
* error log level.

In fact, these are the settings you'll find in `gconfig_telemetry.py`,
the configuration file we start QuantumLeap with---have a look at the
Docker Compose file. This configuration also turns on telemetry and
uses it to time each HTTP request, building a time series of request
durations in correspondence of each combination of HTTP path and verb.
(Open up `gconfig_telemetry.py` to see how exactly.) One thing to keep
in mind is that each duration in a series tells you how long a Gunicorn
worker took to service a certain kind of request but it doesn't account
for the time it took the master process to dispatch the request to the
worker.

#### Instrumentation
To make sure in our tests we measure the framework's performance rather
than QuantumLeap's, we should hit an endpoint that's as close as possible
to a noop. What better endpoint than `version` then? It just returns
a little hard-coded JSON object. We'll also wrap the `version` function
with a timer decorator to collect a time series of execution times for
it:

```python
from server.telemetry.monitor import time_it

@time_it(label='version()')
def version():
    ...
```

#### Measurements collection
Now we're ready to drop the bomb. Run

```bash
$ ./baseline-load-test.sh
```

The script builds a QuantumLeap Docker image, starts the Docker Compose
services, spawns ten processes to do 10,000 HTTP `GET`s on the `version`
endpoint (in parallel, using `curl`), and then stops the Docker Compose
services. If you see a lot of these messages

    curl: (7) Couldn't connect to server

it's probably because of saturated TCP queues, so the OS drops connections
but `curl` will retry connecting and most likely in the end there will
be 10,000 HTTP requests hitting the `version` endpoint. Once the script
is done we can look at the telemetry data by loading it into Pandas.

#### Results analysis
We whipped together a simple Python script with a couple of convenience
functions that string together Pandas calls to help us explore the
data we collected. Load it into the Python interpreter

```bash
$ python -i analysis.py
```

If all went well, there should be a `db` variable in the global scope,
an instance of `TelemetryDB` (from `pandas_import`) making all the
duration and runtime telemetry data found in the monitoring directory
available through Pandas frames and series. Let's print a summary of
the two duration time series we collected

```python
>>> print_measurements_summaries(db.duration())
```

    Time series: /version [GET]
    count    10000.000000
    mean         0.027925
    std          0.036760
    min          0.000757
    25%          0.004504
    50%          0.012890
    75%          0.038030
    90%          0.075620
    95%          0.102104
    max          0.842010

    Time series: version()
    count    10000.000000
    mean         0.000387
    std          0.003504
    min          0.000008
    25%          0.000018
    50%          0.000021
    75%          0.000025
    90%          0.000090
    95%          0.000436
    max          0.101547

and check how requests were distributed among workers

```python
>>> get_version = db.duration().time_series('/version [GET]')
>>> print_series_summary(get_version, by_pid = True)
```

    Time series: /version [GET] | PID 8
    count    1159.000000
    ...
    Time series: /version [GET] | PID 10
    count    1092.000000
    ...
    Time series: /version [GET] | PID 12
    count    1091.000000
    ...
    Time series: /version [GET] | PID 14
    count    1075.000000
    ...
    Time series: /version [GET] | PID 16
    count    1097.000000
    ...
    Time series: /version [GET] | PID 18
    count    1079.000000
    ...
    Time series: /version [GET] | PID 20
    count    1094.000000
    ...
    Time series: /version [GET] | PID 22
    count    1166.000000
    ...
    Time series: /version [GET] | PID 24
    count    1147.000000
    ...

You can easily do a similar analysis for runtime series: Python GC,
RAM, etc. (Have a look at the code to see what's available.) For example,
here's how to summarise the memory usage series of each worker process

```python
>>> print_series_summary(db.max_rss(), by_pid = True)
```

Back to our quest for a performance baseline. From the above summaries
we can see we got hit exactly 10,000 times and the two means look like
fairly good representatives of their respective data sets. Then we can
say the `version` function returns almost instantly (as expected) and
Flask/Connexion overhead per call sits at around `0.03` seconds.
(Each duration in the `/version [GET]` series tells you how long a
Gunicorn worker took to service a request but it doesn't account for
the time it took the master process to dispatch the request to the
worker.)
How many requests per second can we handle?

```python
>>> get_version = db.duration().time_series('/version [GET]')
>>> rps = measurements_per_second(get_version)
>>> rps.describe()
```
    ...
    mean     104.166667
    ...
    min        4.000000
    25%      101.000000
    50%      105.500000
    75%      110.000000
    max      121.000000

```python
>>> rps.plot()
# displays a graph of requests per second over time
```

Even though the data was collected from within the server, we'd expect
the requests per seconds measured at the client to be pretty much the
same since we're on the same host and we're using a pretty efficient
client (`curl`). In fact, that is the case. Running again the same
test but this time wrapping the `curl` command line with `time` gives

```bash
$ time ( \
    (seq 1 10000 | xargs -n1 -P10  curl 'http://localhost:8668/version'); \
     wait)
```

    real    1m34.548s
    user    1m1.686s
    sys     0m57.094s

So the client observed about `10000 / (60 + 34.548) = 105.766` requests
per second, that's basically the same as the throughput reported by the
server. Plus, server-side work got distributed evenly and done pretty
much in the same amount of millis each time, so it's sort of a fair
assumption to think the same must've happened client-side too. If that
was the case, we could say on average the client saw each request complete
in about `0.09s`---`(60 + 34.548) * 1000` millis divided by 1,000 requests
done by each worker in parallel. Subtracting the `0.03s` Flask/Connexion
time, that'd put Gunicorn per-request processing at about `0.06s` which,
honestly, seems a bit off. In fact, that figure also includes the client's
own I/O time (both network and printing to `stdout`) and context switches
which, judging by the system time output by the `time` command, probably
account for most of those `0.06s`---look at the output of `time` again,
kernel time dwarfs user time! We expect the server to have been busy
doing network I/O in the kernel most of the time too and in fact

```python
>>> ratio, r_series = sum_by_second_ratio(db.user_time(), db.system_time())
>>> ratio  # total user time / kernel time
1.7637141131379321
```

and plotting the ratio series confirms it

```python
>>> r_series.plot()
```

(Quit the Python interpreter before moving on.)


### The notify endpoint

So we sketched out how you might go about answering questions (1) and
(2). Let's move on to question (3): What's the throughput of the `notify`
endpoint and what's the ratio of DB insert time to total processing time?

#### Instrumentation
We'll need to collect durations for the `notify` endpoint as well as
the insert call in the SQL translator. The telemetry config we have
already collects duration time series for HTTP endpoints but we'll also
plonk in a couple of timers to collect durations of the insert call
in the SQL translator and the Reporter's `notify` method. Here's how:

```python
    # in the Reporter
    @time_it(label='notify()')
    def notify():
        ...

    # in the SQL translator's _insert_entities_of_type method
    with time_it(label='db.insert'):
        self.cursor.executemany(stmt, rows)
```

#### Measurements collection
We're going to use the same 10,000 request bomb from earlier, except
this time `curl` will `POST` an NGSI entity to the `notify` endpoint.
Run

```bash
$ ./notify-load-test.sh
```

And just like earlier on, we fire the Python interpreter to make sense
of the telemetry data.

```bash
$ python -i analysis.py
```

#### Results analysis
Bird's eye view of the three duration series we collected:

```python
>>> print_measurements_summaries(db.duration())
```

    Time series: /v2/notify [POST]
    count    10000.000000
    mean         0.118935
    std          0.174650
    min          0.013054
    25%          0.067694
    50%          0.100048
    75%          0.145115
    90%          0.200060
    95%          0.240358
    max          6.817554

    Time series: notify()
    count    10000.000000
    mean         0.093176
    std          0.170327
    min          0.009254
    25%          0.051096
    50%          0.076933
    75%          0.112326
    90%          0.155231
    95%          0.190639
    max          6.763084

    Time series: db.insert
    count    9769.000000
    mean        0.059658
    std         0.044710
    min         0.006957
    25%         0.032120
    50%         0.048206
    75%         0.073729
    90%         0.107617
    95%         0.138581
    max         0.725619

Puzzling numbers. We did get hit 10,000 times but only managed to insert
9,769 entities out of the 10,000 the `notify` method got---we lost about
`2%` of the incoming data! Insert times were pretty uniform across the
board whereas the `notify` durations experienced some huge spikes.

We won't try to understand what went wrong, why we lost data and had
those spikes. Let's leave that for another day. But we should select
a more uniform subset of the data to get more accurate answers to our
questions since some requests took longer than six seconds which could
skew our computations.

```python
>>> notify_post = db.duration().time_series('/v2/notify [POST]').data()
>>> notify_fn = db.duration().time_series('notify()').data()
>>> db_insert = db.duration().time_series('db.insert').data()
```

Plotting the data to visualise those spikes

```python
>>> notify_post.plot()
>>> notify_fn.plot()
```

shows there was actually only one spike in each series which, in both
cases, happened at about ten seconds into the session. Even if we cut
off the first ten seconds of each series, we still have loads of data
left for analysis, so cut off is what we'll do.

```python
>>> cutoff_ix = notify_post.idxmax()  # min index attaining series max
>>> notify_post = notify_post[notify_post.index > cutoff_ix]
>>> notify_fn = notify_fn[notify_fn.index > cutoff_ix]
>>> db_insert = db_insert[db_insert.index > cutoff_ix]
```

How many requests per second?

```python
>>> notify_post.resample('1S').count().describe()
```

    ...
    mean      43.004405
    ...
    min        6.000000
    25%       39.000000
    50%       46.000000
    75%       49.000000
    max       63.000000

Comparing these numbers with the baseline requests per second figures
from earlier, we can say we're using our server stack at about 40% of
its capacity, hence the framework can't possibly be a limiting factor.
Even if e.g. Gunicorn was twice as fast at handling requests, `notify`
throughput wouldn't be much higher than it is now. Also, per-request
overhead of Flask/Connexion is in the region of `0.03s`---same as the
baseline, which is good news:

```python
>>> notify_post.describe()
```

    count    9762.000000
    mean        0.114346
    std         0.067534
    min         0.013054
    25%         0.067696
    50%         0.099788
    75%         0.144405
    max         0.850718

```python
>>> notify_fn.describe()
```

    count    9762.000000
    mean        0.088850
    std         0.055882
    min         0.009254
    25%         0.051100
    50%         0.076821
    75%         0.111834

Another thing we wanted to know is the ratio of DB insert time to total
QuantumLeap processing time---the amount of time the `notify` function
took to complete vs the time it took to do the DB insert. We know some
entities got sucked into the sink of no return, so to be sure to compare
apples with apples, no insert loss should've happened in the data subset
we chose. Is that so?

```python
>>> notify_fn.size, db_insert.size
(9762, 9762)
```

Cool, we're in business. Let's compute the ratio series

```python
>>> notify_fn_sum_by_sec = notify_fn.resample('1S').sum()
>>> db_insert_sum_by_sec = db_insert.resample('1S').sum()
>>> r_series = db_insert_sum_by_sec / notify_fn_sum_by_sec  # r[k] = d[k]/n[k]
>>> r_series.describe()
```

    count    227.000000
    mean       0.668571
    std        0.093333
    min        0.454625
    25%        0.599853
    50%        0.659419
    75%        0.715695
    max        0.943658

It looks like the mean is a fairly good representative of this ratio
over time. Good, then the insert should account for about 66% of the
time of each `notify` call. What the heck did QuantumLeap do in the
remaining 34% of the time?! Johnny Perf Sleuth has his work cut out...

Anyway, with at least 66% of the time spent doing *blocking* I/O, it
looks like the `notify` endpoint is in a desperate need of an async
I/O face-lift. The ratio of user time to kernel time should just confirm
that:

```python
>>> _, r_series = sum_by_second_ratio(db.user_time(), db.system_time())
>>> r_series.describe()
```

    count    249.000000
    mean       2.338103
    std        0.396751
    min        0.349920
    25%        2.433057
    50%        2.445100
    75%        2.458537
    max        2.474000

Yoh! Kernel time is more than double user time, up steeply from the
1.7 ratio in the baseline measurements.


### Sum-up

Well, it's been one helluva ride. We saw how to use QuantumLeap telemetry
and Pandas to get an idea of how many requests per second the Web server
can potentially handle, come up with an estimate for framework overhead,
see how many entities per second we can shovel down the `notify` endpoint
and in what proportion its performance depends on the insert call. Here's
what we've found out:

* **Baseline throughput**. About 105 `version` requests per second.
* **Framework overhead**. Tends to stay constant across endpoints and
  below 30 millis. Also, Gunicorn does a pretty good job at splitting
  up the workload evenly among workers to maximise parallel processing
  of HTTP requests.
* **Notification throughput**. About 43 `notify` requests per second.
  That's about 40% of the server capacity measured in the baseline,
  so again the server stack wasn't a limiting factor.
* **Notification workload distribution inside QuantumLeap**. The DB
  insert takes up only 66% of the `notify` function execution time,
  something else is eating up the rest.
* **Data loss**. Under *extremely* high load, the `notify` endpoint
  fails to insert about 2% of the incoming NGSI entities into Crate.
* **Optimisation potential**. As expected, the `notify` endpoint is
  I/O bound, but notice all the I/O calls are blocking and kernel
  time is 2.4 times greater than user time. Making QuantumLeap do
  async I/O could definitely boost performance.

Keep in mind throughput figures can vary hugely depending on your test
set-up. For example, I could get double the requests per second simply
by running QuantumLeap outside of Docker. But I've got a sneaking suspicion
that, regardless of test environment, the Gunicorn/Flask/Connexion stack
isn't a bottleneck for the `notify` endpoint, at least not at this stage.

