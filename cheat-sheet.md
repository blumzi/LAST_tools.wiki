# What's the AstroPack version on all machines
```bash
last-asocs --cmd 'cd matlab/AstroPack; git status'
```

# What's the status of the pipelines on all machines
```bash
last-asocs --cmd 'systemctl status last-pipeline1; systemctl status last-pipeline2'
```