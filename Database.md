Database ERD:
![](https://imgur.com/a/4oRLc6E)

Our website is backed by a Postgresql Database deployed with Amazon RDS. The database is populated with new data daily from the [COVID-19 Data Repository by the Center for Systems Science and Engineering (CSSE) at Johns Hopkins University](https://github.com/CSSEGISandData/COVID-19). This is achieved via python scripts utilizing Pandas, Psycopg, and Sqlalchemy.
In addition to data pulled from the John's Hopkins Repository, the database also stores projection data transformed by our model. 




