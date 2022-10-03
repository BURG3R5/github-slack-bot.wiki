## Requirements

 - Python **3.10.2** or above: [Windows](https://www.python.org/downloads/windows/), [MacOS](https://www.python.org/downloads/macos/), [Linux](https://www.linuxcapable.com/how-to-install-python-3-10-on-ubuntu-20-04/)
 - Git

# Clone this repository
```bash
$ git clone https://github.com/mdgspace/github-slack-bot.git
$ cd github-slack-bot
```

# Create a virtual environment
```bash
$ python -m venv venv  # Or, if your system contains both Python 2 and 3, use `python3`.
```

# Activate your virtual environment

MacOS and Linux:
```bash
$ source venv/bin/activate
```

Windows:
```cmd
> venv\Scripts\activate
```

# Install dependencies
```bash
$ pip install -r requirements.txt  # Or, if your system contains both Python 2 and 3, use `pip3`.
```

# Enable git hooks
```bash
$ pip install pre-commit  # Or, if your system contains both Python 2 and 3, use `pip3`.
$ pre-commit install
```

# Expose your machine's port to the internet

[Download and configure ngrok](https://betterprogramming.pub/ngrok-make-your-localhost-accessible-to-anyone-333b99e44b07)

# Run the bot
```bash
$ python main.py
```