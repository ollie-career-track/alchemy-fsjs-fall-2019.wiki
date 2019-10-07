# Mongo Aggregation Pipeline

A framework for data aggregation where documents enter a pipeline made up of stages. Each stage change transforms the documents into aggregated results for data analysis.

## Aggregation Pipeline Operators

Operator expressions take an array of arguments: 

`{ <operator>: [ <argument1>, <argument2> ... ] }`

Single argument operator:

`{ <operator>: <argument> }`