The processes that compute matches for a query operate on two different query states, **new** or **revised**. When a query is submitted for revision or a new query is created in the [web client](https://github.com/fetorres/video-query-client-web) project, the state of that query is stored in a [datsabase](https://github.com/fetorres/video-query-api/wiki/Database). In order to submit those queries to the processes that [compute matches](https://github.com/fetorres/video-query-algorithms/blob/master/src/models/compute_matches.py), the broker executes the following logic on a long polling timer.

1) Initiates a logical loop ever n-seconds.
2) Polls the API to get the latest query in a **new** or **revised** state.
3) Hands the associated data to the `compute_matches.new_matches` and `compute_matches.revised_matches` functions.

The broker can be executed in Python 2 or 3 and requires the [API](https://github.com/fetorres/video-query-api) to be running.

```bash
python src\broker\broker.py
```