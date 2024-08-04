# Frequently Asked Questions (FAQ)

## General Questions

### Q: What is Taskmaster?
A: Taskmaster is a process supervisor and manager designed for UNIX-like operating systems. It allows you to manage and control multiple processes efficiently.

### Q: What operating systems does Taskmaster support?
A: Taskmaster is designed to work on UNIX-like operating systems, including Linux and macOS.

## Installation and Setup

### Q: What are the prerequisites for installing Taskmaster?
A: You need Python 3.11.7 or higher and pip (Python package installer) installed on your system.

### Q: How do I install Taskmaster?
A: Please refer to our [Installation Guide](./Installation-Guide) for detailed instructions.

## Configuration

### Q: How do I configure Taskmaster?
A: Taskmaster uses YAML files for configuration. Check our [Configuration Guide](./Configuration) for detailed information on how to set up your configuration file.

### Q: Can I change the configuration while Taskmaster is running?
A: Yes, Taskmaster supports hot reloading of configuration. Use the `reload` command in the Taskmaster shell after modifying your configuration file.

## Usage

### Q: How do I start a program with Taskmaster?
A: In the Taskmaster shell, use the command `start <program_name>`. To start all programs, use `start all`.

### Q: How can I check the status of my programs?
A: Use the `status` command in the Taskmaster shell. For a specific program, use `status <program_name>`.

### Q: What do I do if a program keeps crashing?
A: Check your program's logs for error messages. You might need to adjust your program's configuration, particularly the `autorestart` and `startretries` settings.

## Troubleshooting

### Q: Taskmaster isn't starting my program. What should I check?
A: Verify that your configuration file is correct and that the `cmd` path is accurate. Also, ensure that the `autostart` option is set to `true` if you want the program to start automatically.

### Q: How can I see Taskmaster's logs?
A: Taskmaster logs are typically stored in `taskmaster.log`. You can view them using the command `tail -f taskmaster.log`.

### Q: What should I do if I encounter a "Permission denied" error?
A: Check that you have the necessary permissions to run the commands specified in your configuration. You might need to adjust file permissions or run Taskmaster with elevated privileges.

## Development and Contribution

### Q: How can I contribute to Taskmaster?
A: We welcome contributions! Please check our [Developer Guide](./Developer-Guide) for information on how to get started with contributing to Taskmaster.

### Q: Where can I report bugs or request features?
A: You can report bugs or request features by opening an issue on our GitHub repository.

If you have a question that's not answered here, feel free to open an issue on our GitHub repository or contribute to expanding this FAQ.