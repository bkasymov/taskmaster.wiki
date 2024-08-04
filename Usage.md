# Usage Guide

This guide will walk you through the basic operations of Taskmaster.

## Starting Taskmaster

To start Taskmaster with a configuration file:

```bash
python src/taskmaster.py path/to/your/config.yaml
```

## Taskmaster Shell Commands

Once Taskmaster is running, you can use the following commands in the Taskmaster shell:

### Viewing Status

To view the status of all processes:

```
status
```

To view the status of a specific program:

```
status <program_name>
```

### Starting Programs

To start all programs:

```
start all
```

To start a specific program:

```
start <program_name>
```

### Stopping Programs

To stop all programs:

```
stop all
```

To stop a specific program:

```
stop <program_name>
```

### Restarting Programs

To restart all programs:

```
restart all
```

To restart a specific program:

```
restart <program_name>
```

### Reloading Configuration

To reload the configuration file:

```
reload
```

### Exiting Taskmaster

To exit Taskmaster:

```
quit
```

or

```
exit
```

## Monitoring Logs

Taskmaster logs are typically stored in `taskmaster.log`. You can view them using:

```bash
tail -f taskmaster.log
```

## Using Hot Reload

Taskmaster supports hot reloading of configuration. To use this feature:

1. Modify your configuration file.
2. In the Taskmaster shell, use the `reload` command.
3. Taskmaster will apply the new configuration without restarting.

## Next Steps

For more detailed information on configuration options, check out the [Configuration Guide](./Configuration). If you encounter any issues, refer to our [Troubleshooting](./Troubleshooting) page.