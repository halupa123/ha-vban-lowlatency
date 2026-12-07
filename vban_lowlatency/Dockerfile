FROM alpine:3.19
RUN apk add --no-cache git autoconf automake build-base pulseaudio-dev alsa-lib-dev \
    && git clone https://github.com/quiniouben/vban.git /tmp/vban \
    && cd /tmp/vban && ./autogen.sh && ./configure --disable-jack && make && make install \
    && rm -rf /tmp/vban \
    && apk del git autoconf automake build-base
CMD ["vban_receptor", "-i", "192.168.0.43", "-p", "6982", "-s", "WindowsPC", "-b", "pulseaudio", "-q", "1"]
