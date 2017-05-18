Welcome to the cubius wiki!

1. First ordered list item
2. Another item
  * Unordered sub-list. 

1. [Experiment Script](#experiment-script)

2. [API](#api)

  *[Experiment Elements](#experiment-elements)

# Experiment Script
Experiment scripts need to be valid JSON. You can validate your JSON with any online JSON validator, check out `JSONLint` (https://jsonlint.com/). 

An experiment has the following keys: [structure](#structure), [entity](#entity), and [fixationDuration](#fixationduration).
You can go to example.json in the repository for example scripts.

## structure
Structure is an array of JSON objects that contains experiment elements. The index of the element in the array is its default order in the experiment. The element can be [trial](#trial), [block](#block), or [run](#run). An element has to have the following keys: `id` `level`. Blocks and Runs can also have `children`.

**id**

Number. The unique id of an experiment element.

**level**

String. The type of an experiment element, can be 'trial', 'block', or 'run'.


**children**

Array. An array of children elements. A block can only have trials as its children. A run can only have blocks as its children.

## entity
Entity is an JSON object that contains detail information about each experiment element. A key in an Entity is the unique id of the corresponding element in Structure. The value of a key is in turn a JSON object with the following keys: `id` `name` `type` `setting` `condition` `screenshot`.

**id**

Number. The unique id of an experiment element. It has to be the same id as in Structure.

**name**

String. The name of the [module](#modules) used to create the element.

**type**

String. The type of the [module](#modules) used to create the element.

**setting**

JSON object. A set of settings for the element. Different modules have different settings, refer to the corresponding module for settings.

**condition**

JSON object. A set of [conditions](#condition) for the element.

**screenshot**

String. A url or base64 encoding of a screenshot of the element.


## fixationDuration
FixationDuration can be a string or a number that specifies the blank duration (in milliseconds) between two trials.

# API
## Experiment Elements

## Modules

## Effects

