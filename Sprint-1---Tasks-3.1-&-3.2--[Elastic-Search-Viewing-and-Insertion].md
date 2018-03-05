
# Elastic Search Instance

Address: https://search-emp-cixk22lczi5yrt4zd2dhswnltm.us-east-1.es.amazonaws.com/

For testing on your machine:<br>

- set alias as follows:<br>
addr=https://search-emp-cixk22lczi5yrt4zd2dhswnltm.us-east-1.es.amazonaws.com/

- then check that the alias has been set<br>
echo $addr

## Simple Curl  Based Tests

`curl -X DELETE "$addr/food"`<br>
`curl -X PUT "$addr/food"`<br>
`curl -X POST "$addr/food/mediteranean" -H'Content-Type: application/json' -d '{"hummus":"yes", "gyro":"yes"}'`<br>
`curl -X GET "$addr/food/_search?q=*&pretty"`<br>
