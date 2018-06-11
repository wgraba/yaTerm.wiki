## Testing
### Virtual COM Ports
Virtual COM ports can be added at will in Linux using socat -
~~~bash
socat -d -d pty,raw,echo=0 pty,raw,echo=0
~~~