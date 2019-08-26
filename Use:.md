<!--# Welcome to the Raven-Storm wiki!

### Raven-Storm is an really easy dos tool.

First you have to run Raven-Storm(Instruction: https://github.com/Taguar258/Raven-Storm/blob/master/README.md),
After that you have to set a target:
> set web (Press enter)
>>for setting URL as target.
> set ip (Press enter)
>>for setting IP as target.

After you have chosen an target,
you have to set the port:
> set port (Press enter)
>>for change port.

After you have chosen an port,
you have to chose how many attacks do you want to run at once:
> set threads
>>for chose how many attacks do you want to run at once.

After you have chosen how many attacks do you want to run at once,
you can use an delay between sent:
> set sleep
Or you can chose an message:
> set message
Or you can repeat message:
> set r
Or you can disable/enable output:
> outtxt
There is also an hadcore mode:
> set mode h

To run type:
> run
if you want to stop type
> CRTL + z

For help type:
> help

If you want to scann port,
of IP:
> get port i
of website:
> get port w

To quit type exit!-->
```
    Main Commands:
        help        = This help message
        set port    = Set the port
        set threads = Set the number of threads
        set ip      = Set the ip
        set listip  = Set multiple targets.
        set web     = Set ip of website.
        set listweb = Set multiple web targets.
        set sleep   = Set waiting time between sends.                              outtxt      = Output text enable/disable
        run         = To run                                                       update      = Update script
        quit        = Quit ; Exit

    Set Send-text:
        set message = Set message (set message)(=Default hello its me)
        set mode h  = Set mode to Hadcore to exit mode,change message.
        set r       = Repeat text.
        set mb = Send choosen amount of mb to server.

    Port Scan:
        get port i  = Get port of ip (get port i)
        get port w  = Get port of web (get port w).

    Stress Testing:
        stress     = stress-testing mode
        st wait    = Time between stress tests.

    Automation:
        auto start = Time after Attack should start.
        auto step = Time between next thread to activate.
        auto stop = Time after attack should stop.
    DDos - Server(Alpha):
      server start   = Start a server for clients, to make your attack stronger.
      client connect = Connect your client, to the host server.
      server ip      = Set ip of device hosting redis.
      server port    = Set port of device hosting redis. (Should be already set.)
      server rec     = Reconnect/Connect to all clients.
      First start redis, then create host server.
      The server needs first to send as much commands as clients.

    Use it faster:
        python2 dos.pyc {ip} {port} {threads}


    To stop running attack >>> [Crtl + z]
```