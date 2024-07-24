Welcome to the Stuff wiki!

## Kenai Dipnet App

Content is managed at [kenaidipnet.goodbarber.app](https://kenaidipnet.goodbarber.app/manage/app/design/) - From My App, select Structure on the right-side menu. The files for the app can be viewed and downloaded from here. You can copy the files to a local web server, and it will function the same way as the mobile app. Most of the stuff you need to edit is in `dashboard.js`.

`function getTides()`

* Get `div.tides-table` from the summary page
* set http request variable, on ready state change function
* set the HTML of div.tides-table to html response
* Get the html from tides/table from dipnet-admin:

```
xhttp.open("GET", "https://lit-hamlet-65777.herokuapp.com/tides/table?year=" + year + "&month=" + month, true);
```

Changed to

```
xhttp.open("GET", "https://lit-hamlet-65777.herokuapp.com/tides/table", true);
```
`function highlightTodaysTide()`

Get the row from the table for the current day, and put it in the `#tides .current` element.

```
var today_el = document.querySelector("ul.tides li[data-day='" + d.toString() + "']");
document.querySelector('#tides .current').innerHTML = today_el.innerHTML;
```


Backend is dipnet-admin on Heroku. Used for announcements

## dipnet-admin

https://github.com/City-of-Kenai/dipnet-admin

Publish changes to heroku: `git push heroku master`

## KPOS

https://github.com/mfrederickson/kpos

ssh into kpos1:
`ssh -p 2287 smclane@cok.afterzero.org`

From kpos1, ssh into kposdb:

`ssh kposdb`

### Backups

Backup directory is on kposdb:

`/home/mfrederickson/backups`

Most recent backup is named `kpos.sql`.

Backups are taken daily, old backups are compressed. 

### Hosts File

on kposdb: `/etc/hosts`

```
127.0.0.1       localhost
127.0.1.1       kposdb.kenai.city kposdb

192.168.19.10   kpos1.kenai.city kpos1 kposch kposch.kenai.city # City Hall

10.26.19.12     kpos2.kenai.city kpos2  # Spruce 1 (West)

#10.27.19.57    kpos4.kenai.city kpos4  # Dunes 1 (North)
10.36.12.53     kpos4.kenai.city kpos4  # when acting as a training pc at city hall

10.30.19.50     kpos5.kenai.city kpos5  # Dock
10.27.19.50     kpos6.kenai.city kpos6  # Dunes 2 (South)
10.26.19.53     kpos7.kenai.city kpos7  # Spruce 2 (East)

```

### Timesheet

| date | time  | description
|---|---|---|
| 7/3/24 | 0.5 | reset receipt numbers |
| 7/15/24 | 2.5 | went to NB1 for screen issue, debugged card swipe issue |
| 7/16/24 | 2 | outage log inspection, data export |
| 7/19/24 | 1 | user auth log inspection |
| 7/23/24 | 1 | went to NB shack |

old numbers:
mysql> select id,last_permit_number from services;
| id | last_permit_number  |
|---|---|
|   1 |          220010000 |
|   2 |          220020000 |
|   3 |          220030015 |
|   4 |          220040003 |
|   5 |          220055846 |
|   6 |          220060104 |
|   7 |          220075827 |
|   8 |          220081205 |
|   9 |          220090000 |
|  10 |          220100000 |
|  11 |          220112105 |
|  12 |          220120000 |
|  13 |          220130000 |
|  14 |          220140014 |
|  15 |          220153828 |
|  16 |          220160012 |
|  17 |          220170023 |
|  18 |          220180565 |
|  22 |          220222591 |
|  23 |          220230009 |
|  24 |          220242094 |
|  25 |          220250007 |
|  26 |          220260813 |
|  27 |          220270000 |
|  28 |          220280134 |
|  29 |          220290002 |
|  30 |          220300072 |
|  31 |          220310453 |
|  32 |          220321216 |
|  33 |          220335623 |
|  34 |          220341604 |
|  35 |          220350067 |
|  36 |          220360074 |
|  41 |          220410001 |
|  61 |          220610000 |
|  81 |          220810000 |
|  87 |          220870000 |
| 107 |          221070003 |
| 127 |          221270000 |
| 147 |          221470044 |
| 167 |          221670022 |
| 187 |          221870153 |
| 188 |          221870000 |
+-----+--------------------+
43 rows in set (0.00 sec)

