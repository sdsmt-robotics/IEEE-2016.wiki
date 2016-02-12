## Running scripts on a button press:

Here's how you use `run.py`:

```
sudo chmod +x run.py
sudo chmod +x test.py
sudo ./run.py ./test.py arg1 arg2 arg3
```

where `arg1`... `argn` are arguments passed to `test.py`. `run.py` captures any output `test.py` passed to the console and creates a log file containing any output and date/time information in `logs/`.

`run.py` must be ran as root to do pin IO. As a consequence, all the log files are owned by the root user. The script will exit once it has finished running.

### To run a script on startup as root:

Edit `/etc/rc.local` to run your script. Look up if anything special must be done to make it work with libraries.

### Example `run.py` log:

```
==========================================================
Process: ./test_logging.py
Began: Sun Feb  7 03:18:30 2016
Took: 0.0507478713989 seconds to complete.
==========================================================
Process output:
test1
test2
test3
==========================================================
```
