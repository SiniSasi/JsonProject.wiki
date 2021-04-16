Coding Round:
This round has one problem statement and you are expected to give the working code

Q1: Problem statement: (Choose any language of your choice)
Time limit: ~ 90 mins

You are given an API to fetch weather data for different cities based on the cityIds

City Files Json - 
https://drive.google.com/file/d/1WdTLbq7X0H7oRlVCXakw6ujMae9hlksE/view?usp=sharing

Open Weather API ( parameterised on cityId):
http://api.openweathermap.org/data/2.5/group?id=<cityId1,cityId2,cityId3>&units=metric&appid=6d4c202370ae8d7c76ee8edefc512a4f

Sample api - ( input is passed with three cityId’s ):
http://api.openweathermap.org/data/2.5/group?id=524901,703448,2643743&units=metric&appid=6d4c202370ae8d7c76ee8edefc512a4f

Implement the following:
1.	Use Cities file json to get a list of 10 city ids for each of the following country codes 
•	IN
•	US
•	PK
2.	Use the Open Weather API  and cityIds fetched in Question 1, to get the data for the following attributes and save it in memory for future use.
<cityId, countryId, cityName, latitude, longitude, temp, pressure, humidity, temp_min, temp_max, sea_level, grnd_level>


3.	Publish the data from the API response by Country Names
Expected Response - 
{
  "PK": [
    {
      "cityId": 1107346,
      "cityName": "Abbas Kili"
      "coord": {
            "lon": 73.13382,
            "lat": 33.7104
        },

    },
    {
      "cityId": 1108161,
      "cityName": "Chuhar Jamali"
     "coord": {
            "lon": 73.13382,
            "lat": 33.7104
        },

    }
  ],
  "IN": [
    {
      "cityId": 1163626,
      "cityName": "Thang"
 "coord": {
            "lon": 73.13382,
            "lat": 33.7104
        },

    },
    {
      "cityId": 1167718,
      "cityName": "Pūnch"
    }
  ],
  "US": [
    {
      "cityId": 4046255,
      "cityName": "Bay Minette"
 "coord": {
            "lon": 73.13382,
            "lat": 33.7104
        },

    },
    {
      "cityId": 4046274,
      "cityName": "Edna"
 "coord": {
            "lon": 73.13382,
            "lat": 33.7104
        },

    }
  ]
}


4.	Identify the different weather conditions and group them based on the weather condition (i.e. “clear”, “Clouds”, “mist”)

Expected Response  - 
 {“clear” : [“hyderabad”, “chennai”], “mist”: [“delhi”, “london”], “clouds”:[“bangalore”]}

Expectations:
•	Make sure that your code is readable, decent naming conventions and handle the exceptions wherever you can.
•	Data can be stored in memory wherever required
 

----------------------------------------------------------------

City Files Json:
[
    {
        "id": 1107346,
        "name": "Abbas Kili",
        "state": "",
        "country": "PK",
        "coord": {
            "lon": 70.522217,
            "lat": 32.963329
        }
    },
    {
        "id": 1108161,
        "name": "Chuhar Jamali",
        "state": "",
        "country": "PK",
        "coord": {
            "lon": 67.99234,
            "lat": 24.38953
        }
    },
    {
        "id": 1109143,
        "name": "Kamal Halq",
        "state": "",
        "country": "PK",
        "coord": {
            "lon": 63.709721,
            "lat": 25.970833
        }
    }...
]


---------------------------------

Weather API:

Request:-
http://api.openweathermap.org/data/2.5/group?id=524901,703448,2643743&units=metric&appid=6d4c202370ae8d7c76ee8edefc512a4f

Response:-
{"cnt":3,"list":[{"coord":{"lon":37.6156,"lat":55.7522},"sys":{"country":"RU","timezone":10800,"sunrise":1617849725,"sunset":1617898816},"weather":[{"id":701,"main":"Mist","description":"mist","icon":"50d"},{"id":502,"main":"Rain","description":"heavy intensity rain","icon":"10d"}],"main":{"temp":3.12,"feels_like":-0.64,"temp_min":3,"temp_max":3.33,"pressure":991,"humidity":93},"visibility":3900,"wind":{"speed":3,"deg":190},"clouds":{"all":90},"dt":1617858367,"id":524901,"name":"Moscow"},{"coord":{"lon":30.5167,"lat":50.4333},"sys":{"country":"UA","timezone":10800,"sunrise":1617851929,"sunset":1617900019},"weather":[{"id":800,"main":"Clear","description":"clear sky","icon":"01d"}],"main":{"temp":1.04,"feels_like":-3.89,"temp_min":0,"temp_max":3.33,"pressure":1011,"humidity":86},"visibility":10000,"wind":{"speed":4,"deg":250},"clouds":{"all":0},"dt":1617858551,"id":703448,"name":"Kyiv"},{"coord":{"lon":-0.1257,"lat":51.5085},"sys":{"country":"GB","timezone":3600,"sunrise":1617859180,"sunset":1617907473},"weather":[{"id":800,"main":"Clear","description":"clear sky","icon":"01n"}],"main":{"temp":2.93,"feels_like":-2.2,"temp_min":1.11,"temp_max":5,"pressure":1024,"humidity":56},"visibility":10000,"wind":{"speed":3.6,"deg":240},"clouds":{"all":9},"dt":1617858575,"id":2643743,"name":"London"}]}

