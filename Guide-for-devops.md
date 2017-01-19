<a name="user_guide" />
## User guide

Dataflow runner is a zero-dependency binary and can be found at the following locations:

* Linux: http://dl.bintray.com/snowplow/snowplow-generic/dataflow_runner_0.1.0_linux_amd64.zip
* Windows: http://dl.bintray.com/snowplow/snowplow-generic/dataflow_runner_0.1.0_windows_amd64.zip
* macOS: http://dl.bintray.com/snowplow/snowplow-generic/dataflow_runner_0.1.0_darwin_amd64.zip

Once downloaded, unzip it (Linux for example):

`$ unzip dataflow_runner_0.1.0_linux_amd64.zip`

Run it like so:

```
./dataflow-runner
NAME:
   dataflow-runner - Run templatable playbooks of Hadoop/Spark/et al jobs on Amazon EMR

USAGE:
   dataflow-runner [global options] command [command options] [arguments...]

VERSION:
   0.1.0

AUTHOR:
   Joshua Beemster <support@snowplowanalytics.com>

COMMANDS:
     up       Launches a new EMR cluster
     run      Adds jobflow steps to a running EMR cluster
     help, h  Shows a list of commands or help for one command

GLOBAL OPTIONS:
   --help, -h     show help
   --version, -v  print the version

COPYRIGHT:
   (c) 2016-2017 Snowplow Analytics, LTD
```

To get help with specific commands:

```bash
./dataflow-runner help up
NAME:
   dataflow-runner up - Launches a new EMR cluster

USAGE:
   dataflow-runner up [command options] [arguments...]

OPTIONS:
   --config value  Config path for command
   --region value  AWS region to use
```

```bash
./dataflow-runner help run
NAME:
   dataflow-runner run - Adds jobflow steps to a running EMR cluster

USAGE:
   dataflow-runner run [command options] [arguments...]

OPTIONS:
   --config value       Config path for command
   --region value       AWS region to use
   --emr-cluster value  Cluster ID
   --time               Blocks execution of the jobflow steps
```