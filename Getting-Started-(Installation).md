1. Install dependencies

   ```bash
   pipenv install -r requirements.txt
   ```

2. Create a **.env** file based on the example with proper settings for your
   development environment

3. Make sure the SQLite3 database connection URL is in the **.env** file

4. All tables inside the `flask_schema` schema are defined by the `SCHEMA`
   environment variable. Replace the value for `SCHEMA` with a unique name,
   **making sure you use the snake_case convention**.

5. Get into your pipenv, migrate your database, seed your database, and run
   your Flask app

   ```bash
   pipenv shell
   ```

   ```bash
   flask db upgrade
   ```

   ```bash
   flask seed all
   ```

   ```bash
   flask run
   ```

6. To run the React App in development, checkout the
   [README](./react-app/README.md) inside the `react-app` directory.