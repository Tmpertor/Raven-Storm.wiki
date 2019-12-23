## Why does the POD attack return message too long?
Well, try reducing the pod size or in case you use the POD attack without sudo/root, try to run the script using: `sudo python2 rs.py`.

## Why does the POD attack does not work?
Try running it using sudo: `sudo python2 rs.py` or use a higher thread count(cpu warning).

## Why does Raven-Storm reply with could not connect to target?
Check if the port matches otherwise try using pod.

## Pod returns an error, why?
There are still bugs, because of the script itself or because of os differences.

In this case, feel free to open an issue or set the intervall and the auto stop to 0.

## Whats POD?
Pod is the isolated ICMP tool inside Raven-Storm.

## Something is missing(FAQ)?
Feel free to open an issue. ^^