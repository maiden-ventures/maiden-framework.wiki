Maiden Framework ships with a number of validations that can be used as either [Finch validators](https://github.com/finagle/finch/blob/master/docs/endpoint.md#validation) or for stock `Numeric` or `String` values (including `Option`s of those values).

##Numeric Validations

* `positive`
  * hello
* `negative`
* `less_than`
* `greater_than`
* `between`
* `one_of`

##String Validations

* `non_empty`
* `is_empty`
* `longer_than`
* `shorter_than`
* `min_length`
* `max_length`
* `contain`
* `not_contain`
* `one_of`
* `email`
* `phone`
* `url`
* `postal_code`
* `social_security`
* `matches`
* `must_match`

##Date Validations (Not implemented yet!)
* `date`
* `time`
* `date_time`

##List Validations
* `list`
* `list_min
* `list_max`
* `list_contains`


  