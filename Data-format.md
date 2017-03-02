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

The file contains 3 fields, in the following order: timestamp, count and rate. 

**Fields:**
* timestamp: the date and time for the data sample in the format `%Y-%m-%d %H:%M:%S` (according to Glibc's strftime specification) or `YYYY-MM DD hh:mm:ss` using the W3C defined standard for [datetime](https://www.w3.org/TR/NOTE-datetime).
* count: the number of messages successfully put in the broker in the data sampling interval.
* rate: the average rate on which the messages where successfully put in the broker within the sampling interval.

### Sampling Interval

The default sampling interval is 10 seconds. The sampling interval is currently fixed on the code but may become configurable in the future.

### Example

A sample performance record showing the header and 10 sender throughput records for a file named `sender-throughput-25628.csv`:

    timestamp;count;rate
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

The file contains 3 fields, in the following order: timestamp, count and rate. 

**Fields:**
* timestamp: the date and time for the data sample in the format `%Y-%m-%d %H:%M:%S` (according to Glibc's strftime specification) or `YYYY-MM DD hh:mm:ss` using the W3C defined standard for [datetime](https://www.w3.org/TR/NOTE-datetime).
* count: the number of messages successfully retrieved in the broker in the data sampling interval.
* rate: the average rate on which the messages where successfully put in the broker within the sampling interval.

### Sampling Interval

The default sampling interval is 10 seconds. The sampling interval is currently fixed on the code but may become configurable in the future.

### Example

A sample performance record showing the header and 10 receiver throughput records for a file named `receiver-throughput-25626.csv`:

    timestamp;count;rate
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

The receiver latency data stores the throughput data recorded by the receiver during the test. Its naming format is 
`receiver-latency-<id>.csv`. The <id> field is a unique identifier, within the test cycle, for the receiver client. For the msg-perf-tool the PID of process is used as the identifier.

### Data format

The file contains 2 fields, in the following order: milliseconds timestamp and latency.

**Fields:**
* milliseconds timestamp: the date and time for the data sample, down to milliseconds scale, in the format `%Y-%m-%d %H:%M:%S` (according to Glibc's strftime specification) for the most significant part of the data format plus a fixed 3-digit wide subfield for the milliseconds. The most and least significant parts are separate by a dot character (.). The format can be more easily understood by the following W3C defined standard for [datetime](https://www.w3.org/TR/NOTE-datetime): `YYYY-MM DD hh:mm:ss.sss` (where `YYYY-MM DD hh:mm:ss` is the most significant part representing the date and time, and `.sss` is the separator plus the milliseconds representing the least significant part. The millisecond timestamp represents the exact point in time, down to millisecond, on which the message was successfully retrieved by the client. **There may be slight variations on the understanding of this value depending on the protocol and client implementation**.
* latency: the time interval, in milliseconds, between the moment on which the message was created on the sender and successfully retrieved on the receiver.

### Sampling Interval

The default sampling interval is real time. That means that the metrics for every single message is analyzed and recorded.


### Example

A sample performance record showing the header and 10 receiver throughput records for a file named `receiver-latency-25626.csv`:

    creation;latency
    2017-03-02 14:25:30.786;432
    2017-03-02 14:25:31.164;56
    2017-03-02 14:25:31.164;65
    2017-03-02 14:25:31.164;65
    2017-03-02 14:25:31.164;65
    2017-03-02 14:25:31.164;69
    2017-03-02 14:25:31.164;70
    2017-03-02 14:25:31.164;71
    2017-03-02 14:25:31.164;72
    2017-03-02 14:25:31.164;73

**Beware**: the latency file can grow very large, depending on how much load your environment can sustain. In average, it generates about 1.1Gb of data for each hour of tests, on my test environment (sustaining aroung 18k messages per second).


# Probe Data

The msg-perf-tool can collect network and JVM information as part of the test. This section document these data formats. These metrics are only collected when running the performance clients on Linux.

**Beware**: network and JVM probing are considered an experimental feature at the moment and not fully mature, therefore the data format may change in the future (although radical changes to this format are very unlikely).

## Sender Network Data

### Naming format

The sender network data stores the network throughput data recorded by the sender client during the test. Its naming format is 
`network-statistics-<id>.csv`. The <id> field is a unique identifier, within the test cycle, for the sender client. On the msg-perf-tool, the ID represents the parent process ID for the network probe thread. There will be only one file of this per test execution.

### Data format

The file contains 2 fields, in the following order: timestamp, transfered bytes and received bytes.

**Fields:**
* timestamp: the date and time for the data sample in the format `%Y-%m-%d %H:%M:%S` (according to Glibc's strftime specification) or `YYYY-MM DD hh:mm:ss` using the W3C defined standard for [datetime](https://www.w3.org/TR/NOTE-datetime).
* tx: the number of bytes sent through the configured interface as available via appropriate Linux proc interface.
* rx: the number of bytes received through the configured interface as available via appropriate Linux proc interface.

### Sampling Interval

The default sampling interval is 1 second. 

### Example

A sample performance record showing the header and 10 sender network records for a file named `network-statistics-24797.csv`:


    timestamp;tx;rx
    2017-02-20 17:08:51;45730;93886
    2017-02-20 17:08:52;5858808;3510898
    2017-02-20 17:08:53;13082781;9480214
    2017-02-20 17:08:54;13246170;11930496
    2017-02-20 17:08:55;13737007;13871309
    2017-02-20 17:08:56;13539821;14726394
    2017-02-20 17:08:57;14605567;15988223
    2017-02-20 17:08:58;16354101;15232392
    2017-02-20 17:08:59;15793894;14713115
    2017-02-20 17:09:00;16304139;15083231


## Broker JVM information

### Naming format

The broker JVM information stores the throughput data recorded by the receiver during the test. Its naming format is 
`broker-jvm-statistics-<id>.csv`. The <id> field is a unique identifier, within the test cycle, for the sender client. On the msg-perf-tool, the ID represents the parent process ID for the JVM probe thread. There will be only one file of this per test execution.

### Data format

The file contains 27 fields, in the following order (by name): timestamp, system load, open file descriptors, free file descriptors, free physical memory, swap free, swap committed, eden inital, eden committed, eden max, eden used, survivor inital memory, survivor committed memory, survivor max memory, survivor used memory, tenured inital  memory, tenured committed memory, tenured max memory, tenured used memory, permgerm or metaspace inital memory, permgerm or metaspace committed memory, permgerm or metaspace max memory, permgerm or metaspace used memory, queue size, queue consumers, number of acknowledged messages and number of expired messages. 

**Fields** (by header name):
* timestamp: the date and time for the data sample in the format `%Y-%m-%d %H:%M:%S` (according to Glibc's strftime specification) or `YYYY-MM DD hh:mm:ss` using the W3C defined standard for [datetime](https://www.w3.org/TR/NOTE-datetime).
* load: system load
* open fds: number of opened filed descriptors.
* free fds: number of free file descriptors.
* free mem: free physical memory.
* swap free: swap free memory.
* swap committed: swap committed memory.
* eden inital: eden initial memory.
* eden committed: eden committed memory.
* eden max: eden maximum (limit) memory.
* eden used: eden used memory.
* survivor inital: survivor initial memory.
* survivor committed: survivor committed memory
* survivor max: survivor maximum (limit) memory.
* survivor used: survivor used memory.
* tenured inital: tenured inital memory.
* tenured committed: tenured committed memory.
* tenured max: tenured max memory.
* tenured used: tenured used memory.
* pm inital: permgerm or metaspace initial memory (either permgen or metaspace depending the JVM version).
* pm committed: permgerm or metaspace committed memory (either permgen or metaspace depending the JVM version).
* pm max: permgerm or metaspace maximum memory (either permgen or metaspace depending the JVM version).
* pm used: permgerm or metaspace used memory (either permgen or metaspace depending the JVM version).
* queue size: number of messages waiting for processing on the queue.
* consumers: number of consumers connected to the queue.
* ack: number of acknowledged messages on the queue.
* exp: number of expired messages on the queue.

### Sampling Interval

The default sampling interval is 10 seconds, although the reported time on the CSV file may differ slightly due to the latency of obtaining this information from the remote JVM.

### Example

A sample performance record showing the header and 10 sender network records for a file named `broker-jvm-statistics-24797.csv`:

    timestamp;load;open fds;free fds;free mem;swap free;swap committed;eden inital;eden committed;eden max;eden used;survivor inital;survivor committed;survivor max;survivor used;tenured inital;tenured committed;tenured max;tenured used;pm inital;pm committed;pm max;pm used;queue size;consumers;ack;exp;
    2017-02-20 17:08:51;0.6;480;3616;7026;7026;6733;128;186;313;157;21;13;13;3;341;390;683;127;0;36;0;35;35;1;329;0
    2017-02-20 17:09:01;1.1;479;3617;6648;6648;6833;128;319;322;53;21;9;9;0;341;390;683;312;0;37;0;36;26;1;114414;0
    2017-02-20 17:09:12;1.8;479;3617;6642;6642;6833;128;337;337;295;21;2;2;0;341;390;683;314;0;37;0;36;13;1;238379;0
    2017-02-20 17:09:23;2.2;479;3617;6622;6622;6833;128;327;328;159;21;6;6;0;341;390;683;328;0;37;0;36;775;1;367204;0
    2017-02-20 17:09:34;2.7;479;3617;6617;6617;6833;128;339;339;277;21;1;1;0;341;390;683;330;0;37;0;36;14;1;494271;0
    2017-02-20 17:09:44;3.0;479;3617;6608;6608;6833;128;336;336;181;21;2;2;0;341;390;683;336;0;37;0;36;22;1;620387;0
    2017-02-20 17:09:55;3.3;479;3617;6598;6598;6833;128;337;338;313;21;1;1;0;341;390;683;341;0;37;0;36;12;1;749224;0
    2017-02-20 17:10:06;3.4;479;3617;6588;6588;6833;128;339;339;159;21;1;1;0;341;390;683;344;0;37;0;36;8;1;874988;0
    2017-02-20 17:10:16;3.6;479;3617;6580;6580;6833;128;339;339;94;21;1;1;0;341;390;683;346;0;37;0;36;19;1;1001186;0
    2017-02-20 17:10:27;3.8;479;3617;6575;6575;6833;128;339;339;14;21;1;1;0;341;390;683;348;0;37;0;36;10;1;1128183;0





