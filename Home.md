Welcome to the cubius wiki!

1. [Experiment Script](#experiment-script)
2. [API](#api)
  * [Experiment Elements](#experiment-elements)
  * [Modules](#modules)
  * [Effects](#effects)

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
### Trial
Trial is the basic unit in an experiment. The basic information of trials are in `store.structure`. The settings of trials are in `store.entities`.

trial in `structure` is an object with the following attributes:

Variable | Type | Default | Description
---------| ---- | ------- |-----------
id | Number | 1 | an increasing unique index that represents the trial.
level | String | 'trial' |
screenshot | String | '' | a thumbnail of PNG encoding.
selected | Boolean | false | whether the trial is currently selected.


trial in `entities` is a key value pair, key is the trial id, and value is an object with the following attributes:

Variable | Type | Description
---------| ---- | -----------
id | Number | id is an increasing unique index that represents the trial.
type | String | can be: 'TEXT', 'IMAGE', 'IAT', etc.
name | String | can be: 'Text', 'Image', 'Implicit Association Test', etc.
condition | Object | {} | within condition, attribute represents one condition with `name` and `color`.
trialSetting | Object | within trialSetting, each attribute represents one setting with `name` `type` `value` `options` `display` `hints`

### Block
### Run

## Modules

## Effects

