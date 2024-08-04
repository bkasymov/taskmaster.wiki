# Installation Guide

This guide will walk you through the process of installing Taskmaster on your system.

## Prerequisites

- Python 3.11.7 or higher
- pip (Python package installer)

## Installation Steps

1. **Install pipenv**

   First, you need to install pipenv. Run the following command:

   ```bash
   pip install pipenv
   ```

2. **Clone the Repository**

   Clone the Taskmaster repository to your local machine:

   ```bash
   git clone https://github.com/your-username/taskmaster.git
   cd taskmaster
   ```

3. **Set Up the Virtual Environment**

   Create a virtual environment and install the dependencies:

   ```bash
   pipenv install
   ```

4. **Activate the Virtual Environment**

   ```bash
   pipenv shell
   ```

5. **Verify the Installation**

   Run Taskmaster with the sample configuration to verify the installation:

   ```bash
   python src/taskmaster.py config.yaml
   ```

   If you see the Taskmaster prompt, the installation was successful!

## Next Steps

Now that you have Taskmaster installed, head over to the [Configuration](./Configuration) page to learn how to set up your processes.