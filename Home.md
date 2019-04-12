Sample Mardkdown file from Janet
# Final Question:
The Datadog community has written a substantial number of high-quality integrations and libraries. Select one from [this page](https://docs.datadoghq.com/developers/libraries/). With this selection in mind, write a blog post that announces your selection and explains the benefits it offers our users/community. The post should cover installation, configuration, usage, and best practices along with code samples where applicable. You should also thank the contributor for their effort.

**The Datadog Python library**

DogStatsD is a metrics aggregation service bundled with the Datadog Agent. DogStatsD implements the [StatsD](https://github.com/etsy/statsd) protocol. 
Datadogpy library is shown below implemented in python which allows for abstraction over the services to use HTTP REST interface and the Agent's aggregate server to easily send metrics to DogStatsD.

![DogstatsD](images/dogstatsD.png)


**Getting started**

For usage of StatsD metrics, the Agent must be [running and available]
[https://docs.datadoghq.com/developers/dogstatsd/](https://docs.datadoghq.com/developers/dogstatsd/).

The source is available at the github repo at:
[[https://github.com/DataDog/datadogpy](https://github.com/DataDog/datadogpy).

## Installation

To install from pip:

```
pip install datadog
```

To install from source:

```
python setup.py install
```
## Usage
    
      # Configure the module according to your needs
    from datadog import initialize

    options = {
    'api_key':'api_key',
    'app_key':'app_key'
    }

    initialize(**options)

    #Use Datadog REST API client
    from datadog import api

    title = "Something big happened!"
    text = 'And let me tell you all about it here!'
    tags = ['version:1', 'application:web']

    api.Event.create(title=title, text=text,  tags=tags)

    # Use Statsd, a Python client for DogStatsd
    from datadog import statsd

    # Uncomment to set namespace or add tags to everything
    # statsd.namespace = 'localdev'
    # statsd.constant_tags = ['testing', 'dogstats']

    statsd.increment('whatever')
    statsd.gauge('foo', 42)

    # Or ThreadStats, an alternative tool to collect     and flush metrics, using Datadog REST API
    from datadog import ThreadStats
    stats = ThreadStats()
    stats.start()
    stats.increment('home.page.hits')


Few points to get the code working:
*uncomment the namespace for host and give the machine or hostname.
*give the API key.

The images from the Agent UI are seen below.

![DogstatsD](images/foo_whateverdogStatsD.png)   

![DogstatsD](images/foo_dogStatD.png)

Finally, let's thank Datadog for the official implementation of the client library. 



