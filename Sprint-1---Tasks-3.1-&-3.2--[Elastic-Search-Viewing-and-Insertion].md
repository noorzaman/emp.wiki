
# Elastic Search Instance

Address: https://search-emp-cixk22lczi5yrt4zd2dhswnltm.us-east-1.es.amazonaws.com/

For testing on your machine:<br>

- set alias as follows:<br>
addr=https://search-emp-cixk22lczi5yrt4zd2dhswnltm.us-east-1.es.amazonaws.com/

- then check that the alias has been set<br>
echo $addr

## Simple Curl  Based Tests

<pre>
curl -X DELETE "$addr/food"
curl -X PUT "$addr/food"
curl -X POST "$addr/food/mediteranean" -H'Content-Type: application/json' -d '{"hummus":"yes", "gyro":"yes"}'
curl -X GET "$addr/food/_search?q=*&pretty"
</pre>

## Sample Meeting Spaces

#### Casual Meeting Space

Also checked in as: harard_square_starbucks.json

<pre>
{
  "meeting_place": {
    "email": "starbucks_autogen_1234@empharv.com",
    "name": "Starbucks coffee at Harvard",
    "theme": "casual",
    "capacity:"unlimited",
    "description": "Starbucks coffee at Harvard square",
    "create_date": "20180304",
    "update_date": "20180304",
  },
  "location": {
    "office_space": "false",
    "office": {
      "room_name": "",
      "floor": "",
      "building": ""
    },
    "other": {
      "business_name": "Petes",
      "street_address": "2780 Mowry Ave",
      "city": "Fremont",
      "zip_code": "94538",
      "state": "CA"
    }
  },
  "tags": [
    "wifi",
    "coffee",
    "breakfast",
    "snacks"
  ]
}
</pre>

#### Professional Meeting Space

Also checked in as: pfizer_godzilla.json

<pre>
{
  "meeting_place": {
    "email": "gofzilla@pfizer.com",
    "name": "Big conference room",
    "theme": "professional",
    "capacity:"25",
    "description": "The big room at Pfizer main building",
    "create_date": "20180304",
    "update_date": "20180304",
  },
  "location": {
    "office_space": "true",
    "office": {
      "room_name": "godzilla",
      "floor": "3",
      "building": "Pfizer Building 1"
    },
    "other": {
      "business_name": "",
      "street_address": "",
      "city": "",
      "zip_code": "",
      "state": ""
    }
  },
  "tags": [
    "television",
    "projector",
    "speakerphone",
    "whiteboard"
  ]
}
</pre>