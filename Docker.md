## `python:2.7-alpine`-based Docker image

Targeted towards production deployments.

### Usage:

1. Make changes of your wish to config and user scripts. 
 - Or don't do any changes at all, the server runs from fresh build just fine
 - Rather than changing ports in config file, tweak ports on Docker level
2. Bake it into image: `docker build -t spades-server .` 
3. Run an instance with your config: `docker run -dP -v ~+/configs:/configs --name spades-server-1 spades-server`
  - replace `~+/configs` with the directory of your configuration files
4. Find the mapped ports of the instance: `docker port spades-server-1`
5. Connect to `aos://127.0.0.1:PORT` and enjoy
6. When you are done, `docker kill spades-server-1 && docker rm spades-server-1`

### Notes:
- A development friendly version docker image is planned to be added
- An Official docker image is planned to be added too.