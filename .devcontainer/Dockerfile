FROM mcr.microsoft.com/devcontainers/python:3.12


# Install xxd
RUN apt-get update && apt-get install -y xxd && apt-get clean && rm -rf /var/lib/apt/lists/*

# Install Jupyter for notebook support
RUN pip install --no-cache-dir --upgrade pip && \
    pip install --no-cache-dir jupyter ipykernel



# The default command will be overridden by the devcontainer
CMD ["sleep", "infinity"]