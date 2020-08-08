first add
```
console.log(event.file)
console.log(event.args)
```
to lambda/index.js for more logs.

then run goad -n 10 https://www.google.com

go to cloudwatch logs .....

goad deploy lambdas to aws regions, and spawn ./goad-lambda in lambda/index.js, send result to sqs(us-east-1)

event.file
```
./goad-lambda   
```

event.args
```
'--concurrency=3',
  '--requests=3',
  '--execution-time=3600',
  '--sqsurl=https://sqs.us-east-1.amazonaws.com/427871085627/goad-d631e3c8-4973-4389-b82e-18ee2f11b25b.fifo',
  '--queue-region=us-east-1',
  '--client-timeout=15s',
  '--frequency=2s',
  '--aws-region=eu-west-1',
  '--method=GET',
  '--runner-id=1',
  '--body=',
  'https://www.google.com
```