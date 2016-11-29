# Running Jupyter notebook on snorlax

* Log into snorlax, forwarding one of your local ports to a port the server, e.g.:

```ssh -L 8897:localhost:8897 $USER@snorlax.ucsd.edu```

* Navigate to the directory where you would like to run Jupyter notebook and execute:

```jupyter notebook --port 8897```

* On your local web browser, go to: [http://localhost:8897](http://localhost:8897)

You should now be connected to your Jupyter notebook instance running on snorlax.
