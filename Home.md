Welcome to the UserDataS3Reports wiki!

This takes data from S3 and directly queries, transforms, plots, does statistics, etc and generates regular PDF reports accessible by whatever teams (QA, Eng, DS, AS, etc). This can be run locally or on AWS Lambdas.

Some sample use cases: Mobile vs Web (of same application), last month vs this month (of same application), ported vs old application (WebGl vs Flash), two similar apps, etc

Produces full pdf of up to 20 plot views (distributions, user progression, etc) of each application and a comparison view