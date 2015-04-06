###v0.1.0-dev
* config from python dict
  * field types
  * built-in validators
  * must_be_present flag
* initialize form object
* implement process method
  * adds data field to corresponding field attribute
* support text input fields
* built-in validator for required input (value_is_required)
* implement register method
* implement validates method

###v0.1.1-dev
* support for all html form input types except for file uploads
* implement form.data('json') which will return the json encoded data
* implement form.data('dict') which will return a python dictionary containing the data
* implement form.field.data which should be set to the value for the field

###v0.1.2-dev
* support for file uploads

###v0.1.3-dev
* replicate built-in validators of wtforms

###v0.1.4-dev
* add support for custom validators

###v0.1.5-dev
* sanitize user submitted data - perhaps implement as a built-in filter

###v0.1.6-dev
* add support for csrf token generation and validation - built-in filter & validator?