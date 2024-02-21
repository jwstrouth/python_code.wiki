## Round Robin Database Tool

### Install

sudo dnf install rrdtool

### Descrption

RRD is the Acronym for Round Robin Database. RRD is a system to store and
display time-series data (i.e. network bandwidth, machine-room temperature,
server load average). It stores the data in a very compact way that will not
expand over time, and it presents useful graphs by processing the data to
enforce a certain data density. It can be used either via simple wrapper
scripts (from shell or Perl) or via frontends that poll network devices and
put a friendly user interface on it.

### GITHub

https://github.com/oetiker/rrdtool-1.x/tree/master

### Example

>rdtool create test.rrd --start 920804400 DS:speed:COUNTER:600:U:U: RRA:AVERAGE:0.5:1:24 RRA:AVERAGE:0.5:6:10

- database is test.rrd
- start time is 920804400
   - since epoch time 1/1/1970
- variable
   - speed
   - DS is keyword for data source to enter variables
   - PDP primary data point
   - DST data source type

### Fedora Python Install

sudo dnf install python3-rrdtool

