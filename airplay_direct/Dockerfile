FROM alpine:3.19
RUN apk add --no-cache shairport-sync avahi dbus
CMD ["sh", "-c", "mkdir -p /run/dbus && rm -f /run/dbus/pid /run/avahi-daemon/pid && dbus-daemon --system --fork && avahi-daemon --daemonize --no-chroot && exec shairport-sync -v -m avahi -a 'Glosniki Kuba' -o pa"]
