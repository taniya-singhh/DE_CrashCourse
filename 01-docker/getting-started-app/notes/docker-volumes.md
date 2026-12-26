           
# Docker Data Persistence Using Volumes

## 1. Why Do We Need Data Persistence?

Docker containers have their own writable filesystem. If a container is removed, data stored only in its writable layer can be lost.

Docker volumes allow data to exist independently of a container.

## 2. Docker Storage Types

### Volumes
- Managed by Docker.
- Exist independently of containers.
- Useful for persistent application data.     

### Bind Mounts
- Connect a directory or file on the host machine to a container.
- Useful during development when sharing source code.

### tmpfs Mounts
- Store data in memory.
- Temporary storage; data does not persist after the container stops.

## 3. Understanding Our To-Do.    
Application

Our application uses Node.js and SQLite.

The persistence selection logic is in:

`src/persistence/index.js`

```javascript
if (process.env.MYSQL_HOST)
    module.exports = require('./mysql');
else
    module.exports = require('./sqlite');
```

Since MYSQL_HOST was not configured, our application used SQLite.

The SQLite database location is defined in:

`src/persistence/sqlite.js`

```javascript
const location = process.env.SQLITE_DB_LOCATION || '/etc/todos/todo.db';
```

Therefore, our database file is:

`/etc/todos/todo.db`

## 4. Creating a Docker Volume

Create a named volume:

```bash
docker volume create todo-data
```

List available volumes:

```bash
docker volume ls
```

Our volume name:

`todo-data`

## 5. Backing Up the Existing Database

Before replacing the original container, we copied its database to our Mac:

```bash
docker cp bold_brown:/etc/todos/todo.db ./todo.db
```

This gave us a local backup of the existing SQLite database.

## 6. Copying the Database into the Volume

We used a temporary Alpine container to copy the database into our named volume:

```bash
docker run --rm \
  -v todo-data:/etc/todos \
  -v "$(pwd)":/backup \
  alpine \
  cp /backup/todo.db /etc/todos/todo.db
```

Verify the database:

```bash
docker run --rm -v todo-data:/data alpine ls -lh /data
```

We confirmed that `todo.db` existed inside the volume.

## 7. Running the Application with a Volume

Stop the old container:

```bash
docker stop bold_brown
```

Remove the old container:

```bash
docker rm bold_brown
```

Start a new container with the named volume:

```bash
docker run -dp 127.0.0.1:3000:3000 \
  --mount source=todo-data,target=/etc/todos \
  getting-started
```

### Understanding the --mount option

- `source=todo-data`: The Docker volume.
- `target=/etc/todos`: The directory inside the container where the database is stored.

Docker connects the volume to the application's database directory.

## 8. Important Docker Commands

| Command | Purpose |
|---|---|
| `docker volume create` | Creates a named volume |
| `docker volume ls` | Lists volumes |
| `docker volume inspect` | Shows volume details |
| `docker volume rm` | Removes a volume |
| `docker inspect` | Shows container configuration |
| `docker cp` | Copies files between host and container |
| `docker stop` | Stops a container |
| `docker rm` | Removes a container |
| `docker run` | Creates and starts a container |

## 9. Important Concepts Learned

1. Containers and volumes have different lifecycles.
2. Removing a container does not automatically remove a named volume.
3. A volume must be mounted at the directory where the application writes its data.
4. A volume does not automatically persist every file in a container.
5. Backing up data before replacing a container is important.

## 10. Practical Learning Status

- [x] Inspected the Docker container.
- [x] Identified the SQLite database location.
- [x] Created a named Docker volume.
- [x] Backed up the existing database.
- [x] Copied the database into the volume.
- [x] Recreated the application container with the volume mounted.
- [ ] Verify the old tasks are visible.
- [ ] Remove and recreate the container again to test persistence.

**Key takeaway:** Docker volumes allow application data to survive container removal and recreation, provided the application writes its data to the mounted volume.