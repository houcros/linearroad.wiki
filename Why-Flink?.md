# Apache Flink

Flink is an open source platform for distributed stream and batch data processing. It is a very suitable framework for such a project, but it has its strengths and weaknesses.

## Strengths

+ Good windowing support: sliding window, tumbling window, custom windows, evictors and triggers, etc.
+ Stable platform and with an active community
+ Allows for custom data sources
+ Good streaming support
+ Great support of operations: map, reduce, join, cogroup, union, etc.

## Weaknesses

+ Not great support for persistence of data streams or for easy memory-disk spills.
+ Not trivial do debug such an application