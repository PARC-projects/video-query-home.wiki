The **Video Query Algorithms** project uses [PostgresSQL](https://www.postgresql.org/) for it database needs. Of which is seeded and managed through [Django Migarions](https://docs.djangoproject.com/en/2.0/topics/migrations/). These migrations are currently apart of the [Video Query Api](https://github.com/fetorres/video-query-api) project. 

To set your database up, please follow the instructions located in the [Video Query API Wiki](https://github.com/fetorres/video-query-api/wiki).

### Seeding Feature data

In dev, you might find a need to seed Feature data in your database.  For example, if you are not ready to create Features from your own video dataset, you can run the following to seed some data for evaluation. 

```bash
python src/database/load_db.py
```