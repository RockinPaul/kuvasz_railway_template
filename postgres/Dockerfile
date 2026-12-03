# Railway's PostgreSQL image with its data directory baked in, so the template
# carries no literal variables (generation would null them into required fields).
# The volume mounts at /var/lib/postgresql/data; the cluster lives one level down,
# beside the volume's lost+found. User and database are the image defaults: postgres.
FROM ghcr.io/railwayapp-templates/postgres-ssl:18
ENV PGDATA=/var/lib/postgresql/data/pgdata
