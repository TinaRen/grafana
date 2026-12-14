+++
title = "Templating"
keywords = ["grafana", "templating", "documentation", "guide"]
type = "docs"
[menu.docs]
name = "Templating"
parent = "dashboard_features"
weight = 1
+++

# Templating

<img class="no-shadow" src="/img/docs/v2/templating_var_list.png">

Dashboard Templating allows you to make your Dashboards more interactive and dynamic.

They’re one of the most powerful and most used features of Grafana, and they’ve recently gotten even more attention in Grafana 2.0 and Grafana 2.1.

You can create Dashboard Template variables that can be used practically anywhere in a Dashboard: data queries on individual Panels (within the Query Editor), the names in your legends, or titles in Panels and Rows.

You can configure Dashboard Templating by clicking the dropdown cog on the top of the Dashboard while viewing it.


## Variable types

Template variables can be used throughout the dashboard, including panel queries,
panel titles, row titles, and dashboard links. The variable type controls where
the values come from and which selection options are available.


### Query

 > Note: The Query type is Data Source specific. Please consult the appropriate documentation for your particular Data Source.

Query is the most common type of Template variable. Use the `Query` template type to generate a dynamic list of variables, simply by allowing Grafana to explore your Data Source metric namespace when the Dashboard loads.

For example a query like `prod.servers.*` will fill the variable with all possible values that exists in that wildcard position (in the case of the Graphite Data Source).

You can even create nested variables that use other variables in their definition. For example `apps.$app.servers.*` uses the variable $app in its own query definition.

Query variables can be refreshed on dashboard load or on time range changes. A
regular expression can filter or capture values from the data source response,
and the sort option controls the order shown in the variable dropdown. If the
query returns no values, Grafana adds a `None` option.

You can utilize the special ** All ** value to allow the Dashboard user to query for every single Query variable returned. Grafana will automatically translate ** All ** into the appropriate format for your Data Source.

#### Multi-select
As of Grafana 2.1, it is now possible to select a subset of Query Template variables (previously it was possible to select an individual value or 'All', not multiple values that were less than All). This is accomplished via the Multi-Select option. If enabled, the Dashboard user will be able to enable and disable individual variables.

The Multi-Select functionality is taken a step further with the introduction of Multi-Select Tagging. This functionality allows you to group individual Template variables together under a Tag or Group name.

For example, if you were using Templating to list all 20 of your applications, you could use Multi-Select Tagging to group your applications by function or region or criticality, etc.

 > Note: Multi-Select Tagging functionality is currently experimental but is part of Grafana 2.1. To enable this feature click the enable icon when editing Template options for a particular variable.

<img class="no-shadow" src="/img/docs/v2/template-tags-config.png">

Grafana gets the list of tags and the list of values in each tag by performing two queries on your metric namespace.

The Tags query returns a list of Tags.

The Tag values query returns the values for a given Tag.

Note: a proof of concept shim that translates the metric query into a SQL call is provided. This allows you to maintain your tag:value mapping independently of your Data Source.

Once configured, Multi-Select Tagging provides a convenient way to group and your template variables, and slice your data in the exact way you want. The Tags can be seen on the right side of the template pull-down.

![](/img/docs/v2/multi-select.gif)

### Interval

Use the `Interval` type to create Template variables around time ranges (eg. `1m`,`1h`, `1d`). There is also a special `auto` option that will change depending on the current time range, you can specify how many times the current time range should be divided to calculate the current `auto` range.

![](/img/docs/v2/templated_variable_parameter.png)

### Custom

Use the `Custom` type to manually create Template variables around explicit values that are hard-coded into the Dashboard, and not dependent on any Data Source. You can specify multiple Custom Template values by separating them with a comma.

Custom variables support the same Multi-value and Include All selection options
as query variables. Use them when the set of values is known ahead of time, such
as a fixed list of environments or data center names.

### Constant

Use the `Constant` type to define a hidden value that is saved with the
dashboard. Constants are useful for shared dashboards that need a metric prefix,
namespace, or other imported value that should not be changed from the dashboard
dropdown. Grafana trims the configured value and stores it as the variable's
current value.

### Datasource

Use the `Datasource` type to let a dashboard switch between data source
instances of the same plugin type. Select the data source type, such as
Graphite or Elasticsearch, and optionally add an instance name regular
expression to limit the dropdown to matching data source names.

Datasource variables list metric-capable data sources of the selected type. If
the default data source uses that type, the `default` alias is included as an
option. They do not list other datasource variables, and they do not have
Multi-value or Include All options. A panel can still use a datasource variable
by setting its data source to `$variable_name`; Grafana resolves that variable
before loading the data source.

### Ad hoc filters

Use the `Ad hoc filters` type to add key/value filters from the dashboard
without editing each panel query. Select a data source when creating the
variable. Grafana applies the filters automatically to all queries that target
that same data source.

Ad hoc filters require data source support for tag keys and tag values. In this
version, Elasticsearch and InfluxDB implement that support. The filters are
stored in URLs as `key|operator|value`, so shared links can preserve the active
filters.

##  Repeating Panels and Repeating Rows

Template Variables can be very useful to dynamically change what you're visualizing on a given panel. Sometimes, you might want to create entire new Panels (or Rows) based on what Template Variables have been selected. This is now possible in Grafana 2.1.

Repeating panels and repeating rows use the selected variable options to clone
the source panel or row. When `All` is selected, Grafana repeats once for each
concrete option except the `All` option itself. Each clone gets a scoped
variable value, so panel queries, titles, descriptions, and links resolve to the
clone-specific value.

Use a query or custom variable when you need multiple selected values, the
Include All option, or a repeated panel or row for each value. Datasource,
constant, interval, and ad hoc filter variables do not expose Multi-value or
Include All controls, so they are intended for interpolation and filtering
rather than driving repeats.

## Screencast - Templated Graphite Queries

<iframe width="561" height="315" src="//www.youtube.com/embed/FhNUrueWwOk?list=PLDGkOdUX1Ujo3wHw9-z5Vo12YLqXRjzg2" frameborder="0" allowfullscreen></iframe>

