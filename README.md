# pNet LAN

A pNet app that gives each user a private set of IP addresses for their devices and their contacts' devices. The server keeps that list on the primary server-grade node. The client forwards packets through pNet and rewrites the addresses from the local list.

The product description is [description.md](description.md). The build steps are [build-plan.md](build-plan.md).

## Branch

`develop` is the branch for this repo. Make changes on `develop` and commit them there. Do not open pull requests.

## Run

`cargo run --bin pnet-lan-client` and `cargo run --bin pnet-lan-server`.
`PNET_ADDR` defaults to `127.0.0.1:7777`.

The client push port defaults to `8792`. The server push port defaults to
`8793`. `PNET_LAN_PUSH_PORT` overrides either one. Each process keeps its own
token: `~/.pnet/pnet-lan-client/token` and `~/.pnet/pnet-lan-server/token`.
`PNET_LAN_TOKEN_FILE` overrides that path. Both use protocol
`application/pnet-lan`.

The client prints `client` and opens a TUN interface named `pnetlan`. It claims
only the address assigned to this device. The other addresses in the list are
host routes through that interface. An empty assignment leaves the interface
with nothing to claim. The server prints `record` when this node is the
rank-1 server-grade node, and `standby` on every other node. A standby does
not open a store.

The record role serves `http://127.0.0.1:8794/`. `PNET_LAN_HTTP_PORT` overrides
that port. It registers that page on the local portal as `/apps/lan/`, titled
`LAN`. `PNET_PORTAL` defaults to `http://127.0.0.1:8777`. The page lists
this user's devices, then each contact's devices.
Saving an address or clearing one writes the list, bumps `updated_at`, and
the push sends that list. A value that is not an IP address is left unsaved.

The record role creates or reopens `~/.pnet/pnet-lan/list`. `PNET_LAN_DIR`
overrides that directory. Each row is a device and an optional IPv4 or IPv6 address.
The file stores one `updated_at` for the whole list, and a `received_at` for
each of this user's devices that has the client installed. The client does
not open the file.

The client sends `FETCH` to `pnet-lan-server` on the rank-1 server-grade
node, and repeats that request about once a second until a list arrives.
The directory from process start is not enough: the server may be missing
then, and a device that joins later is absent from it. Each wake rereads
the local directory, and a push is confirmed with the server in that
current directory. The server answers a fetch with the list and sets
`received_at`. A contact's client gets no answer. A retry does not move
`received_at` backward.

A TCP or UDP packet sent to an address in the list is stripped of its
addresses and sent through pNet to the device that address names. The
receiving client writes its own addresses: the source is the address it
assigned to the sender, and the destination is the address it assigned to
itself. If this list has no address for the other device, the packet is
dropped. Other protocols are not forwarded.

Saving on the page changes the list. When the list changes, the server pushes it to each of this user's devices
that has the client installed. It sends that push again every second until
the client confirms the same `updated_at`. Confirmation sets `received_at`
and does not move it backward. A client that is not in the directory is left
for the fetch. A contact is not pushed to.
