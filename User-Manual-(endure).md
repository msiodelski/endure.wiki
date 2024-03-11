**endure** is a DHCP diagnostics utility running side-by-side with your DHCP server or relay, gathering various metrics and chasing issues. This page contains helpful information about the program installation and usage. Thank you for choosing this software.


## System and Software Requirements

Endure has been tested on Ubuntu 22 and macOS Sonoma 14.1.1. It requires [libpcap](https://www.tcpdump.org) library.

To compile the program on Ubuntu 22, first install `libpcap-dev`:

```
$ apt install libpcap-dev
```

## Building with Cargo

Endure is written in [Rust](https://www.rust-lang.org) and can be compiled using the [cargo](https://doc.rust-lang.org/cargo/) utility. The minimal required `rustc` version is 1.74.

```
$ cd endure
$ cargo build --release
```

The resulting binary can be found in the `endure/target/release` directory.

## Installing from Packages

A `.deb` package is provided with each release on the [Releases Page](https://github.com/msiodelski/endure/releases). Other package formats will be available shortly.

## Running the Utility

Suppose your DHCP server is responding to the traffic on the interfaces `bridge101` and `bridge102`. You can start monitoring the server with the following command:

```
$ endure collect -i bridge101 -i bridge102 -c stdout
```

The `-c stdout` argument configures the program to output collected metrics into the console periodically.

## Supported Metrics

Endure can gather and report the following metrics for the DHCPv4 service.

| Metric | Description |
|--------|-------------|
|`opcode_boot_requests_count`|A total number of `BootRequest` packets|
|`opcode_boot_replies_count`|A total number of `BootRequest` packets|
|`opcode_invalid_count`|A total number of invalid packets (having invalid `opcode`)|
|`opcode_boot_requests_percent`|A percentage of `BootRequest` packets|
|`opcode_boot_replies_percent`|A percentage of the `BootReply` packets|
|`opcode_invalid_percent`|A percentage of neither request nor reply packets|
|`retransmit_percent`|Percent of retransmissions|
|`retransmit_secs_avg`|Average number of seconds the DHCP clients have been retrying to acquire a lease|
|`retransmit_longest_trying_client`|MAC address of a client who has been trying to get the lease the longest|

## Metrics Reporting Channels

Endure can report the metrics in several different ways, both periodically and on demand. The reporting channels described below can be used exclusively or combined together.

### CSV File or Console

The CSV format is the easiest to generate and consume. The `-c stdout` configures the generation of the periodic metrics report to the console. The `-r` argument specifies an interval in seconds between the consecutive reports. The default interval is 5 seconds.

```
$ endure collect -i bridge101 -i bridge102 -c stdout -r 3
```

In order to direct the output to a specific file, specify the file path instead of the `stdout` keyword.

```
$ endure collect -i bridge101 -i bridge102 -c /tmp/report.csv
```

### Export to Prometheus

### Server Sent Events (SSE)

### REST API


