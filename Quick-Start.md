#Quick Start

* Install Java 1.8 from Oracle. You will need a JDK (not a JRE)andy for linking into your IDE).

* Install [SBT](http://www.scala-sbt.org/)

* create a Postgres DB named test (owner: test, password: test)

* `sbt publish-local`

* `cd scripts` and then `sudo pip install -r requirements.txt`

* from the root directory: `./scripts/generate --model-file=examples/yml/models.yml --project-file=./examples/yml/project.yml --source-directory=[some_dir]`


* `cd [some_dir]`

* `sbt "migrate up"`

* `sbt run`

* To add some data do:

    ** `curl -H "Content-Type: application/json" -X PUT -H "X-MAIDEN-AT: abcdefg" -d '{"firstName": "test_user"}' http://localhost:7070/api/test`

    ** `curl -H "Content-Type: application/json" -X PUT -H "X-MAIDEN-AT: abcdefg" -d '{"firstName": "test_user", "telephone": "206-300-2339", "zipCode": "98117"}' http://localhost:7070/api/test2`

To view in your browser visit `http://localhost:7070/api/test/1?token=abcdefg` (NOTE -- token can be passed either in the headers or in the URL params)

To benchmark: install `wrk` and type `wrk -t8 -c1000 -d10s http://localhost:7070/api/test/1/\?token=abcdefg`

NOTE Run the above 4 or 5 times and you will see the req/s increase. The JVM needs some time to warm-up. On moderate hardware you should see in excess of 5k req/sec


