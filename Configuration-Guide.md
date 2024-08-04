# Configuration Guide

Taskmaster uses YAML files for configuration. This guide will help you understand and create your own configuration files.

## Basic Structure

A Taskmaster configuration file consists of a `programs` section, which contains definitions for each process you want to manage. Here's a basic example:

```yaml
programs:
  example_program:
    cmd: "python example.py"
    numprocs: 1
    umask: "022"
    workingdir: .
    autostart: true
    autorestart: unexpected
    exitcodes:
      - 0
    startretries: 3
    starttime: 1
    stopsignal: TERM
    stoptime: 10
    stdout: result/example.stdout
    stderr: result/example.stderr
    env:
      KEY: "value"
```

## Configuration Options

- `cmd`: The command to run
- `numprocs`: Number of processes to start
- `umask`: File mode creation mask
- `workingdir`: Working directory
- `autostart`: Whether to start this program at Taskmaster launch
- `autorestart`: When to restart the program (always, never, unexpected)
- `exitcodes`: Expected exit codes
- `startretries`: How many times to retry starting
- `starttime`: How long the program needs to stay running to be considered successfully started
- `stopsignal`: Which signal to use to stop the program
- `stoptime`: How long to wait before force killing the program
- `stdout`: Where to redirect standard output
- `stderr`: Where to redirect standard error
- `env`: Environment variables to set

## Example Configurations

Check the `resources/` directory in the repository for more example configurations.

## Validating Your Configuration

You can use the `config_parser.py` script to validate your configuration:

```bash
python src/config_parser.py your_config.yaml
```

If there are no errors, your configuration is valid.

## Next Steps

Once you've created your configuration file, you're ready to start using Taskmaster. Head over to the [Usage](./Usage) page to learn how to run and control your processes.