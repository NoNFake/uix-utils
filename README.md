```python

from utils.ulog import log, log_off, log_on

def main():
    log.info("Hello from uix-utils!")

    log_off()

    for i in range(1_000):
        log.info("Hello from uix-utils!")

    log_on()
    log.info("Hello from uix-utils!")

if __name__ == "__main__":
    main()


```
