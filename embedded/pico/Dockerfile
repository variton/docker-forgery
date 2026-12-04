FROM ubuntu:24.04

ENV INAME="cxx-pico"

USER root
WORKDIR /root

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        build-essential \
        ca-certificates \
        cmake \
        curl \
        gcc-arm-none-eabi \
        gdb-multiarch \
        usbutils \
        git \
        libftdi1-2 \
        libhidapi-hidraw0 \
        libnewlib-arm-none-eabi \
        libstdc++-arm-none-eabi-newlib \
        libtool \
        libusb-1.0-0-dev \
        ninja-build \
        pkg-config \
        python3 \
        vim \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /opt
RUN git clone --recurse-submodules https://github.com/raspberrypi/openocd.git

RUN git clone --recurse-submodules --jobs 5 https://github.com/raspberrypi/pico-sdk.git \
    && git clone --recurse-submodules https://github.com/raspberrypi/pico-extras.git \
    && git clone --recurse-submodules https://github.com/raspberrypi/pico-playground.git

ENV PICO_SDK_PATH=/opt/pico-sdk \
    PICO_EXTRAS_PATH=/opt/pico-extras \
    PICO_PLAYGROUND_PATH=/opt/pico-playground

COPY bashrc /root/.bashrc
COPY bash_aliases /root/.bash_aliases
COPY bash_env /root/.bash_env

WORKDIR /home/${INAME}
