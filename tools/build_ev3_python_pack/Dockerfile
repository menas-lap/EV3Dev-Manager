ARG BASE_IMAGE=arm32v5/debian:stretch
FROM --platform=linux/arm/v5 ${BASE_IMAGE}

ENV DEBIAN_FRONTEND=noninteractive
ARG PYTHON_VERSION=3.9.19

# Point EOL Debian 9 Stretch to archive.debian.org & bypass expired release timestamps
RUN printf "deb [check-valid-until=no] http://archive.debian.org/debian/ stretch main\n\
deb [check-valid-until=no] http://archive.debian.org/debian-security/ stretch/updates main\n" > /etc/apt/sources.list && \
printf 'Accuire:Check-Valid-Until "false";\nAPT::Get::AllowUnauthenticated "true";\n' > /etc/apt/apt.conf.d/99archive && \
dpkg --print-architecture | grep -qx "armel" && \
apt-get update && \
apt-get install -y --no-install-recommends --allow-unauthenticated \
build-essential ca-certificates wget pkg-config \
zlib1g-dev libssl-dev libffi-dev libsqlite3-dev \
libbz2-dev libreadline-dev liblzma-dev uuid-dev \
libncursesw5-dev libgdbm-dev linux-libc-dev \
libjpeg62-turbo-dev && \
rm -rf /var/lib/apt/lists/*

# Build standalone Python 3.9.19 into /opt/ev3-python
WORKDIR /tmp/pybuild
RUN wget -q "https://www.python.org/ftp/python/${PYTHON_VERSION}/Python-${PYTHON_VERSION}.tgz" && \
tar -xzf "Python-${PYTHON_VERSION}.tgz" && \
cd "Python-${PYTHON_VERSION}" && \
./configure \
--prefix=/opt/ev3-python \
--with-ensurepip=install \
--disable-test-modules && \
make -j"$(nproc)" && \
make altinstall && \
rm -rf /tmp/pybuild

# Symlink python3 / pip3 inside /opt/ev3-python/bin
RUN ln -sf /opt/ev3-python/bin/python3.9 /opt/ev3-python/bin/python3 && \
ln -sf /opt/ev3-python/bin/pip3.9 /opt/ev3-python/bin/pip3 && \
/opt/ev3-python/bin/python3.9 -m pip install --no-cache-dir --upgrade "pip<24.3" "setuptools<70" wheel && \
/opt/ev3-python/bin/python3.9 -m pip install --no-cache-dir \
python-ev3dev2 \
evdev \
smbus2 \
pyserial \
"Pillow<10" \
python-ev3dev

# Smoke text C extension + EV3 libs directly under QEMU armel before packaging
RUN /opt/ev3-python/bin/python3.9 -c \
"import sys, ssl, sqlite3, ctypes, zlib, ev3dev2, evdev, evdev.ecodes, smbus2, serial, ev3dev.ev3; \
print('EV3 Runtime OK:', sys.version.split()[0], 'BTN_SOUTH=', evdev.ecodes.BTN_SOUTH)"

# Slim the runtime tarball (keeps PyInstaller EXE & SFTP upload fast)
RUN rm -rf /opt/ev3-python/lib/python3.9/test \
/opt/ev3-python/lib/python3.9/idlelib \
/opt/ev3-python/lib/python3.9/tkinter \
/opt/ev3-python/lib/python3.9/turtledemo \
/opt/ev3-python/lib/python3.9/ensurepip \
/opt/ev3-python/share && \
find /opt/ev3-python -name "*.a" -delete && \
find /opt/ev3-python -name "*.so*" -exec strip --strip-unneeded {} + 2>/dev/null || true

RUN mkdir -p /out && \
tar -czf /out/ev3_python39_armel.tar.gz -C /opt ev3-python && \
ls -lh /out/ev3_python39_armel.tar.gz
