Welcome to the OSM-Notes-profile wiki!

Here, you can find the documentation of many components or decisions made during the development of this software.

# Very long OSM notes

Bigger than 1 MB.

* https://www.openstreetmap.org/note/393437 - https://api.openstreetmap.org/api/0.6/notes/393437
  * 7o. comentario muy largo - 1359375.
* https://api.openstreetmap.org/api/0.6/notes/138321
  * Numero muy largo - 1998184.
* https://api.openstreetmap.org/api/0.6/notes/393440
  * 12o. comentario muy largo - 1903125.
* https://api.openstreetmap.org/api/0.6/notes/1322305
  * Muchos caracteres repetidos - 1646569.
* https://api.openstreetmap.org/api/0.6/notes/1325509
  * Muchos caracteres repetidos - 1440001.
* https://api.openstreetmap.org/api/0.6/notes/1326379
  * Muchos caracteres repetidos - 1440001.
* https://api.openstreetmap.org/api/0.6/notes/1327839
  * Muchos caracteres repetidos - 1426001.

```
select length(body), note_id, sequence_action from note_comments_text order by length(body) desc;
```

Internal XML with many double quotes:

* https://api.openstreetmap.org/api/0.6/notes/197131
  * Nota con un HTML dentro - 6922 comillas dobles.
* https://www.openstreetmap.org/note/156572 - https://api.openstreetmap.org/api/0.6/notes/156572 - describe una red de infraestructura técnica en Grasse, Francia, probablemente relacionada con telecomunicaciones (SFR/BTS)
  * Nota muy grande en contenido, además de ser una XML - 1554 comillas dobles - 176364.
* https://api.openstreetmap.org/api/0.6/notes/633509
  * HTML interno - 758 comillas dobles.
* https://api.openstreetmap.org/api/0.6/notes/233763
  * GPX interno - 750 comillas dobles.

```
select (CHAR_LENGTH(body) - CHAR_LENGTH(REPLACE(body, '"', ''))) 
    / CHAR_LENGTH('"') from note_comments_text order by (CHAR_LENGTH(body) - CHAR_LENGTH(REPLACE(body, '"', ''))) 
    / CHAR_LENGTH('"') desc;
notes=# select note_id, (CHAR_LENGTH(body) - CHAR_LENGTH(REPLACE(body, '"', ''))) 
    / CHAR_LENGTH('"') from note_comments_text order by (CHAR_LENGTH(body) - CHAR_LENGTH(REPLACE(body, '"', ''))) 
    / CHAR_LENGTH('"') desc;
```

# Reopened consecutive

* https://api.openstreetmap.org/api/0.6/notes/52751
  * 2013-10-05 15:13:48 UTC
  * 2013-10-05 15:13:48 UTC
* https://api.openstreetmap.org/api/0.6/notes/315946
  * 2018-06-05 06:35:37 UTC
  * 2018-06-05 06:37:01 UTC
* https://api.openstreetmap.org/api/0.6/notes/580255
  * 2018-02-01 07:49:51 UTC
  * 2018-02-01 07:50:51 UTC
* https://api.openstreetmap.org/api/0.6/notes/658625
  * 2018-05-14 14:38:53 UTC
  * 2018-05-14 14:41:55 UTC
* https://api.openstreetmap.org/api/0.6/notes/988393
  * 2018-01-09 16:37:46 UTC
  * 2018-01-09 16:39:06 UTC
* https://api.openstreetmap.org/api/0.6/notes/1096079
  * 2017-12-19 15:56:22 UTC
  * 2017-12-19 15:57:56 UTC
* https://api.openstreetmap.org/api/0.6/notes/1099824
  * 2017-12-19 15:54:17 UTC
  * 2017-12-19 15:57:56 UTC
  * 2017-12-19 15:57:56 UTC
  * 2017-12-19 15:57:57 UTC
* https://api.openstreetmap.org/api/0.6/notes/1415150
  * 2018-06-05 12:54:29 UTC
  * 2018-06-05 12:57:04 UTC
* https://api.openstreetmap.org/api/0.6/notes/1540155
  * 2018-09-25 14:19:18 UTC
  * 2018-09-25 14:20:17 UTC
  * 2018-09-25 14:20:17 UTC
* https://api.openstreetmap.org/api/0.6/notes/4204335
  * 2024-04-22 16:04:48 UTC
  * 2024-04-22 16:04:48 UTC
* https://api.openstreetmap.org/api/0.6/notes/4212065
  * 2024-04-23 18:48:37 UTC
  * 2024-04-23 18:48:37 UTC
  * 2024-04-23 18:50:27 UTC
  * 2024-04-23 18:50:28 UTC

# Open a created note

* https://api.openstreetmap.org/api/0.6/notes/756683
  * 2020-11-23 14:58:29 UTC
* https://api.openstreetmap.org/api/0.6/notes/125396
  * 2024-03-03 07:34:17 UTC

# Empty note

* https://api.openstreetmap.org/api/0.6/notes/756683