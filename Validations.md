#Overview
Maiden Framework ships with a number of validations that can be used as either [Finch validators](https://github.com/finagle/finch/blob/master/docs/endpoint.md#validation) or for stock `Numeric` or `String` values (including `Option`s of those values).

Example: 
```scala
import maiden.processing.Validations._

val x = "hello there"

x.should(longer_than(5) and shorter_than(20))
//com.twitter.util.Future[String] = ConstFuture(Return(hello there))

val y = 100
y.should(greater_than[Int](101))
//com.twitter.util.Future[Int] = ConstFuture(Throw(io.finch.Error$$anon$1:  "100" should be greater than 100))

//naming a non-endpoint value
y.should("y")(greater_than[Int](101))
//com.twitter.util.Future[Int] = ConstFuture(Throw(io.finch.Error$$anon$1:  y should be greater than 100))

```

Validations can:

* be used on any `String`, `Numeric`, or `Endpoint` value, including `Option`s
* be chained together

  ```scala
  paramOption("value").should(email and longer_than(5) and shorter_than(100) and contains("maiden.com"))
```


##Numeric Validations

(*NOTE* - `Numeric` validations require a type parameter but `String` validations do not)

* `positive`
  ```scala 
param("start").should(positive[Int])
```


* `negative`
  ```scala
param("start").should(negative[Int])
```

* `less_than`
  ```scala 
param("start").should(less_than[Int](100))
```

* `greater_than`
  ```scala
param("start").should(greater_than[Int](10))
```

* `between`
  ```scala
param("start").should(between[Int](1,10))
```

* `one_of`
  ```scala 
param("start").should(one_of[Int](1,2))
```
##String Validations

* `non_empty`
```scala
param("firstName").should(non_empty)
```

* `is_empty`
```scala
param("firstName").should(is_empty)
```

* `longer_than`
```scala
param("firstName").should(longer_than(3))
```
* `shorter_than`
```scala
param("firstName").should(shorter_than(30))
```

* `min_length`
```scala
param("firstName").should(min_length(5))
```
* `max_length`
```scala
param("firstName").should(max_length(30))
```

* `contain`
```scala
param("firstName").should(contain("Glen"))
```

* `not_contain`
```scala
param("firstName").should(not_contain("red"))
```

* `one_of`
```scala
param("action").should(one_of("create,update"))
```

* `matches`
```scala
param("p").should(matches("^[a-z0-9]*"))
```

* `email`
```scala
param("email").should(email)
```
* `phone`
```scala
param("telephone").should(phone("US"))
```

* `url`
```scala
param("link").should(url)
```

* `postal_code`
```scala
param("zipCode").should(postal_code("US"))
```

* `social_security`
```scala
param("ssn").should(social_security)
```
* `must_match`
```scala
param("p").should(must_match("[0-9]+"))
```
##List Validations

(*NOTE* -- in this context a 'list' is a string of values separated by a ',' like "apple,banana")

* `list_min
```scala
param("lst").should(list_min(3))
```

* `list_max`
```scala
param("lst").should(list_max(10))
```

* `list_contains`
```scala
param("lst").should(list_contains("some_value"))
```

##Date Validations (Not implemented yet!)
* `date`
* `time`
* `date_time`



  