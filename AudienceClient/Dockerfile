FROM ubuntu:14.04

ENV DEBIAN_FRONTEND=noninteractive

# Install the dependencies natively matched to this era
RUN apt-get update && apt-get install -y \
    build-essential \
    cmake \
    libqt4-dev \
    libvtk5-qt4-dev \
    libqjson-dev \
    libxerces-c-dev \
    xsdcxx \
    libxext6 \
    libxrender1 \
    libxtst6 \
    mesa-utils \
    && rm -rf /var/lib/apt/lists/*

# Create a non-root user
RUN useradd -m -s /bin/bash audience
WORKDIR /home/audience/AudienceClient

# Copy the source code in
COPY . .
RUN chown -R audience:audience /home/audience

USER audience

# Build the project 
RUN rm -rf build
RUN mkdir -p build && cd build && cmake .. && make

# Set the required environment variable
ENV LC_NUMERIC=C

# Set the working directory to where the executable was built
WORKDIR /home/audience/AudienceClient/bin

# Run it
CMD ["./audienceClient"]

