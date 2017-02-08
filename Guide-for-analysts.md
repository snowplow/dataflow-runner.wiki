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

There are several command line commands that can be used:

*

### Cluster Configuration

A cluster configuration contains all of the information needed to create a new cluster which is ready to accept a playbook.  The current data-flow fabrics that are supported:

* Amazon Elastic MapReduce (AWS EMR)

For the cluster template see: [config/config.yml.sample] [example-config]

### Playbook Configuration

A playbook consists of one of more _steps_. Steps are added to the cluster and run in series.

For the playbook template see: [config/config.yml.sample] [example-config]

<a name="templates" />
### Templates

Configuration files are run through Golang's [text template processor] [go-text-template]. The template processor can access all _variables_ defined on the command line using the `--vars` argument.

The following custom functions are also supported:

* `nowWithFormat [timeFormat]`: where `timeFormat` is a valid Golang [time format] [go-time-format]
* `systemEnv "ENV_VAR"`: where `ENV_VAR` is a key for a valid environment variable

[go-text-template]: http://golang.org/pkg/text/template/
[go-time-format]: http://golang.org/pkg/time/#Time.Format