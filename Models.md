### 📄 Users Table

```sql
CREATE TABLE IF NOT EXISTS users (
    id           bigserial PRIMARY KEY,
    username     varchar(255) NOT NULL,
    password     bytea NOT NULL,
    created_at   timestamp(0) with time zone NOT NULL DEFAULT NOW()
); ` ``` `


### 📄 Profiles Table

``` sql
CREATE TABLE IF NOT EXISTS profiles (
    id           bigserial PRIMARY KEY,
    first_name   varchar(255) NOT NULL,
    last_name    varchar(255) NOT NULL,
    email        citext UNIQUE NOT NULL,
    role         smallint,
    created_at   timestamp(0) with time zone NOT NULL DEFAULT NOW()
);
