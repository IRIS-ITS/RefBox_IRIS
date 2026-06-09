FROM ubuntu:22.04
ENV DEBIAN_FRONTEND=noninteractive

# Install dependencies including libxi6 for Java AWT
RUN apt-get update && apt-get install -y \
    wget \
    curl \
    git \
    libxext6 \
    libxrender1 \
    libxtst6 \
    libxxf86vm1 \
    mesa-utils \
    libxi6 \
    libfreetype6 \
    fonts-liberation \
    fontconfig \
    alsa-utils \
    libasound2 \
    && rm -rf /var/lib/apt/lists/*

# Configure ALSA to use a null output to prevent errors when no sound device is available
RUN echo 'pcm.!default { type null }\nctl.!default { type null }' > /etc/asound.conf

RUN useradd -m -s /bin/bash refbox
WORKDIR /home/refbox

RUN wget https://github.com/processing/processing/releases/download/processing-0270-3.5.4/processing-3.5.4-linux64.tgz -O processing.tgz && \
    tar -xzf processing.tgz && \
    rm processing.tgz && \
    mv processing-3.5.4 processing

ENV PATH="/home/refbox/processing:${PATH}"
COPY . /home/refbox/RefereeClient
RUN chown -R refbox:refbox /home/refbox

USER refbox
EXPOSE 28097 12345

CMD ["processing-java", "--sketch=/home/refbox/RefereeClient", "--output=/home/refbox/output", "--force", "--run"]
