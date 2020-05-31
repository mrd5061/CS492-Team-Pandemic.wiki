Our website is backed by a Postgresql Database deployed with Amazon RDS. The database is populated with new data daily from the [COVID-19 Data Repository by the Center for Systems Science and Engineering (CSSE) at Johns Hopkins University](https://github.com/CSSEGISandData/COVID-19). This is achieved via python scripts utilizing Pandas, Psycopg, and Sqlalchemy.
In addition to data pulled from the John's Hopkins Repository, the database also stores projection data transformed by our model. 

Database ERD:
[[https://github.com/mrd5061/CS492-Team-Pandemic/blob/master/database-files/Pandemic%20ERD%20(4).png]]






