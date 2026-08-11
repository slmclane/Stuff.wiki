|name|location|ip|
|--|--|--|
|kpos5|kenai dock||
|kpos8|rec center||
| | | |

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

Weather API call: https://api.weather.gov/gridpoints/AER/120,212/forecast

>How do I determine the gridpoint for my location?
You can retrieve the metadata for a given latitude/longitude coordinate with the /points endpoint (https://api.weather.gov/points/{lat},{lon}).
The forecastGridData property will provide a link to the correct gridpoint for that location.

Backend is dipnet-admin on Heroku. Used for announcements

old river cam url:
https://video.kenai.city/belugadock/rivercam1.stream/playlist.m3u8

## dipnet-admin

https://github.com/City-of-Kenai/dipnet-admin

https://dashboard.heroku.com/apps/lit-hamlet-65777

Publish changes to heroku: `git push heroku master`

## KPOS

https://github.com/mfrederickson/kpos

https://github.com/mfrederickson/magtek_card_reader.git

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

### Database refresh/data dump

ssh into kpos1:
`ssh -p 2287 smclane@cok.afterzero.org`

From kpos1, ssh into kposdb:
`ssh kposdb`

Take a database backup from kposdb:
`mysqldump -u kpos -p kpos --no-tablespaces >/tmp/kpos072424.sql`

Exit kposdb: `exit`

SCP to kpos1:
`scp kposdb:/tmp/kpos072424.sql /tmp/`

Exit kpos1: `exit`

SCP to local machine:
`scp -P 2287 cok.afterzero.org:/tmp/kpos072424.sql Downloads/kpos072424.sql`

Refresh local db with backup:
`mysql -u kpos -p kpos < Downloads/kpos072424.sql`

If you get an error about 'super privileges' when refreshing, you have to set the log_whatever setting in mysql from 0 to 1 as the root mysql user. 

After refreshing the database, run this query in MySQL Workbench and export the results to a .csv. Zip the csv and send to Dan. Set where clause to current year.
```
select t.*, u.name as attendant, l.name as location, c.*, s.name as service,
(select max(payment_type) from payments p where p.transaction_id = t.id) as payment_type
from transactions t 
inner join users u on u.id = t.user_id
inner join locations l on l.id = t.location_id
inner join charges c on c.transaction_id = t.id
inner join services s on c.service_id = s.id
where (YEAR(t.created_at) = 2024)
order by t.id, s.id limit 9999999;
```


### Timesheet

| date | time  | description
|---|---|---|
| 7/3/24 | 0.5 | reset receipt numbers |
| 7/15/24 | 2.5 | went to NB1 for screen issue, debugged card swipe issue |
| 7/16/24 | 2 | outage log inspection, data export |
| 7/19/24 | 1 | user auth log inspection |
| 7/23/24 | 1 | went to NB shack |
| 7/24/24 | 1 | data dump, invoice 1253065 |
| 7/25/24 | 0.25 | remove full CC number from payment ID 1069242 |
| 8/1/24 | 0.5 | data export |
