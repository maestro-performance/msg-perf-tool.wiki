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

    timestamp;count;duration;rate
    2017-03-02 14:25:31;1;0.10
    2017-03-02 14:25:41;148761;14876.10
    2017-03-02 14:25:51;183077;18307.70
    2017-03-02 14:26:01;179841;17984.10
    2017-03-02 14:26:11;180133;18013.30
    2017-03-02 14:26:21;183271;18327.10
    2017-03-02 14:26:31;181077;18107.70
    2017-03-02 14:26:41;186957;18695.70
    2017-03-02 14:26:51;178473;17847.30
    2017-03-02 14:27:01;180910;18091.00

# Receiver Data

## Receiver Throughput Data

### Naming format

The receiver throughput data stores the throughput data recorded by the receiver during the test. Its naming format is 
`receiver-throughput-<id>.csv`. The <id> field is a unique identifier, within the test cycle, for the receiver client. For the msg-perf-tool the PID of process is used as the identifier.

### Data format

The file contains 4 fields, in the following order: timestamp, count and rate. 

**Fields:**
* timestamp: the date and time for the data sample in the format `%Y-%m-%d %H:%M:%S` (according to Glibc's strftime specification) or `YYYY-MM DD hh:mm:ss` using the W3C defined standard for [datetime](https://www.w3.org/TR/NOTE-datetime).
* count: the number of messages successfully retrieved in the broker in the data sampling interval.
* rate: the average rate on which the messages where successfully put in the broker within the sampling interval.

### Sampling Interval

The default sampling interval is 10 seconds. The sampling interval is currently fixed on the code but may become configurable in the future.

### Example

A sample performance record showing the header and 10 receiver throughput records for a file named `receiver-throughput-25626.csv`:

    timestamp;count;duration;rate
    2017-03-02 14:25:31;1;0.10
    2017-03-02 14:25:41;165811;16581.10
    2017-03-02 14:25:51;187848;18784.80
    2017-03-02 14:26:01;182608;18260.80
    2017-03-02 14:26:11;181649;18164.90
    2017-03-02 14:26:21;185629;18562.90
    2017-03-02 14:26:31;182119;18211.90
    2017-03-02 14:26:41;187444;18744.40
    2017-03-02 14:26:51;180713;18071.30
    2017-03-02 14:27:01;182299;18229.90


## Receiver Latency Data

### Naming format


