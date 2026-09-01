# 5.0.0

Migration to 5.0.0 requires a few manual steps detailed below. Make sure you are on version 4.5.2 (the latest 4.x release).

1. If running in Docker, shut down TermIt server (`docker compose down termit-server`) to prevent accidental data
   modification during the migration
2. Backup the content of repository "termit". We recommend using TriG* serialization (in GraphDB Workbench, go to
   Explore -> Graphs Overview, click Export Repository and select TriG*)
    - If running in Docker, GraphDB Workbench is at `$PUBLIC_URL/sluzby/db-server`
3. Drop repository "termit".
4. Recreate repository "termit" with the updated ruleset from "rulesets/rules-termit-graphdb.pie" (
   online [here](https://raw.githubusercontent.com/kbss-cvut/termit-docker/refs/heads/master/db-server/rulesets/rules-termit-graphdb.pie)).
   Keep the default values for all the other repository configuration parameters
5. Import the previously exported content of the "termit" repository (in GraphDB Workbench, go to Import, click Upload
   RDF files, select the file with the termit repository content, in the "Target graphs" setting select "From data")
6. Pull the latest TermIt image from DockerHub (`docker compose pull`)
7. Start TermIt. It will migrate the data automatically (this may take a few minutes depending on the size of the
   repository)
    - If running in Docker, use `docker compose up -d termit-server termit`
8. Verify everything works