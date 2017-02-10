## User Quickstart

Assuming you are running on **64bit**:

```bash
# Linux
$host wget http://dl.bintray.com/snowplow/snowplow-generic/dataflow_runner_0.1.0_linux_amd64.zip
$host unzip dataflow_runner_0.1.0_linux_amd64.zip

# Windows
C:\> Invoke-WebRequest -OutFile dataflow_runner_0.1.0_windows_amd64.zip http://dl.bintray.com/snowplow/snowplow-generic/dataflow_runner_0.1.0_windows_amd64.zip

# macOS
$host wget http://dl.bintray.com/snowplow/snowplow-generic/dataflow_runner_0.1.0_darwin_amd64.zip
$host unzip dataflow_runner_0.1.0_darwin_amd64.zip
```

See the [User Guide](#user_quide) section below for more.

<a name="user_guide" />
## User guide

### CLI Commands

There are several commands that can be used to manage your data-flow fabric.

#### `up`: Launches a new EMR cluster

```bash
NAME:
   dataflow-runner up - Launches a new EMR cluster

USAGE:
   dataflow-runner up [command options] [arguments...]

OPTIONS:
   --emr-config value  EMR config path
   --vars value        Variables that will be used by the templater
```

This command will launch a new cluster ready for step execution, the output should look something like the following:

```bash
host> ./dataflow-runner up --emr-config ${emr-config-path}
INFO[0001] Launching EMR cluster with name 'dataflow-runner - sample name'...
INFO[0001] EMR cluster is in state STARTING - need state WAITING, checking again in 20 seconds...
INFO[0021] EMR cluster is in state STARTING - need state WAITING, checking again in 20 seconds...
INFO[0042] EMR cluster is in state STARTING - need state WAITING, checking again in 20 seconds...
INFO[0063] EMR cluster is in state STARTING - need state WAITING, checking again in 20 seconds...
INFO[0083] EMR cluster is in state STARTING - need state WAITING, checking again in 20 seconds...
INFO[0104] EMR cluster is in state STARTING - need state WAITING, checking again in 20 seconds...
INFO[0124] EMR cluster is in state STARTING - need state WAITING, checking again in 20 seconds...
INFO[0145] EMR cluster is in state STARTING - need state WAITING, checking again in 20 seconds...
INFO[0166] EMR cluster is in state STARTING - need state WAITING, checking again in 20 seconds...
INFO[0186] EMR cluster is in state STARTING - need state WAITING, checking again in 20 seconds...
INFO[0207] EMR cluster is in state STARTING - need state WAITING, checking again in 20 seconds...
INFO[0227] EMR cluster is in state STARTING - need state WAITING, checking again in 20 seconds...
INFO[0248] EMR cluster is in state BOOTSTRAPPING - need state WAITING, checking again in 20 seconds...
INFO[0269] EMR cluster is in state BOOTSTRAPPING - need state WAITING, checking again in 20 seconds...
INFO[0289] EMR cluster is in state BOOTSTRAPPING - need state WAITING, checking again in 20 seconds...
INFO[0310] EMR cluster launched successfully; Jobflow ID: j-2DPBXD87LSGP9
```

#### `run`: Adds jobflow steps to a running EMR cluster

```bash
NAME:
   dataflow-runner run - Adds jobflow steps to a running EMR cluster

USAGE:
   dataflow-runner run [command options] [arguments...]

OPTIONS:
   --emr-playbook value  Playbook path
   --emr-cluster value   Jobflow ID
   --async               Asynchronous execution of the jobflow steps
   --vars value          Variables that will be used by the templater
```

This command adds new steps to the already running cluster.  By default this command is blocking - however if you wish to submit and forget simply supply the `--async` argument, the output should look something like the following:

```bash
host> ./dataflow-runner run --emr-playbook ${emr-playbook-path} --emr-cluster j-2DPBXD87LSGP9
INFO[0310] Successfully added 2 steps to the EMR cluster with jobflow id 'j-2DPBXD87LSGP9'...
ERRO[0357] Step 'Combine Months' with id 's-9WZ0VFKC770J' was FAILED
ERRO[0358] Step 'Combine Months 2' with id 's-37F9PKSXBHDAU' was CANCELLED
ERRO[0358] 2/2 steps failed to complete successfully
```

In this case my first step failed which meant that my second step was cancelled.  This behaviour is all dependant on your `actionOnFailure` - you can chose either to:

1. "CANCEL_AND_WAIT": This will cancel all other currently queued jobs and return the cluster to a waiting state ready for new job submissions.
2. "CONTINUE": This will go to the next step regardless of if it failed or not.

__Note__: We have removed the ability to terminate the job flow on failure, to terminate you will need to use the `down` command.

#### `down`: Terminates a running EMR cluster

```bash
NAME:
   dataflow-runner down - Terminates a running EMR cluster

USAGE:
   dataflow-runner down [command options] [arguments...]

OPTIONS:
   --emr-config value   EMR config path
   --emr-cluster value  Jobflow ID
   --vars value         Variables that will be used by the templater
```

When you are done with the EMR cluster you can terminate it by using the `down` command.  This takes the original emr configuration and the job flow id to then go and terminate the cluster, the output should look something like the following:

```bash
host> ./dataflow-runner down --emr-config ${emr-config-path} --emr-cluster j-2DPBXD87LSGP9
INFO[0358] Terminating EMR cluster with jobflow id 'j-2DPBXD87LSGP9'...
INFO[0358] EMR cluster is in state TERMINATING - need state TERMINATED, checking again in 20 seconds...
INFO[0378] EMR cluster is in state TERMINATING - need state TERMINATED, checking again in 20 seconds...
INFO[0399] EMR cluster is in state TERMINATING - need state TERMINATED, checking again in 20 seconds...
INFO[0420] EMR cluster is in state TERMINATING - need state TERMINATED, checking again in 20 seconds...
INFO[0440] Transient EMR run completed successfully
```

#### `run-transient`: Launches, runs and then terminates an EMR cluster

```bash
NAME:
   dataflow-runner run-transient - Launches, runs and then terminates an EMR cluster

USAGE:
   dataflow-runner run-transient [command options] [arguments...]

OPTIONS:
   --emr-config value    EMR config path
   --emr-playbook value  Playbook path
   --vars value          Variables that will be used by the templater
```

This command is a combination of `up`, `run` and `down` which is designed to mimic the current `EmrEtlRunner` behaviour.

### Cluster Configuration

A cluster configuration contains all of the information needed to create a new cluster which is ready to accept a playbook.  The current data-flow fabrics that are supported:

* Amazon Elastic MapReduce (AWS EMR)

For the cluster template see: [config/cluster.json.sample](https://github.com/snowplow/dataflow-runner/blob/master/config/cluster.json.sample)

### Playbook Configuration

A playbook consists of one of more _steps_. Steps are added to the cluster and run in series.

For the playbook template see: [config/playbook.json.sample](https://github.com/snowplow/dataflow-runner/blob/master/config/playbook.json.sample)

<a name="templates" />
### Templates

Configuration files are run through Golang's [text template processor] [go-text-template]. The template processor can access all _variables_ defined on the command line using the `--vars` argument.

For example to use the `--vars` argument with a playbook step:

```json
{
  "type": "CUSTOM_JAR",
  "name": "Combine Months",
  "actionOnFailure": "CANCEL_AND_WAIT",
  "jar": "s3://snowplow-hosted-assets/3-enrich/hadoop-event-recovery/snowplow-hadoop-event-recovery-0.2.0.jar",
  "arguments": [
    "com.snowplowanalytics.hadoop.scalding.SnowplowEventRecoveryJob",
    "--hdfs",
    "--input",
    "hdfs:///local/monthly/{{ .inputVariable}}",
    "--output",
    "hdfs:///local/recovery/{{ .outputVariable}}"
  ]
}
```

You would then pass the following command:

```bash
host> ./dataflow-runner run --emr-playbook ${emr-playbook-path} --emr-cluster j-2DPBXD87LSGP9 --vars inputVariable,input,outputVariable,output
```

This would resolve to:

```json
{
  "type": "CUSTOM_JAR",
  "name": "Combine Months",
  "actionOnFailure": "CANCEL_AND_WAIT",
  "jar": "s3://snowplow-hosted-assets/3-enrich/hadoop-event-recovery/snowplow-hadoop-event-recovery-0.2.0.jar",
  "arguments": [
    "com.snowplowanalytics.hadoop.scalding.SnowplowEventRecoveryJob",
    "--hdfs",
    "--input",
    "hdfs:///local/monthly/input",
    "--output",
    "hdfs:///local/recovery/output"
  ]
}
```

The following custom functions are also supported:

* `nowWithFormat [timeFormat]`: where `timeFormat` is a valid Golang [time format] [go-time-format]
* `systemEnv "ENV_VAR"`: where `ENV_VAR` is a key for a valid environment variable

[go-text-template]: http://golang.org/pkg/text/template/
[go-time-format]: http://golang.org/pkg/time/#Time.Format