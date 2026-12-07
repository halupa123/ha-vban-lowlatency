FROM alpine:3.19
RUN apk add --no-cache shairport-sync avahi avahi-tools dbus \
    && printf "[server]\nuse-ipv4=yes\nuse-ipv6=no\nenable-dbus=yes\nratelimit-interval-usec=1000000\nratelimit-burst=1000\n[publish]\ndisable-publishing=no\ndisable-user-service-publishing=no\npublish-addresses=yes\npublish-hinfo=no\npublish-workstation=no\n" > /etc/avahi/avahi-daemon.conf
CMD ["sh", "-c", "mkdir -p /run/dbus /run/avahi-daemon && rm -f /run/dbus/pid /run/avahi-daemon/pid && dbus-daemon --system --fork && avahi-daemon --daemonize --no-chroot && sleep 2 && avahi-browse -rt _raop._tcp & exec shairport-sync -v -m avahi -a 'Glosniki Kuba' -o pa"]
