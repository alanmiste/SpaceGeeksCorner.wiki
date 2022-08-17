# SpaceGeeksCorner wiki!

***

### APOD
**Astronomy Picture of the Day**

One of the most popular websites at NASA is the [Astronomy Picture of the Day](http://apod.nasa.gov/apod/astropix.html). In fact, this website is one of the [most popular websites](https://analytics.usa.gov/) across all federal agencies. It has the popular appeal of a Justin Bieber video. This endpoint structures the APOD imagery and associated metadata so that it can be repurposed for other applications. In addition, if the concept_tags parameter is set to True, then keywords derived from the image explanation are returned. These keywords could be used as auto-generated hashtags for twitter or instagram feeds; but generally help with discoverability of relevant imagery.

The full documentation for this API can be found in the [APOD API Github repository](https://github.com/nasa/apod-api).


### HTTP Request

`GET https://api.nasa.gov/planetary/apod`



### Query Parameters

| **Parameter** | **Type**   | **Default** | **Description**                                                                                                               |
|---------------|------------|-------------|-------------------------------------------------------------------------------------------------------------------------------|
| date          | YYYY-MM-DD | today       | The date of the APOD image to retrieve                                                                                        |
| start_date    | YYYY-MM-DD | none        | The start of a date range, when requesting date for a range of dates. Cannot be used with date.                               |
| end_date      | YYYY-MM-DD | today       | The end of the date range, when used with start_date.                                                                         |
| count         | int        | none        | If this is specified then count randomly chosen images will be returned. Cannot be used with date or start_date and end_date. |
| thumbs        | bool       | False       | Return the URL of video thumbnail. If an APOD is not a video, this parameter is ignored.                                      |
| api_key       | string     | DEMO_KEY    | api.nasa.gov key for expanded usage                                                                                           |



### Querying by Martian sol


| Parameter | Type   | Default  | Description                                  |
|-----------|--------|----------|----------------------------------------------|
| sol       | int    | none     | sol (ranges from 0 to max found in endpoint) |
| camera    | string | all      | see table above for abbreviations            |
| page      | int    | 1        | 25 items per page returned                   |
| api_key   | string | DEMO_KEY | api.nasa.gov key for expanded usage          |



### Example queries

[`https://api.nasa.gov/planetary/apod?api_key=DEMO_KEY`](https://api.nasa.gov/planetary/apod?api_key=DEMO_KEY)


### Example image:

![Credit. Hubble: NASA, ESA & D.Q Wang (U. Mass Amberst)](https://api.nasa.gov/assets/img/general/apod.jpg)