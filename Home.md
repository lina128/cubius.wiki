Welcome to the cubius wiki!

# Experiment Script
Experiment scripts need to be valid JSON. You can validate your JSON with any online JSON validator, check out `JSONLint` (https://jsonlint.com/). 

An experiment has the following keys: [structure](#structure), [entity](#entity), and [fixationDuration](#fixationduration).

## structure
Structure is an array of JSON objects that contains experiment elements. The index of the element in the array is its default order in the experiment. The element can be [trial](#trial), [block](#block), or [run](#run). An element has to have the following keys: `id` `level`. Blocks and Runs can also have `children`.

**id**

Number. The unique id of an experiment element.

**level**

String. The type of an experiment element, can be 'trial', 'block', or 'run'.

**children**

Array. An array of children elements. A block can only have trials as its children. A run can only have blocks as its children.

## entity
## fixationDuration


# API
## Experiment Elements

## Modules

## Effects

