
Running Docker image using a command (the example mounts the current folder in the Docker image /tmp):
```
docker run --rm -v ${PWD}:/tmp minizinc/minizinc minizinc /tmp/gfd-schedule2.mzn -d /tmp/n55f2d50m30k3_10124.dzn --solver chuffed -p 2 --output-mode json --time-limit 6000
```