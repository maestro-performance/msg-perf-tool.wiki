# Introduction

This page documents the data format exported by msg-perf-tool.

# Location

The data generated during the test is located in the log directory. The log directory is set via the `-l` option on the runner or the respective individual options on both the sender and receiver.

# General rules for the data format

1. All the metrics are stored in CSV format.
2. The first line of the each file contain the headers for the file. 
3. The files use Unix line endings.
4. The files use semicolon (;) as the field separator.

# Sender data

## Sender Throughput Data

### Naming format

The sender throughput data stores the throughput data recorded by the sender during the test. Its naming format is 
`sender-throughput-<id>.csv`. The <id> field is a unique identifier, within the test cycle, for the sending client. For the msg-perf-tool the PID of process is used as the identifier.

### Data format

The file contains 4 fields, in the following order: timestamp, count and rate. 

**Fields:**
* timestamp: the date and time for the data sample in the format `%Y-%m-%d %H:%M:%S` (according to Glibc's strftime specification) or `YYYY-MM DD hh:mm:ss` using the W3C defined standard for [datetime](https://www.w3.org/TR/NOTE-datetime).
* count: the number of messages successfully put in the broker in the data sampling interval.
* rate: the average rate on which the messages where successfully put in the broker within the sampling interval.

### Sampling Interval

The default sampling interval is 10 seconds. The sampling interval is currently fixed on the code but may become configurable in the future.

### Example

A sample performance record showing the header and 10 sender throughput records for a file named `sender-throughput-25628.csv`:





asdf

