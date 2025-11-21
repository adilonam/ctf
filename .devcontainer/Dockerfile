FROM mcr.microsoft.com/devcontainers/python:3.12


# Install xxd, netcat-openbsd, nmap, ping, and vim
RUN apt-get update && apt-get install -y xxd netcat-openbsd nmap iputils-ping vim && apt-get clean && rm -rf /var/lib/apt/lists/*

# Install Jupyter for notebook support and pwntools for exploitation tasks
RUN pip install --no-cache-dir --upgrade pip && \
    pip install --no-cache-dir jupyter ipykernel pwntools



# The default command will be overridden by the devcontainer
CMD ["sleep", "infinity"]