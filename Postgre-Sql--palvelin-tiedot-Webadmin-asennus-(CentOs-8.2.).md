## Asennettu CentOS 8.2 64-bit CentOS-8.2.2004-x86_64-dvd1.iso (suomenkielinen)

### Asennetaan Webmin: 

### Avataan nano editor -

`sudo nano /etc/yum.repos.d/webmin.repo`

Lisätään rivit editoriin:

`[Webmin]`
`name=Webmin Distribution Neutral`
`#baseurl=https://download.webmin.com/download/yum`
`mirrorlist=https://download.webmin.com/download/yum/mirrorlist`
`enabled=1`

Haetaan Web GPG avain:

`sudo rpm --import http://www.webmin.com/jcameron-key.asc`

Asennetaan Webmin viimeinen versio:

`sudo dnf install webmin`

Pääsy webmin sovellukseen seuraavasta osoitteesta root tunnuksilla:
`https://localhost.localdomain:10000/`

## EDB Postgres asennus v.12
[EDP Postgres asennus ohje](https://www.enterprisedb.com/edb-docs/static/docs/epas/12/EDB_Postgres_Advanced_Server_Installation_Guide_Linux_v12.pdf)