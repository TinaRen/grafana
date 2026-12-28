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

They are one of the most powerful and most used features of Grafana.

You can create Dashboard Template variables that can be used practically anywhere in a Dashboard: data queries on individual Panels (within the Query Editor), the names in your legends, or titles in Panels and Rows.

You can configure Dashboard Templating by clicking the dropdown cog on the top of the Dashboard while viewing it.


## Variable types

There are six different types of Template variables: query, interval, custom, constant, data source, and ad hoc filters.

They can all be used to create dynamic variables that you can use throughout the Dashboard, but they differ in how they get the data for their values and whether the user can select multiple values.


### Query

 > Note: The Query type is Data Source specific. Please consult the appropriate documentation for your particular Data Source.

Query is the most common type of Template variable. Use the `Query` template type to generate a dynamic list of variables, simply by allowing Grafana to explore your Data Source metric namespace when the Dashboard loads.

For example a query like `prod.servers.*` will fill the variable with all possible values that exists in that wildcard position (in the case of the Graphite Data Source).

You can even create nested variables that use other variables in their definition. For example `apps.$app.servers.*` uses the variable $app in its own query definition.

You can utilize the special ** All ** value to allow the Dashboard user to query for every single Query variable returned. Grafana will automatically translate ** All ** into the appropriate format for your Data Source.

Query variables have the following options:

- `Data source`: the data source that should run the variable query.
- `Refresh`: when Grafana should update the variable values. The available choices are `Never`, `On Dashboard Load`, and `On Time Range Change`.
- `Query`: the data-source-specific query that returns values.
- `Regex`: an optional regular expression used to extract or filter values from the query result.
- `Sort`: disabled, alphabetical ascending/descending, or numerical ascending/descending.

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

Custom variables support the same `Multi-value` and `Include All option` selection settings as query variables.

### Constant

Use the `Constant` type to define a hidden constant value, such as a metric path prefix, in a dashboard you want to share or import. Constant variables use a single value and are hidden by default.

For example, define a constant variable named `prefix` with the value `prod.servers`. A query can then use `$prefix.web01.cpu` and only the variable value needs to change when the dashboard is imported into another environment.

### Data source

Use the `Datasource` type to switch the data source used by one or more panels. A data source variable is configured with:

- `Type`: the data source plugin type, such as Graphite, Prometheus, or InfluxDB.
- `Instance name filter`: an optional regular expression that limits which configured data source instances appear in the variable dropdown. For example, `/^prod/` only lists data sources whose names start with `prod`.

To use a data source variable, create the variable and then set a panel's data source to `$variable_name`. Grafana resolves the selected value to a real data source name before issuing the panel query.

Data source variables select one data source at a time. They do not expose `Multi-value` or `Include All option`, so use a query or custom variable if you need to repeat a row or panel for several selected values.

### Ad hoc filters

Use the `Ad hoc filters` type to add key/value filters on the fly. Ad hoc filters are applied automatically to every query that targets the selected data source.

Ad hoc filters require data source support. In this version, the editor checks for data sources that expose tag keys; if the selected data source does not support ad hoc filters, Grafana shows a warning in the variable editor.

## Repeating Panels and Repeating Rows

Template Variables can be very useful to dynamically change what you're visualizing on a given panel. Sometimes, you might want to create entire new Panels (or Rows) based on what Template Variables have been selected. This is now possible in Grafana 2.1.

To configure repeats:

1. Create a query or custom variable.
2. Enable `Multi-value` or `Include All option` for that variable.
3. On a panel, open the General tab and select the variable in `Repeat Panel`; or on a row, open Row Options and select the variable in `Repeat for`.

Grafana creates one repeated row or panel for each selected variable option. When the variable value is `All`, Grafana repeats once for every real option and skips the synthetic `All` option itself.

Variables that do not support multiple selected options can still be selected in the repeat dropdown, but they only repeat for their current value. For example, a data source variable is useful for switching a panel's data source, but it does not create one repeated panel per data source instance.

## Screencast - Templated Graphite Queries

<iframe width="561" height="315" src="//www.youtube.com/embed/FhNUrueWwOk?list=PLDGkOdUX1Ujo3wHw9-z5Vo12YLqXRjzg2" frameborder="0" allowfullscreen></iframe>

