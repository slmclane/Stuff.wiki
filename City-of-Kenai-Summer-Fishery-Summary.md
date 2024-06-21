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