## Computation time and timeouts

A single task of Rosetta computes in about 10 hours on 2.6GHz CPU (currently; they were shorter earlier). Timeout is set by server to about 3 days from task creation.

When server is notified about progress, it can extend the timeout on the fly.


## Partial results

An application can send partial results to server while it's running. I don't know it it's used in Rosetta, but I noticed that I was gaining reputation points in ClimatePrediction before the task was finished (it takes 2 weeks for a single task to finish).


## Checkpoints

BOINC applications are saving computation state, so they can resume if they are stopped for any reason. But so far I have no idea how to tell an application to resume from it. Probably it could be possible to take the checkpoint data from one provider and resume on another.


## `init_data.xml`

Content of this file matches `struct APP_INIT_DATA` from `lib/app_ipc.h`. BOINC
client puts all data it has into this file just in case an application could
need any of those. Fields like `user_name`, `authenticator` and `proxy_info` may
be used by apps, that are connecting with servers directly. If they are not
using network, it should be safe to remove them.


## Example data to compute

https://drive.google.com/file/d/1I2GTYUhHUIl1IaZRokFt7SaX5rcDTZea/view